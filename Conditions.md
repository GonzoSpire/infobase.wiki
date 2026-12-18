# Conditions

Every virtual table takes a condition: a typed lambda over the fields of the record, `Expression<Func<T, bool>>`. The library walks the expression tree and translates it into SQL. A property of the record becomes a quoted column; a value becomes a parameter, so nothing of the application is ever pasted into the SQL text.

```csharp
var prices = await session.SliceLastAsync<Price>(date, x => x.PriceType == retail);
var stock = await session.BalanceAsync<StockMovement>(day, x => x.Warehouse == warehouse);
var turnover = await session.TurnoversAsync<StockMovement, StockTurnoverRow>(begin, end, TurnoverPeriodicity.Month, x => x.Warehouse == warehouse);
```

The condition goes into the `WHERE` of the scan of the table. It selects the records **before** they are aggregated, like the Condition parameter of a virtual table in 1C:Enterprise. A condition over the columns of a virtual table, after they are calculated, is a `having`: [The having and the grouping](#the-having-and-the-grouping).

A condition over the dimensions alone selects whole combinations of dimensions, whatever it compares them with. A register that keeps totals answers such a condition, and no condition at all, from the totals; a condition over anything else, a resource or a standard property, sums the movements: see [Totals](Totals#reading).

```csharp
var mine = await session.BalanceAsync<MonthlyStockMovement>(march1, x => x.Warehouse == warehouse);   // read from the totals
var incomes = await session.BalanceAsync<MonthlyStockMovement>(march1, x => x.Movement == MovementType.Income);   // the movements are summed
```

The values of the application are read when the statement is built. The same lambda with another value in its variable gives another statement.

## What a condition may contain

| In the lambda | In the SQL |
|---|---|
| `x.Field == value`, `x.Field.Equals(value)`, `Equals(x.Field, value)` | `("column" = @p)` |
| `x.Field != value` | `("column" <> @p)` |
| `x.Field == null`, `x.Field == nullVariable`, `null != x.Field` | `("column" IS NULL)`, `("column" IS NOT NULL")` |
| `<`, `<=`, `>`, `>=`, with the value on either side | `("column" > @p)`, `(@p <= "column")` |
| Two fields of the record, `x.A == x.B` | Two columns |
| `&&`, `\|\|`, `!` | `AND`, `OR`, `NOT (...)` |
| `+`, `-`, `*`, `/`, a unary minus | The same operators |
| `ids.Contains(x.Field)`, `Enumerable.Contains(ids, x.Field)`, `new[] { a, b }.Contains(x.Field)` | `("column" IN (@p1, @p2))` |
| The same, with an empty collection | `("column" IN (@p))` with a NULL: it matches nothing |
| `x.Note.Contains("s")`, `StartsWith`, `EndsWith` on a string field | `("note" LIKE @p ESCAPE '\')` |
| `x.Period`, `x.Recorder`, `x.LineNumber`, `x.Movement` | The standard column, when the register stores it |
| A constant, a local, a member of the closure, a cast of any of them | A parameter |
| A member of an enumeration | Its underlying integer |

Every operation is parenthesized, so the priority of the lambda is kept.

The three string methods become `LIKE` with the wildcards of the argument escaped: `%`, `_` and `\` are preceded by a backslash. The pattern is `%value%` for `Contains`, `value%` for `StartsWith` and `%value` for `EndsWith`.

## The standard properties

`Period`, `Recorder`, `LineNumber` and `Movement` are conditions too, when the register stores the column.

| The lambda | The SQL |
|---|---|
| `x.Period >= january`, on a periodic register | `("period" >= @p1)` |
| `x.Recorder == recorder && x.LineNumber > 2`, on a register with a recorder | `(("recorder" = @p3) AND ("line_number" > @p4))` |
| `x.Movement == MovementType.Income`, on a balance register | `("movement" = @p3)`, with the parameter 1 |

A standard property that the register does not store is rejected: `x.Recorder` on an independent register, `x.Movement` on a turnover register, `x.Period` on a register without periodicity.

## The SQL it becomes

For the register `prices`, with the columns `period`, `nomenclature`, `price_type`, `value` and `note`, a condition is appended to the `WHERE` of the scan with `AND`:

| The lambda | The SQL |
|---|---|
| `x => x.Nomenclature == nomenclature && x.Value > 10m` | `AND (("nomenclature" = @p1) AND ("value" > @p2))` |
| `x => 10m <= x.Value` | `AND (@p1 <= "value")` |
| `x => !(x.Value > 10m) \|\| x.Note == null` | `AND (NOT (("value" > @p1)) OR ("note" IS NULL))` |
| `x => (x.Value + 1m) * 2m >= 10m` | `AND ((("value" + @p1) * @p2) >= @p3)` |
| `x => x.Note == null` | `AND ("note" IS NULL)` |
| `x => null != x.Note` | `AND ("note" IS NOT NULL)` |
| `x => ids.Contains(x.Nomenclature)`, with two ids | `AND ("nomenclature" IN (@p1, @p2))` |
| `x => x.Note.Contains("50%_off")` | `AND ("note" LIKE @p1 ESCAPE '\')`, with the parameter `%50\%\_off%` |

The parameters of a condition come after those of the statement: `@p0` is the moment of a slice or of a balance, and a turnover table has its time zone first. They are named `@p0`, `@p1` and so on, in the order of their creation.

## What is rejected

`NotSupportedException`, always. The translator rejects what it does not know and never guesses:

- An operator it does not know: `%`, `??`, the bitwise operators, the shifts.
- A conditional `?:`, `new`, `new[]` outside of a `Contains`.
- Any other method: `Length`, `ToString`, `Math.Round`, `string.IsNullOrEmpty`.
- The record itself as a Boolean, `x => x.Active`.
- A member of a field, `x.Address.City`.
- A property that is not a stored field of the register.
- A `Contains` whose item is not a field of the record.

## The having and the grouping

`BalanceAsync`, `TurnoversAsync` and `BalanceAndTurnoversAsync` take two more lambdas after the condition: a `grouping` and a `having`. What they do to the rows is told in [Virtual tables](Virtual-Tables#grouping-by-a-part-of-the-dimensions); here is what they may contain and the SQL they become.

### The having

A `having` is a condition over the columns the virtual table answers, and it may contain what a condition may: the same comparisons, `AND`, `OR`, `Contains`, arithmetic. Over `TurnoversAsync` and `BalanceAndTurnoversAsync` it speaks of the row class, over `BalanceAsync` of the record class. A property names a column as a row is filled:

- A property of a row class is the column of the snake_case form of its name: `QuantityIncome` is `quantity_income`. A computed column is named after the column of the resource, so a resource stored as `qty` is named by `QtyIncome`.
- A property of the record class is the column of its field, whatever the property is called: `Quantity` is `qty` where the resource is stored as `qty`.

It goes into the `WHERE` of the last `SELECT` of the statement, with `AND` after the rule that leaves out the rows where every value is zero.

| The lambda | The SQL |
|---|---|
| `row => row.QuantityIncome > 0m`, on the turnovers of `stock` by month | `AND ("quantity_income" > @p3)` |
| `row => row.Period >= february`, on the turnovers of `stock` by month | `AND (("bucket_local" AT TIME ZONE @p0) >= @p3)`: the start of the interval as an instant in the time zone of the store |
| `row => row.QuantityTurnover < 0m \|\| row.Period >= february`, on the balances and turnovers of `stock` | `AND ((("quantity_income" - "quantity_expense") < @p4) OR (("bucket_local" AT TIME ZONE @p0) >= @p5))` |
| `x => x.Quantity > 0m`, on the balance of `dealer_stock`, which stores its resource as `qty` and keeps totals | `AND ("qty" > @p2)`: `@p1` is the start of the interval of the totals |
| `row => row.QtyIncome > 0m`, on the turnovers of `dealer_stock` into a row class | `AND ("qty_income" > @p3)` |

`<column>_turnover` and `<column>_balance_end` are calculated by the last `SELECT` of `BalanceAndTurnoversAsync`, so a condition over them repeats the calculation.

The parameters of a `having` come after those of the statement and of its condition.

### The grouping

A `grouping` names the dimensions the rows are grouped by. It is a lambda over the record with one member, or an object of members:

| The lambda | The rows |
|---|---|
| `x => x.Warehouse` | One per warehouse |
| `x => new { x.Nomenclature, x.Warehouse }` | One per nomenclature and warehouse; the columns of a row follow this order |
| `x => new { Nomenclature = x.Nomenclature, Warehouse = x.Warehouse }` | The same: the names of the members do not matter |
| `x => new { }` | One row: the totals of what the condition selects |

### What is rejected

`NotSupportedException`, when the statement is built:

- A `having` over a property that is not a column of the table: a dimension outside the grouping, `Movement` in a balance, a property of the row class no column is named after. The message names the columns: `'Movement' is not a column of the balance of the register 'stock': its columns are 'warehouse', 'nomenclature', 'period', 'quantity', 'amount'.`
- A `grouping` that is anything but a dimension or an object of dimensions: a comparison, a method, a member of an object that is not a dimension of the record.
- A `grouping` over a property that is not a dimension: `'Quantity' is not a dimension of the register 'stock': a virtual table is grouped by dimensions alone.`
- A `grouping` that names a dimension twice.

## References

A field which is a [reference](Catalogs#references), of the type `Ref<TElement>`, to an element of a catalog or to a document of a document kind, is a column like any other in a condition. It is compared with a `Guid`, with an element or with a reference, and the three become the same SQL, with the id as the parameter. A reference which is nullable is tested for NULL as any nullable field is.

```csharp
Ref<Nomenclature> reference = nomenclature;
var byId = await session.SliceLastAsync<Discount>(date, x => x.Nomenclature == nomenclature);
var byReference = await session.SliceLastAsync<Discount>(date, x => x.Nomenclature == reference);
var byElement = await session.SliceLastAsync<Discount>(date, x => x.Nomenclature == lens);
var ofSeveral = await session.SliceLastAsync<Discount>(date, x => ids.Contains(x.Nomenclature));
var noCurrency = await session.SliceLastAsync<Discount>(date, x => x.Currency == null);
```

| The lambda | The SQL |
|---|---|
| `x => x.Nomenclature == nomenclature` | `AND ("nomenclature" = @p1)`, with the id as the parameter |
| `x => x.Nomenclature == reference`, `x => x.Nomenclature == lens` | The same |
| `x => ids.Contains(x.Nomenclature)`, with two references | `AND ("nomenclature" IN (@p1, @p2))` |
| `x => x.Currency == null` | `AND ("currency" IS NULL)` |
| `x => x.Currency == dollar` | `AND ("currency" = @p1)` |

`ids.Contains(x.Nomenclature)` takes a collection of references, `Ref<Nomenclature>[]`, which a `Guid` converts into. A collection of `Guid` does not compile against a reference: a reference does not convert into a `Guid`.

## A condition of a catalog

`SelectAsync<T>` of a catalog takes the same lambda, over the fields of the element: the standard attributes the catalog stores and its requisites. It is translated the same way, and what is rejected above is rejected there too. `SelectByParentAsync`, `SelectByOwnerAsync` and `SelectInHierarchyAsync` take one as well, after the parent or the owner: it is appended to their own `WHERE` with `AND`, and it selects the rows that are answered. The offset and the limit of a page come after the condition: [pages](Catalogs#pages).

```csharp
var services = await session.SelectAsync<Nomenclature>(x => x.Service && x.Parent == lenses.Id);
var unmarked = await session.SelectAsync<Partner>(x => ids.Contains(x.Id) && !x.DeletionMark);
var groups = await session.SelectByParentAsync<Nomenclature>(lenses.Id, x => x.IsGroup);
var elements = await session.SelectInHierarchyAsync<Nomenclature>(lenses.Id, x => !x.IsGroup);
```

- `Id` is `id`, `Code` is `code` when the catalog has a code, `Description` is `description` when it has one, `Parent` is `parent` when it is hierarchical, `IsGroup` is `is_group` with the hierarchy of groups and elements, `Owner` is `owner` when it is owned, `DeletionMark` is `deletion_mark`, and `Predefined` is `predefined` when the catalog declares predefined elements: `x => x.Predefined != null` becomes `("predefined" IS NOT NULL)`. A requisite is its column, under the name `ColumnName` gives it.
- A property the catalog does not store is `NotSupportedException`: `'Code' is not a stored field of the catalog 'countries' and cannot be used in its condition.'` `Version` is one of those: it is no column of the table. So is `Predefined` in a catalog that declares no predefined element: the statements of that catalog do not name the column.
- A `Boolean` property alone is a comparison: `x => x.IsGroup` becomes `WHERE "parent" = @p0 AND "is_group"`, and its negation `NOT ("deletion_mark")`. A compound condition is parenthesized as a whole, so that an `OR` inside it does not reach past the `AND` of the reader.
- The parameters of the reader come first and those of the condition after them: the owner, or the parent when there is one, is `@p0`.
- In a hierarchy the condition stands on the result of the traversal: an element is answered under a parent that does not match it.
- The messages speak of the element and the catalog, where those of a register speak of the record: `The element itself is not a condition: compare its fields, like x => x.Description == name.`

`Where` of a query takes the same lambdas, one condition per call, and joins them by `AND`: [queries](Queries). The keys of its order are not conditions: a key is a stored field of the element alone, `x => x.Code`, and one the catalog does not store is refused with "and cannot be used in its order".

The rest of the catalogs is on [Catalogs](Catalogs).
