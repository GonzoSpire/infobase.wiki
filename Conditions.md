# Conditions

Every virtual table takes a condition: a typed lambda over the fields of the record, `Expression<Func<T, bool>>`. The library walks the expression tree and translates it into SQL. A property of the record becomes a quoted column; a value becomes a parameter, so nothing of the application is ever pasted into the SQL text.

```csharp
var prices = await session.SliceLastAsync<Price>(date, x => x.PriceType == retail);
var stock = await session.BalanceAsync<StockMovement>(day, x => x.Warehouse == warehouse);
var turnover = await session.TurnoversAsync<StockMovement, StockTurnoverRow>(begin, end, TurnoverPeriodicity.Month, x => x.Warehouse == warehouse);
```

The condition goes into the `WHERE` of the scan of the table. It selects the records **before** they are aggregated, like the Condition parameter of a virtual table in 1C:Enterprise. There is no condition over the computed columns of a virtual table: `x.QuantityIncome > 0` is not possible, see [Differences from 1C](https://github.com/GonzoSpire/infobase#differences-from-1c).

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
