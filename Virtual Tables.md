# Virtual tables

A virtual table is a query of the library that reads the records of a register and aggregates them. Each one is a method of the session, and each method has a twin on `store.Sql` that answers the statement without a connection.

| Method | Registers | What it answers |
|---|---|---|
| `RecordsAsync<T>` | every register | The stored records, as they were written |
| `SliceLastAsync<T>` | a periodic information register | Per combination of dimensions, the last record before the moment |
| `SliceFirstAsync<T>` | a periodic information register | Per combination of dimensions, the first record from the moment |
| `BalanceAsync<T>` | a balance register | Per combination of dimensions, the balance at the moment |
| `TurnoversAsync<T, TRow>` | every accumulation register | The turnovers of a period: as a whole, per recorder, or per interval |
| `BalanceAndTurnoversAsync<T, TRow>` | a balance register | The balance at the start of every interval, its turnovers, and the balance at its end |

Every reader takes a condition as its argument before the cancellation token: [Conditions](Conditions). `BalanceAsync`, `TurnoversAsync` and `BalanceAndTurnoversAsync` take a grouping and a having after the condition: [Grouping by a part of the dimensions](#grouping-by-a-part-of-the-dimensions) and [A condition over the rows](#a-condition-over-the-rows).

Rules of every virtual table:

- The condition goes into the `WHERE` of the scan of the table: it selects the records before they are summed, like the Condition parameter in 1C:Enterprise.
- The rows are grouped by all the dimensions of the register, or by those a grouping names.
- A combination of dimensions where every value is zero has no row, whatever else is asked of the rows.

## Records

`RecordsAsync<T>(condition)` answers the stored records as they were written, every column: the standard ones, then the fields. They are ordered by period, recorder, line number and dimensions, those that the register has.

```csharp
var records = await session.RecordsAsync<DocumentPrice>(x => x.Recorder == receipt);
```

## Slices: the last and the first

`SliceLastAsync<T>(moment, condition)` and `SliceFirstAsync<T>(moment, condition)` work on information registers with a periodicity.

- **Last:** per combination of dimensions, the record with the greatest period that is not after the moment.
- **First:** per combination of dimensions, the record with the least period that is not before the moment.
- A combination without such a record has no row.
- In a register subordinate to a recorder several records can share a period: the order goes on with the recorder and the line number, so the slice is deterministic.
- A register without dimensions has a slice of one record.
- A register without periodicity has no slices: `InvalidOperationException`.

What a moment and a boundary are is told in [Time and periodicity](Time-and-Periodicity). With a price of 100 on the 10th of March and a price of 150 on the 12th:

| The moment | `SliceLastAsync` answers | `SliceFirstAsync` answers |
|---|---|---|
| 10 March, midnight: a boundary | Nothing: the record of the 10th is still ahead | 100 |
| 11 March, noon: a moment | 100 | 150 |
| 12 March, midnight: a boundary | 100: the record of the 12th is still ahead | 150 |
| 12 March, one in the morning: a moment | 150 | Nothing |

```csharp
var latest = await session.SliceLastAsync<Price>(moment, x => x.Nomenclature == lens);
var earliest = await session.SliceFirstAsync<Price>(boundary, x => x.Nomenclature == lens);
```

The slice of the last records of `prices` at a moment:

```sql
SELECT DISTINCT ON ("nomenclature", "price_type") "period", "nomenclature", "price_type", "value", "note"
FROM "reg"."prices"
WHERE "period" <= @p0
ORDER BY "nomenclature", "price_type", "period" DESC
```

## Balances

`BalanceAsync<T>(moment, condition)` works on balance registers. Per combination of dimensions, every resource carries the sum of the incomes minus the expenses of the records with a period not after the moment.

The rows are of the record class `T`: its dimensions and its resources carry the balance. The row also carries `Period`: the moment. `Recorder`, `LineNumber` and `Movement` keep their defaults. A combination where every balance is zero has no row.

```csharp
// The 10th: 10 lenses come in. The 11th: 4 go out, and 1 frame comes in.

// A moment at the end of the 10th: 10 lenses.
var evening = await session.BalanceAsync<StockMovement>(tenth.AddHours(23).AddMinutes(59).AddSeconds(59), x => x.Warehouse == warehouse);

// The start of the 11th is a boundary: the movements of the 11th are still ahead, so still 10 lenses.
var morning = await session.BalanceAsync<StockMovement>(eleventh, x => x.Warehouse == warehouse);

// The start of the 12th: 6 lenses and 1 frame.
var later = await session.BalanceAsync<StockMovement>(twelfth, x => x.Warehouse == warehouse);
```

The balance of `stock` at a boundary:

```sql
SELECT "warehouse", "nomenclature", @p0 AS "period", "quantity", "amount"
FROM (
    SELECT "warehouse", "nomenclature", CAST(COALESCE(SUM(CASE WHEN "movement" = 1 THEN "quantity" ELSE -"quantity" END), 0) AS numeric) AS "quantity", CAST(COALESCE(SUM(CASE WHEN "movement" = 1 THEN "amount" ELSE -"amount" END), 0) AS numeric) AS "amount"
    FROM "reg"."stock"
    WHERE "period" < @p0
    GROUP BY "warehouse", "nomenclature"
) "balance"
WHERE NOT ("quantity" = 0 AND "amount" = 0)
```

When the register keeps totals and the condition is none or is over the dimensions alone, the balance is read from them: the row of the start of the interval of the moment and the movements since that start. Any other condition sums the movements as above. See [Totals](Totals#reading).

## Turnovers

`TurnoversAsync<T, TRow>(begin, end, periodicity, condition)` works on accumulation registers of both kinds.

- The records with a period from `begin`, included, to `end`, not included. An `end` before `begin` is an `ArgumentException`; equal bounds select nothing.
- A balance register answers `<column>_income` and `<column>_expense` per resource. A turnover register answers `<column>_turnover`, the plain sum: it has no direction.
- A combination of dimensions where every value is zero has no row.

| `TurnoverPeriodicity` | Rows | Columns of a row |
|---|---|---|
| `None` | One per combination of dimensions, for the whole period | The dimensions, the sums |
| `Record` | One per recorder | `recorder`, `period`, the dimensions, the sums |
| `Day`, `Week`, `Decade`, `Month`, `Quarter`, `HalfYear`, `Year` | One per interval | `period`, the dimensions, the sums |

In the last two cases `period` is counted in the time zone of the store: the start of the interval, or the period of the records of the recorder.

```csharp
// January: 1 lens comes in. February: 2 come in. March: 4 come in and 1 goes out.

var rows = await session.TurnoversAsync<StockMovement, StockTurnoverRow>(
    january, april, TurnoverPeriodicity.Month, x => x.Warehouse == warehouse);

// Three rows. January: income 1, expense 0. February: 2 and 0. March: 4 and 1.

// With 10 lenses in on the 10th of March, and 5 in and 4 out on the 12th:
var whole = await session.TurnoversAsync<StockMovement, StockTurnoverRow>(tenth, thirteenth, TurnoverPeriodicity.None, x => x.Warehouse == warehouse);
// One row for the whole period: income 15, expense 4. The row has no period.
```

With `None`, a row has no `period`: the row class may leave the property out.

A row class for the turnovers of `stock`, split by recorder or by interval:

```csharp
public sealed class StockTurnoverRow
{
    public DateTimeOffset Period { get; set; }
    public Guid Warehouse { get; set; }
    public Guid Nomenclature { get; set; }
    public decimal QuantityIncome { get; set; }
    public decimal QuantityExpense { get; set; }
    public decimal AmountIncome { get; set; }
    public decimal AmountExpense { get; set; }
}
```

## Balances and turnovers

`BalanceAndTurnoversAsync<T, TRow>(begin, end, periodicity, condition)` works on balance registers. It answers a row per interval, or one for the whole period.

Per resource, a row carries `<column>_balance_begin`, `<column>_income`, `<column>_expense`, `<column>_turnover` (the income minus the expense) and `<column>_balance_end`.

- The balance at the start of an interval is the balance before the period plus the turnovers of the earlier intervals of the period. A register that keeps totals takes the balance before the period from them, when the condition is none or is over the dimensions alone: [Totals](Totals#reading).
- A combination that had a balance before the period and no movements in it gets the first interval.
- A row is absent when the balance at the start, the income and the expense of every resource are zero.
- `TurnoverPeriodicity.Record` is not allowed, one recorder has no interval of its own: `NotSupportedException`.

```csharp
// January: 10 lenses come in. February: 5 come in and 3 go out. March: 12 go out.

var rows = await session.BalanceAndTurnoversAsync<StockMovement, StockFlowRow>(
    february, april, TurnoverPeriodicity.Month, x => x.Warehouse == warehouse);

// February: balance at the start 10, income 5, expense 3, turnover 2, balance at the end 12.
// March: balance at the start 12, income 0, expense 12, turnover -12, balance at the end 0.
```

## Grouping by a part of the dimensions

`BalanceAsync`, `TurnoversAsync` and `BalanceAndTurnoversAsync` group by all the dimensions of the register. A `grouping` names the ones to group by instead, and the other dimensions come together into one row. It is a lambda over the record: a dimension, or an object of dimensions.

```csharp
// In one warehouse 3 lenses and 1 frame come in; in another warehouse 7 lenses come in.

// A row per warehouse: every nomenclature of a warehouse together, 8 in the first and 7 in the other.
var byWarehouse = await session.TurnoversAsync<StockMovement, WarehouseTurnoverRow>(
    day, day.AddDays(1), TurnoverPeriodicity.None,
    condition: x => x.Warehouse == warehouse || x.Warehouse == otherWarehouse,
    grouping: x => x.Warehouse);

// An object names several dimensions, in the order it gives them: the columns of the rows follow it.
var byNomenclature = await session.TurnoversAsync<StockMovement, StockTurnoverRow>(
    day, day.AddDays(1), TurnoverPeriodicity.None,
    condition: x => x.Warehouse == warehouse || x.Warehouse == otherWarehouse,
    grouping: x => new { x.Nomenclature, x.Warehouse });
// Three rows again, one per nomenclature and warehouse.

// An object without a member names none: one row, the totals of what the condition selects.
var whole = await session.TurnoversAsync<StockMovement, WarehouseTurnoverRow>(
    day, day.AddDays(1), TurnoverPeriodicity.None,
    condition: x => x.Warehouse == warehouse || x.Warehouse == otherWarehouse,
    grouping: x => new { });
// 15 lenses came in, 150 in amount.
```

- Only a dimension can be named. A resource, a requisite, a standard property, a comparison or a method is a `NotSupportedException` when the statement is built, and so is a dimension named twice.
- A condition still selects the records before they are summed, and may name a dimension outside the grouping.
- A register that keeps totals answers a balance grouped by a part of the dimensions from the totals as well: they are kept per combination of all the dimensions, and sum into the grouping.
- The slices and `RecordsAsync` take no grouping: they answer records, not sums.

The turnovers by warehouse, when no condition narrows the records:

```sql
WITH "src" AS (
    SELECT "period" AT TIME ZONE @p0 AS "local", "warehouse", "nomenclature", "movement", "quantity", "amount"
    FROM "reg"."stock"
    WHERE "period" >= @p1 AND "period" < @p2
),
"movements" AS (
    SELECT "warehouse", CAST(COALESCE(SUM(CASE WHEN "movement" = 1 THEN "quantity" ELSE 0 END), 0) AS numeric) AS "quantity_income", CAST(COALESCE(SUM(CASE WHEN "movement" = 2 THEN "quantity" ELSE 0 END), 0) AS numeric) AS "quantity_expense", CAST(COALESCE(SUM(CASE WHEN "movement" = 1 THEN "amount" ELSE 0 END), 0) AS numeric) AS "amount_income", CAST(COALESCE(SUM(CASE WHEN "movement" = 2 THEN "amount" ELSE 0 END), 0) AS numeric) AS "amount_expense"
    FROM "src"
    GROUP BY "warehouse"
)
SELECT "warehouse", "quantity_income", "quantity_expense", "amount_income", "amount_expense"
FROM "movements"
WHERE NOT ("quantity_income" = 0 AND "quantity_expense" = 0 AND "amount_income" = 0 AND "amount_expense" = 0)
```

A row class needs only the columns it reads: a property without a column keeps its default value, so a row class of every dimension serves too:

```csharp
public sealed class WarehouseTurnoverRow
{
    public DateTimeOffset Period { get; set; }
    public Guid Warehouse { get; set; }
    public decimal QuantityIncome { get; set; }
    public decimal QuantityExpense { get; set; }
    public decimal AmountIncome { get; set; }
    public decimal AmountExpense { get; set; }
}
```

`BalanceAsync` answers the record class `T`, so a dimension outside its grouping keeps its default value: `Guid.Empty` in `Nomenclature` is every nomenclature of the warehouse together.

## A condition over the rows

A condition selects the records before they are summed. A `having` selects the rows after it: a lambda over the columns the virtual table answers. It comes after the condition and the grouping.

Over `TurnoversAsync` and `BalanceAndTurnoversAsync` it speaks of the row class, over `BalanceAsync` of the record class.

```csharp
// 3 lenses come in in one warehouse; 2 go out from another.

// Only the warehouses where something came in.
var incomes = await session.TurnoversAsync<StockMovement, WarehouseTurnoverRow>(
    day, day.AddDays(1), TurnoverPeriodicity.None,
    condition: x => x.Warehouse == warehouse || x.Warehouse == shipping,
    grouping: x => x.Warehouse,
    having: row => row.QuantityIncome > 0m);

// Only the rows whose turnover is negative: the warehouse that shipped.
var losses = await session.BalanceAndTurnoversAsync<StockMovement, WarehouseFlowRow>(
    day, day.AddDays(1), TurnoverPeriodicity.None,
    condition: x => x.Warehouse == warehouse || x.Warehouse == shipping,
    grouping: x => x.Warehouse,
    having: row => row.QuantityTurnover < 0m);
// Its turnover is -2.

// A balance where the quantity is above 4: of 3 lenses and 1 frame, only the frame is left.
var many = await session.BalanceAsync<StockMovement>(day.AddDays(1), x => x.Warehouse == warehouse, having: x => x.Quantity > 4m);
```

- A property names a column as a row is filled. A property of a row class is the column of its name; a property of the record class is the column of its field, whatever the property is called. A computed column is named after the column of the resource.
- Every column of the table can be named, `Period` and `Recorder` included. `Period` is compared as the start of the interval, an instant in the time zone of the store, whatever the time zone of the session is.
- A property that is not a column of the table is a `NotSupportedException` when the statement is built: a dimension outside the grouping, `Movement` in a balance, a property the table does not answer. The message names the columns.
- A row where every value is zero is left out before the `having` applies, and no `having` brings it back.

The SQL the first query ends with:

```sql
FROM "movements"
WHERE NOT ("quantity_income" = 0 AND "quantity_expense" = 0 AND "amount_income" = 0 AND "amount_expense" = 0) AND ("quantity_income" > @p3)
```

In `BalanceAndTurnoversAsync`, `<column>_turnover` and `<column>_balance_end` are calculated by its last `SELECT`, so a condition over them repeats the calculation:

```sql
WHERE NOT ("quantity_balance_begin" = 0 AND "quantity_income" = 0 AND "quantity_expense" = 0 AND "amount_balance_begin" = 0 AND "amount_income" = 0 AND "amount_expense" = 0) AND (("quantity_income" - "quantity_expense") < @p4)
```

The SQL of both lambdas is in [Conditions](Conditions#the-having-and-the-grouping).

## Rows

`TurnoversAsync`, `BalanceAndTurnoversAsync` and `QueryAsync` read into `TRow`. `RecordsAsync`, the slices and `BalanceAsync` read into the record class `T`.

- A column fills the public instance property with a public setter whose name is the PascalCase form of the column name: `quantity_income` becomes `QuantityIncome`. The match is exact.
- Into the record class `T`, a column goes first to the field that stores it, whatever the name of its property: a custom `ColumnName` reads back. See [A custom column name](Registers#a-custom-column-name).
- A property without a column keeps its default. A column without a property is ignored.
- A row type where no property matches any column is a mistake: `InvalidOperationException`.
- `TRow` needs a parameterless constructor.
- A computed column is named after the **column** of the resource, not after its property: a resource with `ColumnName = "qty"` answers `qty_income`, so the row needs `QtyIncome`.
- The types of a property are those of a field, nullable or not, and an enumeration, read from its underlying integer.
- A `having` names a column the same way, and only a column the query answers: with a grouping, a dimension outside it has no column.

## Only the SQL

Every virtual table has a twin on `store.Sql` that answers a `SqlStatement` without a connection: `Records<T>`, `SliceLast<T>`, `SliceFirst<T>` and `Balance<T>`, with the same arguments; `Turnovers<T, TRow>` and `BalanceAndTurnovers<T, TRow>`, with the row class that a `having` speaks of. The statements are public, so an application can run them its own way, with Dapper or EF Core.

```csharp
SqlStatement statement = store.Sql.Balance<StockMovement>(day, x => x.Warehouse == warehouse);
// statement.Text and statement.Parameters
```

`SqlStatement` is immutable. `ToCommand(connection, transaction)` gives a command on an open connection; it clones the parameters, so one statement serves many commands. `session.QueryAsync<TRow>(statement)` runs any statement of the store and reads its rows by column name.

```csharp
var statement = store.Sql.SliceLast<Price>(moment, x => x.PriceType == retail);
var prices = await session.QueryAsync<Price>(statement);
```
