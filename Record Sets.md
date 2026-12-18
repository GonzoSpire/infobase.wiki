# Record sets

Records are written as a record set: `RegisterSet<T>`, the records of one register written in one call, like a record set of 1C:Enterprise.

```csharp
await using var session = await store.OpenSessionAsync();

await session.WriteAsync(new RegisterSet<StockMovement>
{
    Recorder = receiptDocumentId,
    Period = receiptDate,
    Records =
    {
        new StockMovement { Movement = MovementType.Income, Warehouse = warehouse, Nomenclature = lens, Quantity = 10m, Amount = 100m },
        new StockMovement { Movement = MovementType.Income, Warehouse = warehouse, Nomenclature = frame, Quantity = 1m, Amount = 7m },
    },
});
```

| Property | Meaning |
|---|---|
| `Records` | The records of the set, written in this order. The line numbers start from 1. |
| `Recorder` | The recorder that owns the set: a `Guid`. Required for a register subordinate to a recorder, forbidden for an independent one. Where the register declares its document kinds in `Recorders`, it is the id of a document of one of them, and a document converts to it: `Recorder = receipt`. |
| `Period` | The period of the set, which an accumulation register gives to all its records. Required for an accumulation register with records, needless for an empty set, and forbidden for an information register, which takes the period of every record. |
| `Filter` | A condition on the fields of the record. Only for an information register with independent write mode: the stored records that match it are deleted before the records of the set are written. |

A filter is not a condition. A condition selects the records a virtual table reads; a filter selects the records a write deletes. The lambda is translated the same way: see [Conditions](Conditions).

## The recorder of a set

The recorder of a set is the id of the document that owns its records. A register says which documents those may be: it declares in `Recorders`, on its attribute, the document kinds whose documents write it, as the list of recorders of a register of 1C:Enterprise does. The `Recorder` stays a `Guid` and a document converts to it, so `Recorder = receipt` on a set writes the id of the receipt, and `Recorder = receiptDocumentId` is the same id given by hand.

