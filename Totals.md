# Totals

A balance register can keep totals: the balance of every combination of dimensions at the start of every interval, stored in a table of its own. A balance is then read from one row and the movements of one interval, not from the whole history.

`TotalsPeriodicity` of the attribute turns them on. Without it nothing changes: no table, and a write is what it was.

```csharp
[AccumulationRegister("monthly_stock", TotalsPeriodicity = RegisterPeriodicity.Month)]
public sealed class MonthlyStockMovement : AccumulationRecord
{
    [Dimension]
    public Guid Warehouse { get; set; }

    [Dimension]
    public Guid Nomenclature { get; set; }

    [Resource]
    public decimal Quantity { get; set; }

    [Resource]
    public decimal Amount { get; set; }
}
```

Only a balance register keeps totals. The intervals are those of [Time and periodicity](Time-and-Periodicity), from `Day` to `Year`, counted in the time zone of the store. A register that keeps totals needs numeric resources (`short`, `int`, `long`, `float`, `double`, `decimal`), dimensions that are never null, and a name of at most 50 characters. The rules are in [Registers](Registers#the-rules).

## The table

`reg.monthly_stock_totals` has a row per combination of dimensions and start of an interval: `period`, the dimensions, the resources. A row is the balance of the combination at the start of the interval: what the balance of that start, read as a boundary, answers. A register without dimensions is one combination, the whole of it: one row per start of an interval, and `period` alone is the key.

The **horizon** is the latest start of an interval the totals cover. It is the start of the interval after the current one: the totals are always kept one interval ahead.

## Calculating the totals

`session.RecalculateTotalsAsync<T>()` builds the totals from the movements, from the beginning to the horizon. Run it once when a register that already has movements gets its totals, and whenever its movements were changed without the library.

```csharp
// January: 10 lenses come in. February: 4 go out, and 5 frames come in. March: 6 lenses go out.

await session.RecalculateTotalsAsync<MonthlyStockMovement>();

// Rows: lenses, 10 on 1 February and 6 on 1 March; frames, 5 on the first of every month from March to the horizon.
// Lenses also keep a row of zeros at the horizon: their balance is zero in April.
```

- `from` keeps the totals of the earlier intervals: `RecalculateTotalsAsync<MonthlyStockMovement>(march)` builds from March on. `null`, the default, builds everything.
- It reads every movement of the register. Run it as a job or at a quiet time: the writes of the register wait until it ends. Reading goes on.
- In a store that keeps tenants it rebuilds the movements of the tenant of the transaction alone. To recalculate every tenant, run it once per tenant: [Tenants](Tenants#totals).
- A register without totals is refused: `InvalidOperationException`, "keeps no totals".
- It runs in the transaction of the session when one is open, in `ReadCommitted` alone: see [Transactions](#transactions).

A combination carries its balance through the intervals without movements, to the next interval with movements or to the horizon. Where the balance is zero it has no row, but for the row of the latest interval, which stays even at zero: it keeps the horizon where it is when every balance is zero.

## Writing

A write corrects the totals itself, in the transaction of its movements. The totals are current right after it, also after a write dated in the past.

**1. The totals table is locked.** Other writes go on in parallel. The opening of an interval and a recalculation wait for the write to end, and a write waits for them. The lock is for the table as a whole: in a store that keeps tenants the writes of every tenant share it.

**2. The horizon is read.** When it is behind the start of the interval after the current one, the write opens every interval up to it: it is the first write after the start of an interval. Every row of the previous interval goes to the new one with the movements in between added, the rows of zeros included; the rows of zeros left behind go.

**3. The stored records of the recorder are read**, then the movements are written as for every register: [Record sets](Record-Sets#what-a-write-does). The records are read into the record class through the names of its columns, so a register with [names of its own](Registers#a-custom-column-name) is kept the same way.

**4. The totals are corrected by the difference.** The stored records count negative and the records of the set positive, per combination of dimensions and period. A difference goes to the start of every interval after its period, up to the horizon: an existing row gets it added, and a combination without a row gets one with it, as its balance was zero. The rows brought to zero go, but for the one of the latest interval.

```csharp
// 10 lenses were received in January: the totals say 10 on the first of every month from February on.

await session.WriteAsync(new RegisterSet<MonthlyStockMovement>
{
    Recorder = sale,
    Period = february10,
    Records = { new MonthlyStockMovement { Movement = MovementType.Expense, Warehouse = warehouse, Nomenclature = lenses, Quantity = 4m, Amount = 40m } },
});

// The totals say 10 on 1 February, and 6 from 1 March on: a movement changes the intervals that start after it, and no other.
```

A set written again changes the totals by what changed in it. A set moved to another period moves the balance between the intervals: the old record counts negative at its period, the new one positive at the new one.

A movement in the last interval of the clock, whose start is the last one the clock holds, changes no row: no interval follows it to carry the difference to. It is written like any other movement, as it is in a register without totals. See [the ends of the clock](Time-and-Periodicity#the-ends-of-the-clock).

```csharp
// A receipt of 10 lenses dated 10 January, with the totals built, is written again dated 10 March.

// No balance on 1 February and on 1 March; 10 lenses on 1 April.
```

A register that never had a movement gets its totals from its first write: the write builds them. A register with movements and no totals waits for a recalculation: a write corrects the totals, it does not read the whole history.

Until the interval of a moment is open, the balance is summed from the movements, as without totals.

## Reading

`BalanceAsync` reads the totals when the register keeps them and the condition is none or is over the dimensions alone: such a condition selects whole combinations, and the totals are kept per combination. The balance is the row of the start of the interval of the moment plus the movements from that start up to the moment. Any other condition sums the movements.

```csharp
// 10 lenses in January. February: 4 lenses out, 5 frames in. March: 6 lenses out, and 3 lenses in on the 12th.

var february = await session.BalanceAsync<MonthlyStockMovement>(february1, x => x.Warehouse == warehouse);
// 10 lenses: the totals of 1 February.

var later = await session.BalanceAsync<MonthlyStockMovement>(march20, x => x.Warehouse == warehouse);
// 3 lenses and 5 frames: the totals of 1 March, 6 and 5, and the movements of March since its start.

var incomes = await session.BalanceAsync<MonthlyStockMovement>(march1, x => x.Warehouse == warehouse && x.Movement == MovementType.Income);
// 10 lenses and 5 frames: the condition is not over the dimensions alone, so the movements are summed.
```

`BalanceAndTurnoversAsync` takes the balance at the start of every row from the totals in the same way. `TurnoversAsync` always sums the movements of its period: the totals keep no turnovers.

## Transactions

A write and a recalculation of a register with totals run in `ReadCommitted` alone. The totals are corrected from what the write reads of them, and under `Repeatable Read` a write would not see an interval opened while it ran. In a transaction of the session with another isolation level, `WriteAsync` and `RecalculateTotalsAsync` throw `InvalidOperationException` before the database is touched.

In a store that keeps tenants the session works in the transaction of the application, as [Tenants](Tenants#a-session-in-a-store-that-keeps-tenants) says.

## What to watch for

- **Movements changed without the library are not in the totals.** `session.Connection` is open to the commands of the application, but an `UPDATE` or a `DELETE` of the movements leaves the totals as they were, and a balance is answered from them. Only `RecalculateTotalsAsync` repairs them.
- **A write takes several statements.** The horizon read twice, the lock, the stored records, the correction and the cleanup of the rows brought to zero: six round trips more than a write without totals, and one more per interval that the write opens.
- **The first write after the start of an interval is the longer one.** It opens the interval for every combination. Its cost grows with the number of combinations, once per interval.
- **A write dated far back corrects a row per interval** between its period and the horizon.
- **Two writes that touch one combination wait for each other**, as a record of the totals table is one row. Every write takes the rows in the same order, so that two of them do not hold each other. Twelve sessions writing one combination at the same time all succeed, and the totals are exact.
- **A `float` or a `double` resource adds up with a rounding difference.** Its difference is counted in `double`, so a change that is zero in exact arithmetic can leave a tiny value in the totals. Prefer `decimal`.
