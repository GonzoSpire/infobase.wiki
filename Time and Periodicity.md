# Time and periodicity

## The period of a record

`Period` of a record is a `DateTimeOffset`. An information register takes it from every record. An accumulation register has one period for the whole set of a recorder, `set.Period`: all the records of the set receive it.

When a record is written, its period is rounded down to the periodicity of its register. So a combination of dimensions has at most one record per interval, and a price written at 10:30 and at 21:30 of one day is one price, written twice. An accumulation register is always exact to a second: the fractions of a second are dropped. A register without periodicity stores no period: the property keeps the value it was given, and nothing reads it.

A periodic register is not written without a period. A record left at the default of `DateTimeOffset`, which is `0001-01-01 00:00 +00:00`, is refused before the database is touched: a record of an information register by its number in the set, and a set of an accumulation register with records and without `Period` as a whole. An empty set needs no period, as it writes no record. What a write would have stored was a record of the year 1, counted in every slice and every balance read after that year. The refusal is the same in every time zone of the store; [record sets](Record-Sets#what-to-watch-for) has the sentences.

`Period` on the set is the one an accumulation register gives to all its records. On the set of an information register it is refused, whether the register is periodic or not: every record carries its own.

## The intervals

| `RegisterPeriodicity` | An interval starts |
|---|---|
| `NonPeriodic` | There is no period. |
| `Second` | At every second; the fractions of a second are dropped. |
| `Day` | At midnight of every day. |
| `Week` | On Monday. |
| `Decade` | On days 1, 11 and 21 of the month. |
| `Month` | On the first day of the month. |
| `Quarter` | On the first of January, April, July and October. |
| `HalfYear` | On the first of January and the first of July. |
| `Year` | On the first of January. |

`RegisterPeriod.Normalize(periodicity, value, zone)` rounds one moment down, in the zone of the store, which `ReadTimeZoneAsync` answers. For 15 March 2026 at 10:30:45.678, in a zone at UTC+3:

| Periodicity | The start of the interval |
|---|---|
| `Second` | 15 March 2026, 10:30:45 |
| `Day` | 15 March 2026, midnight |
| `Week` | Monday 9 March 2026: the 15th is a Sunday |
| `Decade` | 11 March 2026: days 1 to 10 start on the 1st, 11 to 20 on the 11th, 21 to the end of the month on the 21st |
| `Month` | 1 March 2026 |
| `Quarter` | 1 April 2026, for a moment of 15 May 2026 |
| `HalfYear` | 1 July 2026, for a moment of 15 September 2026 |
| `Year` | 1 January 2026 |

### The ends of the clock

A start of interval never fails on a period a `DateTimeOffset` can hold, at either end of the clock.

East of UTC the start of an interval on the first day of year 1 lies before the first moment a `DateTimeOffset` holds, as midnight of 1 January at UTC+3 is: `Normalize` answers `DateTimeOffset.MinValue` for it. A period of that day is given by hand alone: a record left without a period is refused, not rounded.

The calendar of .NET ends on 31 December 9999. In a zone east of UTC the last hours of that day are the first day of year 10000 on the clock of the zone, and they are rounded for what they are: a period exact to a second stays where it is, and by a day or a longer interval it is the start of 1 January 10000. That start is answered as the moment it stands for, with the offset of UTC, since no `DateTimeOffset` holds a clock of year 10000.

For 31 December 9999 at 23:30 UTC, which is 00:30 on 1 January 10000 at UTC+3:

| Periodicity | The start of the interval |
|---|---|
| `Second` | The period itself, `9999-12-31 23:30:00 +00:00` |
| `Day`, `Decade`, `Month`, `Quarter`, `HalfYear`, `Year` | `9999-12-31 21:00:00 +00:00`: midnight of 1 January 10000 at UTC+3 |
| `Week` | Monday 27 December 9999, `00:00 +03:00`: the first of January 10000 is a Saturday |

West of UTC, and at UTC, the last hours of year 9999 are still the last day of year 9999, and nothing changes there. The turnover tables cut their intervals in SQL, where PostgreSQL has a clock far past year 9999, and answer the same start for that day.

The last interval whose start the clock holds has none after it. A movement there is written like any other, and it changes no row of totals: there is no interval to carry it to. See [Totals](Totals#writing).

### A midnight the zone skips

Some zones put their clocks forward at midnight, and that midnight is on no clock: the clocks go from `23:59:59` to `01:00:00`. `Africa/Cairo`, `America/Havana`, `Asia/Beirut`, `America/Santiago` and `Atlantic/Azores` do, in the years around 2026.

A start of interval is a clock time, and the rounding reads it in the zone of the store. A clock the zone skips stands for the moment the interval began: it is read with the offset in effect before the clocks were put forward, as PostgreSQL reads it. In Cairo on 24 April 2026, where the offset is +2 before the clocks are put forward and +3 after:

| The moment | `Normalize(Day)` |
|---|---|
| `2026-04-23 22:00 UTC`, the first instant of the day: `01:00` on the clock of Cairo | `2026-04-24 00:00 +02:00`, which is that instant |
| `2026-04-24 09:00 UTC`, noon on the clock of Cairo | the same |
| `2026-04-23 21:59:59 UTC`, a second before the day began | `2026-04-23 00:00 +02:00` |

The start carries the offset of the day before: a clock that was never shown that day, at the instant the day began. It is the instant that is stored, and the turnover tables and the totals start the day there too: the rounding reads the zone [as PostgreSQL does, from the rules the server keeps](#the-time-zone-of-the-store).

The same holds for a week or a month that starts on a midnight the zone skips, and for the interval that follows one: a register with totals is written the day before as on any other day.

## Moments and boundaries

A slice and a balance are built on a `RegisterMoment`. It is a moment or a boundary, and the difference is what happens to the records with the period equal to it:

| | The records with the period equal to it | `SliceLastAsync` | `SliceFirstAsync` | `BalanceAsync` |
|---|---|---|---|---|
| A moment: `RegisterMoment.At(m)` | Belong to it | `"period" <= m` | `"period" >= m` | `"period" <= m` |
| A boundary: `RegisterMoment.StartOf(m)` | Are left after it | `"period" < m` | `"period" > m` | `"period" < m` |

A `DateTimeOffset` converts to a moment by itself, as in 1C:Enterprise: a date without time is a boundary, the start of that day, and a date with time is a moment.

```csharp
await session.BalanceAsync<StockMovement>(day, mine);                          // day at 00:00: a boundary, the start of the day
await session.BalanceAsync<StockMovement>(day.AddHours(12), mine);             // a moment
await session.BalanceAsync<StockMovement>(RegisterMoment.StartOf(nextDay), mine);
await session.BalanceAsync<StockMovement>(RegisterMoment.At(midnight), mine);  // midnight as a moment, to include the records of midnight
```

A date without time is a boundary **in its own offset**. `2026-03-15T00:00:00+03:00` is a boundary; the same instant written as `2026-03-14T21:00:00Z` is a moment, because its clock says nine in the evening. When the days of the application are those of the time zone of the store, build the dates with the offset of that zone, which [`ToMoment` on the zone of the store](#how-the-zone-reads-a-clock) reads from a clock time, or say `StartOf` in words.

## The time zone of the store

The time zone of the store plays the part of the server time in 1C:Enterprise. Periods are rounded in it, and the intervals of the turnover tables and of the totals are counted in it. It is the zone of the machine by default; `WithTimeZone` changes it.

```csharp
var store = new InfobaseStore(options => options
    .WithConnectionString(connectionString)
    .WithTimeZone(TimeZoneInfo.FindSystemTimeZoneById("Europe/Berlin"))
    .Register<Price>());
```

Four things follow from the zone:

- **The interval is counted in the zone.** Half past midnight of 15 March at UTC+5 is still the 14th at UTC+3: for a store at UTC+3, a day register rounds that moment to 14 March.
- **The period carries the offset of the zone at the start of the interval.** In New York the clocks go forward on 8 March 2026: noon is at UTC-4 and midnight at UTC-5, so the start of that day is 05:00 UTC with the offset of -5.
- **PostgreSQL needs an IANA id of the zone.** The store takes the `Id` of the zone when it is one, as `Europe/Berlin`; else it converts the Windows id of the zone, as `W. Europe Standard Time`; a fixed zone at zero without summer time is `UTC`. A zone with none of these cannot build a store: `NotSupportedException`.
- **The rules of the zone are those PostgreSQL keeps.** `WithTimeZone` names the zone, and the data of .NET says nothing more about it. The store reads the rules of the zone from the server once, rounds every period in them, and its SQL cuts every interval by the same rules. The rounding and the tables read one clock, whatever the data of .NET on the machine is, and that data is not one from a platform to the other.

The zone is not stored with a record. A `DateTimeOffset` goes to PostgreSQL as UTC, and the server compares instants; the zone is only the clock in which intervals are cut.

### Where the rounding and the SQL disagreed

Paraguay stopped putting its clocks back in October of 2024. PostgreSQL 18 knows it; the ICU of a machine may not. For a store at `America/Asuncion`, on 16 June 2026 at 03:30 UTC:

| | The clock of the zone | The day |
|---|---|---|
| PostgreSQL 18 | 00:30 on 16 June, at UTC-3 | 16 June |
| .NET, where its data knows nothing of the change | 23:30 on 15 June, at UTC-4 | 15 June |

Until the zone was read from PostgreSQL, a movement at that instant was of the 16th to the turnover tables, which cut their intervals in SQL, and of the 15th to the rounding, which read the rules in .NET. After `RecalculateTotalsAsync` the rows of the totals stood on the midnight of PostgreSQL; the rounding looked for a row on the midnight of .NET, an hour later, found none, and every balance summed the movements. Then a write put a row on the midnight of .NET, with its difference alone, and from the next day on a balance answered that difference alone: 2 on hand where 14 were.

### Reading the zone

The store reads the rules of its zone from PostgreSQL by itself. The first session which rounds a period reads them, once for the store, and no session after it does.

```csharp
// A session reads the zone by itself: the write rounds the period in it.
await session.WriteAsync(receipt);

// An application which builds a statement itself reads the zone first.
var zone = await store.ReadTimeZoneAsync();
var start = RegisterPeriod.Normalize(RegisterPeriodicity.Day, noon, zone);
SqlStatement statement = store.Sql.Balance<MonthlyStockMovement>(noon, mine);
```

| Who needs the zone | How it is read |
|---|---|
| A session: a write, `RecalculateTotalsAsync`, `BalanceAsync`, `BalanceAndTurnoversAsync` | By itself, before the period is rounded |
| The application, for a statement of `store.Sql` that rounds a moment: `Balance` of a register that keeps totals, `BalanceAndTurnovers` by intervals or of a register that keeps totals | By `ReadTimeZoneAsync`, before the statement is built; until then the statement throws `InvalidOperationException`, which says so |

The read takes about half a second, once for a store: it walks the clock for the transitions of the zone, from the first day of year 1 to the year 2900, past which the zone answers by the calendar of 400 years, as PostgreSQL does. Two sessions which round a period at the same time may both read the zone, and the server answers the same to both.

The zone is read once and never again. A server which changes its zone data under a store that runs is not seen by the rounding: build the store again after such a change. A zone PostgreSQL does not know is refused by the read, `NotSupportedException`: the data of the machine may know a zone which the data of the server has not yet.

### How the zone reads a clock

`ToMoment` answers the moment a clock time of the zone stands for, as PostgreSQL reads it, whatever the `Kind` of the `DateTime` is. In Asuncion, `zone.ToMoment(new DateTime(2026, 6, 16, 0, 30))` is `2026-06-16 00:30 -03:00`: half past midnight on the clock of the zone, half past three in UTC.

| The clock time | The moment it stands for |
|---|---|
| One the zone skips, as 02:30 of the night the clocks go forward in Berlin, 29 March 2026 | Read with the offset in effect before the change: `2026-03-29 02:30 +01:00` |
| One the zone shows twice, as 02:30 of the night the clocks go back, 25 October 2026 | The later of its two moments: `2026-10-25 02:30 +01:00` |
| Before the first transition of a zone, where its clock keeps seconds, or where its offset stands further than 14 hours from UTC, as the first clocks of Alaska did | The moment with the offset of UTC: no `DateTimeOffset` holds that clock with its offset |
| East of UTC, before the first moment a `DateTimeOffset` holds | `DateTimeOffset.MinValue` |
| West of UTC, past the last moment a `DateTimeOffset` holds | None: `ArgumentOutOfRangeException` |

## The intervals of the turnover tables

`TurnoversAsync` and `BalanceAndTurnoversAsync` cut the period into intervals: `TurnoverPeriodicity.None` for the whole period, `Record` for a row per recorder, or one of the seven intervals of the first table. An interval starts where that table says, in the time zone of the store, and the `period` of a row is that start.

```csharp
// With a store at UTC+3, a movement at one in the morning of 15 March belongs to the 15th,
// although in UTC it is still the 14th.
var rows = await session.TurnoversAsync<StockMovement, StockTurnoverRow>(
    fifteenth, sixteenth, TurnoverPeriodicity.Day, x => x.Warehouse == warehouse);
```

The bounds of the period are compared as instants: a record belongs to the period when its period is not before `begin` and is before `end`.

## The intervals of the totals

A balance register that keeps totals has one row per combination of dimensions and start of an interval, by `TotalsPeriodicity` of its attribute: `Day` to `Year`, with the starts of the first table, counted in the time zone of the store. See [Totals](Totals).

```csharp
// A receipt at 23:00 on the 31st of March is March on the wall clock of the store,
// whatever the zone of the server is: the first row of the totals by month is the first of April.
await session.WriteAsync(receiptAtElevenOnTheThirtyFirst);
await session.RecalculateTotalsAsync<MonthlyStockMovement>();
```