- A register which declares no kind takes any recorder id, as every register did before the documents.
- A register with independent write mode declares none: it has no recorder, and a `Recorder` on its set is refused, as above.
- Where the store [checks references](Catalogs#references), a set of a register which declares its kinds is refused before anything is written when its recorder names no stored document of one of them, in the transaction of the application too: "Nothing was written to the register 'document_stock': the recorder '…' of its set names no stored document of the document kinds 'document_receipts', 'document_sale_invoices'." With one declared kind the sentence says "of the document kind 'document_receipts'."
- The usual way to write the movements of a document is `PostAsync`, which gives the document for the recorder of every set of its posting itself, together with its date for the periods the sets name none: [Documents](Documents#posting). A set written here by `WriteAsync` is for the writes the application makes on its own.

## What a write does

`session.WriteAsync(set)` goes through these steps. A disposed session throws `ObjectDisposedException`, and a `T` that is not a register of the store throws `InvalidOperationException`.

**1. The set is prepared, before the database is touched.** The preparation changes the records of the set in place: after the write they hold the periods that were stored, the recorder and the line numbers.

- A register subordinate to a recorder needs `set.Recorder`, and an accumulation register needs `set.Period` when its set has records; without either the write throws `InvalidOperationException`. Every record receives the recorder and `LineNumber` = its index + 1, and a period: an accumulation register takes `set.Period` for all of them, rounded to a second; an information register rounds the period of each record to its own periodicity, and refuses a record of a periodic register written without one. `set.Filter` is not looked at.
- An independent register takes no recorder: a `Recorder` on the set throws `InvalidOperationException`. Its dimensions are the key of its records, so a record with a null in a dimension is rejected with `InvalidOperationException`, and so are two records with one key: the period and the dimensions of a periodic register, the dimensions alone of one without periodicity. A periodic one rounds the period of every record, and refuses a record written without one.
- The `Period` of the set is the one an accumulation register takes. On the set of an information register, subordinate to a recorder or independent, periodic or not, it is refused: every record carries its own period, and `set.Period` would be written with none of them.

**The references come first.** In a store that [checks references](Catalogs#references), the write reads, before anything is written, that the recorder of a register which declares its document kinds names a stored document of one of them, and then, one statement per field of the set which is a reference, that every element or document the records name is stored. One that is not stored refuses the write with `InvalidOperationException` before anything is written, so the records of the register and its totals stay as they were, in the transaction of the application too.

**2. The statements run in one transaction.** The write runs in the transaction of the session when one is open. Without one, it opens a `ReadCommitted` transaction, commits it, and on a failure rolls it back and throws the original exception. In a store that keeps tenants a session has no transaction of its own to open: without one the write throws `InvalidOperationException` before the database is touched, as [Tenants](Tenants#a-session-in-a-store-that-keeps-tenants) says.

**3. The statements, in this order:**

- A register subordinate to a recorder: `DELETE ... WHERE "recorder" = @p`, every earlier record of the recorder.
- An independent register with a `Filter`: `DELETE ... WHERE <filter>`.
- Records in the set: one `INSERT` with a row per record. An independent register without a `Filter` adds `ON CONFLICT (<key>) DO UPDATE SET <every column that is not a dimension> = EXCLUDED.<column>`, or `DO NOTHING` when there is nothing to update. In every other case the `INSERT` is plain.

A set without records only deletes: the records of its recorder, or those that match its filter.

A register that keeps totals does more, before and after the movements: it locks the totals table, opens a new interval when one has begun, reads the stored records of the recorder, and corrects the totals by the difference. See [Totals](Totals#writing).

In the transaction of the session, a failure leaves the transaction to the application: `WriteAsync` neither commits nor rolls back a transaction it did not open.

## Replacing by key

A set of an independent register replaces the stored records with the keys of its records. The key is the period and the dimensions of a periodic register, the dimensions of a register without periodicity. The resources and the requisites of the stored record are overwritten.

```csharp
var day = new DateTimeOffset(2026, 3, 15, 0, 0, 0, TimeSpan.FromHours(3));

await session.WriteAsync(new RegisterSet<Price> { Records = { new Price { Period = day, Nomenclature = lens, PriceType = retail, Value = 100m } } });

// Another time of the same day is the same key, because the period is rounded to the day.
await session.WriteAsync(new RegisterSet<Price> { Records = { new Price { Period = day.AddHours(11), Nomenclature = lens, PriceType = retail, Value = 120m } } });

var price = await session.RecordsAsync<Price>(x => x.Nomenclature == lens);
// One record, with Value 120.
```

## Replacing the records of a recorder

A set of a register subordinate to a recorder replaces every earlier record of the recorder, whatever their periods were. Writing the set of a recorder again is how a document corrects what it wrote. An empty set clears the recorder, and needs no period to: it writes no record.

```csharp
var first = new RegisterSet<DocumentPrice> { Recorder = receipt };
first.Records.Add(new DocumentPrice { Period = at, Nomenclature = lens, Value = 5m });
first.Records.Add(new DocumentPrice { Period = at, Nomenclature = frame, Value = 6m });
await session.WriteAsync(first);

// The recorder is written again with one record: the earlier two are gone.
var second = new RegisterSet<DocumentPrice> { Recorder = receipt };
second.Records.Add(new DocumentPrice { Period = at, Nomenclature = lens, Value = 7m });
await session.WriteAsync(second);

var records = await session.RecordsAsync<DocumentPrice>(x => x.Recorder == receipt);
// One record: Value 7, LineNumber 1.
```

## Deleting with a filter

With a `Filter`, the write first deletes every stored record that matches it, then writes the records of the set as they are.

```csharp
// Stored: (nomenclature, price type, value) = (lens, retail, 100), (lens, wholesale, 101), (frame, retail, 102).
var set = new RegisterSet<Price> { Filter = x => x.PriceType == retail };
set.Records.Add(new Price { Period = day, Nomenclature = frame, PriceType = retail, Value = 120m });
await session.WriteAsync(set);

// Stored: (lens, wholesale, 101), (frame, retail, 120). The record of lens and retail is deleted by the filter.
```

A set without records and with a filter only deletes.

## Transactions

A session has one transaction at a time. A write in the transaction of the session becomes part of it: the application commits or rolls it back with everything else.

```csharp
await session.BeginTransactionAsync();
await session.WriteAsync(receiptStock);
await session.WriteAsync(receiptPrices);
await session.CommitAsync();
```

| Method | Meaning |
|---|---|
| `BeginTransactionAsync(isolationLevel)` | Opens a transaction; `ReadCommitted` by default. A second one on the same session throws `InvalidOperationException`. |
| `CommitAsync` | Commits the transaction. Without one, `InvalidOperationException`; when the transaction is the application's, `InvalidOperationException` too. |
| `RollbackAsync` | Rolls the transaction back. Without one, nothing happens. When the transaction is the application's, `InvalidOperationException`. |

The application may run its own commands on `session.Connection` and `session.Transaction`. `DisposeAsync` of a session closes its connection; a transaction that is still open rolls back with it. A session over the connection of the application closes neither: `store.OpenSessionAsync(connection, transaction)` opens one, and the connection and the transaction are left to the application. Whatever else runs on that connection and in that transaction is one transaction with the writes of the session. In a store that keeps tenants that is the way to work: [Tenants](Tenants).

A register that keeps totals is written in `ReadCommitted` alone: in a transaction of the session with another isolation level, `WriteAsync` throws `InvalidOperationException` before the database is touched. See [Totals](Totals#transactions).

## Concurrency

Concurrent writes are safe. Two sessions writing the same key of an independent register at the same time leave one record with the value of one of them. Twelve sessions writing their own recorders at the same time all succeed, and so do twelve sessions writing one combination of a register that keeps totals: its totals are exact afterwards.

## What to watch for

- **A record is not written without a period.** A period left out is the default of `DateTimeOffset`, the first day of year 1. A record of a periodic information register written with it, and a set of an accumulation register with records and without `Period`, are refused before the database is touched, with the record or the set named: the records the write would replace stay as they were. The refusal is the same in every time zone of the store.

  ```csharp
  // Refused: The register 'prices' is periodic, and record 2 of the set has no period: set Period of the record.
  await session.WriteAsync(new RegisterSet<Price>
  {
      Records = { new Price { Period = day, Nomenclature = lens, PriceType = retail, Value = 100m }, new Price { Nomenclature = frame, PriceType = retail, Value = 7m } },
  });

  // Refused: The register 'stock' takes one period for all its records from the set: set Period of the set.
  await session.WriteAsync(new RegisterSet<StockMovement>
  {
      Recorder = receiptDocumentId,
      Records = { new StockMovement { Movement = MovementType.Income, Warehouse = warehouse, Nomenclature = lens, Quantity = 10m, Amount = 100m } },
  });
  ```

  The refusal tells a period left out by the default of `DateTimeOffset` alone: a period given by hand on the first day of year 1 is written like any other. See [Time and periodicity](Time-and-Periodicity#the-period-of-a-record).

- **`Period` on the set is for an accumulation register.** An information register takes the period of every record, and a `Period` on its set is refused, as a `Recorder` on the set of an independent register is: none of its records would be written with it.

  ```csharp
  // Refused: The register 'prices' is an information register: every record has its own period, and the Period of the set is not looked at.
  await session.WriteAsync(new RegisterSet<Price> { Period = day, Records = { new Price { Period = day, Nomenclature = lens, PriceType = retail, Value = 100m } } });
  ```

- **A `Filter` switches the replacement by key off.** A record of the set whose key is the key of a stored record outside the filter is a primary key violation, not a replacement.
- **The preparation changes the records of the set.** After a write, the records hold rounded periods; for a register with a recorder they hold the recorder and their line numbers.
