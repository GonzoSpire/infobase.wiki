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

Every reader takes a condition as its argument before the cancellation token: [Conditions](Conditions).

Rules of every virtual table:

- The condition goes into the `WHERE` of the scan of the table: it selects the records before they are summed, like the Condition parameter in 1C:Enterprise.
- The rows are grouped by all the dimensions of the register.
- A combination of dimensions where every value is zero has no row.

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

## Rows

`TurnoversAsync`, `BalanceAndTurnoversAsync` and `QueryAsync` read into `TRow`. `RecordsAsync`, the slices and `BalanceAsync` read into the record class `T`.

- A column fills the public instance property with a public setter whose name is the PascalCase form of the column name: `quantity_income` becomes `QuantityIncome`. The match is exact.
- Into the record class `T`, a column goes first to the field that stores it, whatever the name of its property: a custom `ColumnName` reads back. See [A custom column name](Registers#a-custom-column-name).
- A property without a column keeps its default. A column without a property is ignored.
- A row type where no property matches any column is a mistake: `InvalidOperationException`.
- `TRow` needs a parameterless constructor.
- A computed column is named after the **column** of the resource, not after its property: a resource with `ColumnName = "qty"` answers `qty_income`, so the row needs `QtyIncome`.
- The types of a property are those of a field, nullable or not, and an enumeration, read from its underlying integer.

## Only the SQL

Every virtual table has a twin on `store.Sql` that answers a `SqlStatement` without a connection: `Records<T>`, `SliceLast<T>`, `SliceFirst<T>`, `Balance<T>`, `Turnovers<T>` and `BalanceAndTurnovers<T>`, with the same arguments. The statements are public, so an application can run them its own way, with Dapper or EF Core.

```csharp
SqlStatement statement = store.Sql.Balance<StockMovement>(day, x => x.Warehouse == warehouse);
// statement.Text and statement.Parameters
```

`SqlStatement` is immutable. `ToCommand(connection, transaction)` gives a command on an open connection; it clones the parameters, so one statement serves many commands. `session.QueryAsync<TRow>(statement)` runs any statement of the store and reads its rows by column name.

```csharp
var statement = store.Sql.SliceLast<Price>(moment, x => x.PriceType == retail);
var prices = await session.QueryAsync<Price>(statement);
```
