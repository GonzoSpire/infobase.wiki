# Documents

A document is written on its own, as an element is, or posted together with the records it puts in the registers, as a document of 1C:Enterprise is posted with its movements. A document kind is one table in the schema `doc` that stores the documents of one document class. The class is declared with attributes, as a record class and an element class are: a class marked with `[Document]` that inherits `Document`, with its requisites marked `[Requisite]`. The attributes, the base class, `Posting` and the enumeration of the periodicities live in the namespace `Infobase.Documents`; `[Requisite]` and `Ref<TElement>` live in `Infobase`, shared with the registers and the catalogs.

```csharp
using Infobase;
using Infobase.Documents;

// Goods received into a store: the number is a string of at most 11 characters,
// unique and numbered within the year of the date of the document, as in 1C. A date is required.
// The store the goods went into is a requisite which is a reference.
[Document("document_receipts", NumberLength = 11, NumberPeriodicity = NumberPeriodicity.Year)]
public sealed class Receipt : Document
{
    [Requisite] public Ref<Warehouse> Store { get; set; }
}

// An invoice for a sale: numbers of 11 characters, unique and numbered within the month of the date.
[Document("document_sale_invoices", NumberLength = 11, NumberPeriodicity = NumberPeriodicity.Month)]
public sealed class SaleInvoice : Document
{
    [Requisite] public Ref<Partner> Customer { get; set; }
}

// A payment: numbers of 11 characters, unique and numbered across the whole document kind.
[Document("document_payments", NumberLength = 11)]
public sealed class Payment : Document
{
}

// An adjustment: a document kind without numbers, whose requisites refer to documents of other kinds.
[Document("document_adjustments")]
public sealed class Adjustment : Document
{
    [Requisite] public Ref<Receipt>? Corrects { get; set; }
    [Requisite] public Ref<SaleInvoice>? Invoice { get; set; }
}

// A register declares in Recorders the document kinds whose documents write it:
// only a posting of one of them puts records into it.
[AccumulationRegister("document_stock", TotalsPeriodicity = RegisterPeriodicity.Month, Recorders = [typeof(Receipt), typeof(SaleInvoice)])]
public sealed class DocumentStockMovement : AccumulationRecord
{
    [Dimension] public Guid Warehouse { get; set; }
    [Dimension] public Guid Nomenclature { get; set; }
    [Resource] public decimal Quantity { get; set; }
}
```

The kinds above are the ones the tests run on; beside `document_stock` they are written by a turnover register, `document_sales`, and by a periodic information register subordinate to a recorder, `document_reserves`, both by the sale invoices alone: [Record sets](Record-Sets). The example of the [README](https://github.com/GonzoSpire/infobase#quick-start) posts its receipt, declared on the table `receipts` with a `Warehouse` requisite, into its register `stock` in the same shape, and the test of the README example runs it as it is written there.

The store is built with `Document<T>()`, `Document(Type)` or `DocumentFrom(Assembly)`, next to `Register<T>()` and `Catalog<T>()`. A store whose model has no document kind is what it was: its script has no schema `doc`, and none of its statements names one.

```csharp
await using var store = new InfobaseStore(options => options
    .WithConnectionString(connectionString)
    .Register<DocumentStockMovement>()
    .Document<Receipt>());
```

## The settings of a document kind

| Setting | Meaning | Default |
|---|---|---|
| `Name` | The name of the table, in the schema `doc`. It matches `^[a-z][a-z0-9_]{0,52}$`: up to 53 characters, so that `ux_<name>_number` fits in the 63 bytes PostgreSQL gives an identifier. A longer one is refused when the store is built. | none |
| `NumberLength` | Maximum length of the number of a document, a string. Zero: the document kind has no numbers, and a document of it stores none. | 0 |
| `NumberPeriodicity` | The span cut from the `Date` of a document, in the zone of the store, within which the numbers are unique and numbered: `NonPeriodic`, `Day`, `Month`, `Quarter` or `Year`. | `NonPeriodic` |

A document kind, a catalog and a register may share a name: they live in three schemas. Two document kinds may not.

## The standard attributes

Every document has them, and which a document kind stores follows from its settings. A standard attribute the document kind does not store is left out of a write, as `Period` of a record of a register without periodicity: it is reset on the object before the statement.

| Property | Column | Stored when |
|---|---|---|
| `Id` | `id` | always: the primary key. A document written without one gets it before the statement, and it is set on the object |
| `Number` | `number`, `varchar(NumberLength)` | `NumberLength` is not zero. A document written without one gets it from the numbering, and the number is set on the object |
| `NumberPrefix` | never | an insert into a document kind with numbers reads it, for a document written without a number |
| `Date` | `date`, `timestamptz` | always: a document is not written without one, and a write keeps it to a second, what stands below cut |
| `Posted` | `posted` | always, and the library's alone: a posting sets it, an unposting and a deletion mark clear it |
| `DeletionMark` | `deletion_mark` | always, and the library's: `SetDeletionMarkAsync` sets and clears it |
| `Version` | `("xmin"::text)::bigint` | never: it is the system column `xmin` of the row, which every reader answers |

Then come the requisites, each in the order of its declaration, as a column of the snake_case form of its property, or of `ColumnName`. A document converts implicitly to its id, so `Recorder = receipt` writes the id of the receipt on a record set.

In a store that keeps tenants the table starts with the column `tenant_id`, and the primary key is `(tenant_id, id)`: [Tenants](Tenants).

## The version of a document

The version of a document is the system column `xmin` of its row, as the version of an element is: it is what tells the document as it was read from the same document changed since, as the optimistic lock of 1C:Enterprise does.

- Every reader answers the version with the document. A document that was not read has none: its `Version` is 0.
- An insert, an update and a posting set the version on the object, so that it can be written again right after it was written.
- An update and a posting write only while the stored row is still of the version the document carries. A document without a version is refused before the database is touched; one whose row is of another version is refused by the statement: another session changed it since it was read.
- `UnpostAsync`, `DeleteAsync` and `SetDeletionMarkAsync` check the version when the application gives one, after the id, and refuse the same way.
- A mark, an unposting and a posting change the version of the document: read it again before you change it again.
- `Version` is no field of a condition: it is no column of the table.

## Rules of a document class

- It has `[Document]` alone, not `[Catalog]` and not a register attribute: a class is one of them.
- It is a non-abstract class with a public parameterless constructor, and it inherits `Document`.
- Its name matches the pattern of `Name` above. It names the table `doc.<name>`, its constraint `pk_<name>` and its indexes `ux_<name>_number` and `ix_<name>_date`.
- A requisite is a public instance property with a public getter and setter, marked `[Requisite]`. `ColumnName` replaces the snake_case form of its name; `SqlType` replaces the PostgreSQL type derived from the property. The types are those of [a field of a record](Registers#the-fields), an enumeration and a reference among them: a requisite of a document can be a reference to an element of a catalog or to a document of a document kind.
- The column of a requisite is none of `id`, `number`, `number_period`, `date`, `posted`, `deletion_mark` and `version`.

### Checks at the build of the store

Rejected with `InvalidOperationException` unless said otherwise. The fragments in quotes are what the tests assert.

The class:

- has no `[Document]`: "has no [Document] attribute." Has `[Document]` and `[Catalog]`: "has both [Document] and [Catalog]; a class is one of them, a document class or an element class." Has `[Document]` and a register attribute: "has both [Document] and a register attribute".
- is not a non-abstract class with a public parameterless constructor: "public parameterless constructor". Does not inherit `Document`: "is a document kind: it must inherit Document".
- has a name outside the pattern: "must start with a lowercase letter".
- has a negative `NumberLength`: "has a negative length".
- has a periodicity and no numbers: "has the number periodicity Month and no number: set NumberLength, or NonPeriodic".

A requisite:

- is not a public property with a public getter and setter: "public getter and setter".
- maps to a column every document table uses: "which every document table uses for its own columns".
- repeats the column of another: "more than one field with the column".
- is marked `[Dimension]` or `[Resource]`: `NotSupportedException`, "a field of a document is a requisite." Carries two field attributes: "is marked with 2 field attributes". Has a type outside the supported ones: `NotSupportedException`.
- maps to the column of the tenant of a store that keeps tenants: "which is the tenant of the store".

The model:

- the same document class twice: "is registered more than once". The same name twice: "The document kind name 'document_receipts' is used by more than one document class."
- a reference of a requisite which names a class that inherits `Document` and is not a document kind of the store: "The reference of the requisite 'Corrects' of the document kind 'document_adjustments' is to '…', which is not a document kind of this store. Add it with Document<T>() or DocumentFrom()." A class which inherits no `Document` has the sentence of a catalog: [references](Catalogs#references).
- a recorder a register declares which is not a document kind of the store: "The recorder '…' of the register 'document_stock' is not a document kind of this store. Add it with Document<T>() or DocumentFrom()." A register which declares `Recorders` and has independent write mode is refused by the inspector of the register: "has Recorders and independent write mode: a register which documents write is subordinate to a recorder. Set WriteMode to RecorderSubordinate, or leave Recorders out."

## The recorders a register declares

`Recorders` is a property of `[InformationRegister]` and of `[AccumulationRegister]`: the document kinds whose documents write the register, as the list of recorders of a register of 1C:Enterprise is.

```csharp
// A balance register with totals by month, written by receipts and by sale invoices.
[AccumulationRegister("document_stock", TotalsPeriodicity = RegisterPeriodicity.Month, Recorders = [typeof(Receipt), typeof(SaleInvoice)])]
public sealed class DocumentStockMovement : AccumulationRecord { /* … */ }

// An information register subordinate to a recorder, written by sale invoices alone.
[InformationRegister("document_reserves", Periodicity = RegisterPeriodicity.Day, WriteMode = RegisterWriteMode.RecorderSubordinate, Recorders = [typeof(SaleInvoice)])]
public sealed class DocumentReserve : InformationRecord { /* … */ }
```

- The `Recorder` of a record and of a record set stays a `Guid?`: a document converts to it, `Recorder = receipt`.
- A register which declares none takes any recorder id, as every register did before the documents: its statements are what they were.
- A register with independent write mode declares none: it has no recorder, and `Recorders` on its attribute is refused, as [the rules](#checks-at-the-build-of-the-store) say.
- Where the store [checks references](Catalogs#references), a set of a register which declares its kinds is refused before anything is written when its recorder names no stored document of one of them: "Nothing was written to the register 'document_stock': the recorder '…' of its set names no stored document of the document kinds 'document_receipts', 'document_sale_invoices'." With one kind the sentence says "of the document kind 'document_receipts'." The read is one statement, and nothing is written while it fails, in the transaction of the caller too:

```sql
SELECT EXISTS (SELECT 1 FROM "doc"."document_receipts" WHERE "id" = @p0) OR EXISTS (SELECT 1 FROM "doc"."document_sale_invoices" WHERE "id" = @p0)
```

- The usual way to write the movements of a document is `PostAsync`, which gives the document for the recorder of its sets itself: [posting](#posting). A set written by `WriteAsync` is for the writes the application makes on its own.
- The kind of the document behind a recorder is not stored: the column stays one `uuid`, and a reader answers `Recorder` as a `Guid`. It is a difference from 1C:Enterprise, where the recorder of a record is a composite reference: [what is not here](#what-is-not-here).

## Numbers and their periods

A document kind with `NumberLength` gives a number to a document written without one: the `NumberPrefix` of the document and the next number of its period, in all the digits the number has left after the prefix. As in the [autonumbering](Catalogs#autonumbering) of a catalog, the next number is one more than the greatest number stored of that form in that period. 1C:Enterprise issues its numbers by spaces the same way: one space for a document kind and the period of its numbers, and one number after the greatest per prefix, with leading zeros. The library keeps no counter and adds no table: the numbers stored are the counter, where 1C:Enterprise keeps the greatest number it has issued in memory and reads the database once for each space and prefix.

```csharp
var day = new DateTimeOffset(2026, 3, 15, 12, 30, 45, TimeSpan.FromHours(3));

// A receipt written without a number gets the first one of the year of its date.
var receipt = new Receipt { Date = day, NumberPrefix = "AB" };
await session.InsertAsync(receipt);
// receipt.Number is "AB000000001"

// The next one of the period follows; another year starts from one again.
var second = new Receipt { Date = day.AddDays(1), NumberPrefix = "AB" };
await session.InsertAsync(second);
// second.Number is "AB000000002"

// A number given by hand is kept as it is, and it moves the numbering past it.
var given = new Receipt { Date = day, Number = "AB000000900" };
await session.InsertAsync(given);

var box = new Receipt { Date = day, NumberPrefix = "AB" };
await session.InsertAsync(box);
// box.Number is "AB000000901"
```

- **The period of a number.** Where the numbers are unique within a period, the table carries the column `number_period`: the start of the period of the date, as an instant. The period is cut by PostgreSQL, `date_trunc('<unit>', @date AT TIME ZONE @zone) AT TIME ZONE @zone`, in the zone of the store; the same expression stands in the insert, in the update, in the search by number, in the lock and in the read of the greatest number, so that they all mean one period. A write of a document reads no rule of the zone: `ReadTimeZoneAsync` is not needed for it. Two stores in two zones on one table each cut the period by its own: the last hours of a year by UTC are still that year twelve hours behind it and already the next one fourteen hours ahead of it, and each store numbers its own year from one.
- **The lock.** A numbered write locks the series before it reads the greatest number stored, so that two writes never take one number: `SELECT pg_advisory_xact_lock(hashtextextended('doc.document_receipts|' || extract(epoch FROM <period>)::text, 0))`, or `hashtextextended('doc.document_payments', 0)` where the numbers are unique across the whole kind. The lock is one of the transaction, and it lives until the transaction ends: in the transaction of the application, as long as the application keeps it open. A write of a number given by hand takes no lock.
- **`ReadCommitted` alone.** Under another isolation level the greatest number would be read as of the start of the transaction, not as it stands after the wait for the lock. A numbered write in such a transaction is refused before the database is touched: "The document kind 'document_receipts' gives numbers to documents written without one, which reads the greatest number stored before it writes: number its documents in a transaction of the isolation level ReadCommitted." A number given by hand is written as in any document kind.
- **The form of the number.** A numbered number is the prefix and digits in all the room left: `AB000000001` in a number of eleven after a prefix of two. The numbering counts only the numbers of that form. A number given by hand of another form, `AB9` or `9`, is no number to go past, and it is never a number the library can give, so nothing collides. An application that keeps a number in the number of a document writes it in all the digits. 1C:Enterprise increases the right numeric part of any greatest number, as of any greatest code, whatever its form: a number given by hand of another form can be the greatest there, and the numberer goes on from it, until that number is corrected or deleted ([1C:ИТС, «Автонумерация»](https://its.1c.ru/db/content/metod8dev/src/developers/platform/metod/applied/i8102745.htm), [«Особенности работы механизма автонумерации»](https://its.1c.ru/db/metod8dev/content/1550/hdoc)). Here such a number is left alone, which is a difference.
- **A rollback, a delete.** A transaction that is rolled back gives its number back, as nothing is stored but the document. The number of a deleted document that was the greatest of its period is taken again.
- **An update never numbers.** A stored document of a document kind with numbers is refused when it is written without one: "The document kind 'document_receipts' has numbers, and the number of the document '…' is empty: every document of a document kind with numbers has one."
- **When the numbers are used up.** When every number of the digits left is stored, the document cannot be numbered: "The document '…' cannot be numbered in the period of its date in the document kind 'document_receipts': every number of 3 digits after the prefix 'AB' is taken."
- **What stays on the object.** A number the library gave stays on the document when its write is refused, as its id does. To have it numbered again, set its `Number` to null before the next write.
- **In a store that keeps tenants** every tenant numbers from its own documents, and its lock is its own: [Tenants](Tenants).

## Writing a document

A document is written on its own, in the transaction of the session or in one of its own. `InsertAsync` and `UpdateAsync` are the methods of the session for an element and for a document alike: a class of the store is a document class or an element class, and the method writes it as its kind is written. In a store that keeps tenants, in the transaction of the application alone: [Tenants](Tenants).

```csharp
// A document written on its own is not posted: its movements, if it has any, are written apart.
var receipt = new Receipt { Date = day.AddHours(12), Store = warehouse };
await session.InsertAsync(receipt);
// receipt.Id, receipt.Number and receipt.Version are set

// The document carries the version of its row: an update writes only while the row is of that version.
receipt.Store = anotherWarehouse;
await session.UpdateAsync(receipt);

await session.DeleteAsync<Receipt>(receipt.Id, receipt.Version);
```

- `InsertAsync` inserts a document. A document without an id gets one before the statement. A document is never inserted posted and never inserted marked, whatever the object says: `Posted` and `DeletionMark` are set to false. The version of the new row is set on the object after the statement. In a document kind with numbers a document written without a number gets the next one of the period of its date, and the number is set on the object too.
- `UpdateAsync` writes a stored document: its number, its date and its requisites. Its posted flag and its deletion mark stay, whatever the object says. A document that is not stored is refused, and so is one without an id, and one without a version, which was not read. Nothing is written when the stored row is of another version. The version of the written row is set on the object after the statement.
- The date of the document is kept to a second, what stands below cut. An update cuts the period of the number again from the date it is written with: a document moved by its date to another period is found by its number there, and an object read before the move is refused by the next update, as its version is not the row's any more.
- The statements answer the version of the row they wrote, by `RETURNING ("xmin"::text)::bigint`. No row answered means a check failed, and the database is asked which one did: on the happy path there is no extra round trip.

An insert into a document kind with periodic numbers is one statement, and it answers the version of the new row:

```sql
INSERT INTO "doc"."document_receipts" ("id", "number", "number_period", "date", "posted", "deletion_mark", "store")
VALUES
    (@p0, @p1, date_trunc('year', @p2 AT TIME ZONE @p5) AT TIME ZONE @p5, @p2, @p4, false, @p3)
RETURNING ("xmin"::text)::bigint
```

An update writes the document as it was read, by its version, and leaves the mark and the posted flag alone unless the write says what `posted` becomes, as a posting does:

```sql
UPDATE "doc"."document_receipts" AS "stored"
SET "number" = @p0, "number_period" = date_trunc('year', @p1 AT TIME ZONE @p3) AT TIME ZONE @p3, "date" = @p1, "store" = @p2
WHERE "stored"."id" = @p4
  AND ("stored"."xmin"::text)::bigint = @p5
RETURNING ("xmin"::text)::bigint
```

Where the store checks references the statement carries the check of every requisite which is one, next to the others: `WHERE (@p3::uuid = '00000000-0000-0000-0000-000000000000'::uuid OR EXISTS (SELECT 1 FROM "cat"."warehouses" WHERE "id" = @p3::uuid))`. A NULL and the empty reference name nothing, and pass: [references](#references-to-a-document).

### What is refused before the database is touched

`InvalidOperationException`, and nothing reaches the database:

- a document without a date: "The document '…' of the document kind 'document_receipts' has no date: every document has one." The id of a new document is set before the refusal, so that the application can refer to it right away.
- a number longer than `NumberLength`: "The number '123456789012' of the document '…' has 12 characters; the number of the document kind 'document_payments' has at most 11."
- in a document kind with numbers, a prefix that leaves no digit of the number: "The prefix '01234567890' of the number of the document '…' leaves no digit in the number of the document kind 'document_receipts', which has at most 11 characters." The prefix is looked at when the document is to be numbered, and only then.
- an update of a document without an id: "The document of the document kind 'document_receipts' has no id: an update writes a stored document. Set its Id, or insert it." Without a version: "The document '…' of the document kind 'document_receipts' has no version: an update writes a document as it was read. Read it first, change it, then write it."
- an update of a document without a number in a document kind with numbers: [the sentence above](#numbers-and-their-periods).

### What the statement itself checks

- The document is stored, on an update: "The document '…' is not stored in the document kind 'document_receipts'."
- The document is still of the version it was read with: "The document '…' of the document kind 'document_receipts' was changed by another session since it was read: read it again and repeat the change."
- Where the store checks references, a requisite which is one names a stored element of its catalog or a stored document of its document kind: "The requisite 'Corrects' of the document '…' names the document '…' of the document kind 'document_receipts', which is not stored."

### Uniqueness

The primary key and the index of the numbers are what makes a document unique. A violation reaches the application as an `InvalidOperationException` from the methods of the session; the statements alone answer the exception of PostgreSQL.

- the id of a stored document: "'…' is already stored in the document kind 'document_receipts': insert a new document, or update the stored one."
- a number: "The number 'AB000000900' of the document '…' is not unique among the documents of the year of the date 2026-03-15T12:30:45.0000000+00:00 in the document kind 'document_receipts'.", or "is not unique in the document kind 'document_payments'." where the numbers are unique across it.

In a store that keeps tenants an id and a number are unique within a tenant: two tenants can hold one number, and each numbers its own from one.

A violation inside a transaction, the session's or the application's, aborted that transaction: the sentence ends with "The transaction is aborted: roll it back.", and the exception of PostgreSQL stays as the inner exception. Without a transaction the write had one of its own, which is gone with the error, and the session is free to go on.

## Posting

`PostAsync` writes a document together with the record sets it puts in the registers, in one transaction, and sets `Posted`. The sets are given to a `Posting`, and the collection initializer adds them in the order they are written in:

```csharp
var day = new DateTimeOffset(2026, 3, 15, 12, 0, 0, TimeSpan.FromHours(3));
var invoice = new SaleInvoice { Date = day, NumberPrefix = "AB" };
await session.PostAsync(new Posting(invoice)
{
    new RegisterSet<DocumentStockMovement>
    {
        Records = { new DocumentStockMovement { Movement = MovementType.Income, Warehouse = warehouse, Nomenclature = lens, Quantity = 10m } },
    },
    new RegisterSet<DocumentSale>
    {
        Records = { new DocumentSale { Warehouse = warehouse, Quantity = 4m, Customer = customer } },
    },
});
```

- **A new document is inserted as it is posted**; a stored one is written as an update writes it, by the version it was read with. A document written without a number is numbered first, as an insert numbers it. The object comes back posted, with the version of the written row.
- **The recorder of every set is the document**, whatever the set says, and a set which names no period takes the `Date` of the document: the `Period` of the set of an accumulation register, and the period of every record of a periodic information register which names none. The periods are then rounded as a write rounds them: a record of a register periodic by the day takes the day of the date. A set which names a period keeps it.
- **Only a register which declares the document kind takes a set of the posting.** A set of another register refuses the posting before anything is written: "The document kind 'document_sale_invoices' does not write the register 'stock': a register declares in Recorders the document kinds whose documents write it." A set of a class which is not a register of the store is refused too: "'…' is not a register of this store. Add it with Register<T>() or RegisterFrom()." And so are two sets of one register: "The posting of the document '…' has more than one set of the register 'document_sales': one set, one register."
- **Every set is checked, and its references are read, before the first statement of the write.** When anything is refused nothing is written, in the transaction of the caller too: the posting of an invoice whose records name a missing customer writes neither the invoice nor its movements, and the transaction goes on. What a set refuses is what `WriteAsync` refuses it for: [Record sets](Record-Sets#what-a-write-does).
- **The document is written first.** Its statement checks the version and holds the row to the end of the transaction, and its refusal leaves the registers as they were. A posting of a document another session changed is refused as an update is, and its movements stay: [what the statement itself checks](#what-the-statement-itself-checks).
- **A register of the kind which the posting gives no set loses the movements the document had.** Every register which declares the kind and gets no set is written an empty set of the document: its records go, and the totals of a register that keeps them are corrected. A posting with no set at all takes the movements of the document from every register which declares its kind, and posts it with none. A register which declares no kind keeps everything, as it keeps what `WriteAsync` wrote.
- **A marked document is not posted**: "The document '…' of the document kind 'document_sale_invoices' is marked for deletion and cannot be posted: clear the mark first." The refusal comes before the database is touched.
- A posting never writes a register which declares no kind, and it never writes a set of a kind the document does not belong to: one posting, one document of one kind.

### Posting again

Posting the document again replaces its earlier movements, as [writing the set of a recorder again](Record-Sets#replacing-the-records-of-a-recorder) does: every register which declares the kind is written the set the posting gives it, or emptied when the posting gives none. The document is written again as an update writes it, by its version, so the object is one that was read.

```csharp
// The invoice posted above is written again with one movement of the stock alone:
// the movements it had in document_sales and document_reserves go, and the totals follow the difference.
var stored = await session.GetAsync<SaleInvoice>(invoice.Id);
await session.PostAsync(new Posting(stored)
{
    new RegisterSet<DocumentStockMovement>
    {
        Records = { new DocumentStockMovement { Movement = MovementType.Income, Warehouse = warehouse, Nomenclature = lens, Quantity = 6m } },
    },
});
```

The totals of a register that keeps them follow the posting as they follow a write: the balance of every combination is current right after the posting, also one dated in the past: [Totals](Totals).

## Unposting

`UnpostAsync<T>(id, version = 0)` takes the movements of the document from every register which declares its document kind, with the totals of a register that keeps them corrected, and clears `Posted`. The document itself stays, with its number, its date and its requisites. A version other than zero makes the unposting refuse the document when the stored one is of another version, as an update does. An unposting of a document which is not posted loses nothing, and its flag is cleared again. A marked document is unposted, as an update writes it.

```csharp
await session.UnpostAsync<Receipt>(receipt.Id, receipt.Version);
var unposted = await session.GetAsync<Receipt>(receipt.Id);
// unposted.Posted is false, and no record of the receipt is in the registers any more.
```

The statement clears the flag first, and takes the movements after: a refusal of the first leaves the registers as they were.

```sql
UPDATE "doc"."document_receipts" SET "posted" = @p0
WHERE "id" = @p1 AND ("xmin"::text)::bigint = @p2
```

## The deletion mark and deleting

`SetDeletionMarkAsync<T>(id, mark = true, version = 0)` sets or clears the mark of a document. **Setting the mark takes the movements of the document from every register which declares its kind and clears `Posted`.** So a marked document never holds a balance, and `Posted` never promises movements which are not there. This is the standard way of 1C:Enterprise: [`SetDeletionMark()` and its interactive command](https://its.1c.ru/db/content/metod8dev/src/developers/platform/metod/applied/i8102711.htm) unpost a posted document, and a marked document is not posted. What the library has no way for is the other way of 1C:Enterprise, a mark written into the `DeletionMark` property alone, which keeps the movements: [what is not here](#what-is-not-here).

```csharp
await session.SetDeletionMarkAsync<Receipt>(receipt.Id);
var marked = await session.GetAsync<Receipt>(receipt.Id);
// marked.DeletionMark is true, marked.Posted is false, and no record of the receipt is left.

// Clearing the mark brings nothing back: the document is posted again to write its movements.
await session.SetDeletionMarkAsync<Receipt>(receipt.Id, mark: false);

await session.PostAsync(new Posting(await session.GetAsync<Receipt>(receipt.Id)) { /* the sets */ });
```

- Clearing the mark writes the row alone: the movements come back by a posting, never by the mark.
- A marked document is read like any other, and `UpdateAsync` and `UnpostAsync` are allowed on it: a requisite can be corrected on a marked document, and an unposting of one changes nothing it still has. What a marked document cannot be is posted.
- The statement sets the mark, clears the flag beside it and answers no row when the document is not stored or is of another version:

```sql
UPDATE "doc"."document_receipts" SET "deletion_mark" = @p0, "posted" = false
WHERE "id" = @p1 AND ("xmin"::text)::bigint = @p2
```

- A mark changes the version of the document: an object read before the mark is refused by an update and by a posting, as for an element. Read it again.
- `DeleteAsync<T>(id, version = 0)` deletes the document first, then takes its movements from every register which declares its kind: the document and its movements go in one transaction, as in 1C:Enterprise a delete takes the movements of a document with it. The totals of a register that keeps them are corrected. A version other than zero makes the delete refuse the document when the stored one is of another version.
- What refers to the document elsewhere is not looked at: a reference to it stays, and the records of a register which declares no kind stay under an id whose document is gone. `UsedByAsync` answers what refers to it: [references](#references-to-a-document).

## Reading

The readers of a catalog read the documents of a document kind the same way, over the table of its schema. Nothing is left out by default: a marked document and an unposted one are answered like any other, and a condition says what is left out.

| Reader | What it answers |
|---|---|
| `GetAsync(id)` | The document with the id, or null |
| `FindByNumberAsync(number, date)` | The first document with the number, in the order of the kind, or null: [the search by number](#the-search-by-number) |
| `SelectAsync(condition, offset, limit)` | Every document that matches a condition, as [Conditions](Conditions) translates one; a [page](Catalogs#pages) of them when an offset or a limit is given |
| `Query<T>()` | A [query](Queries) over the documents of the kind: conditions, an order and a page, composed call by call |
| `UsedByAsync(id)` | What refers to the document: every field which is a reference to its kind and holds its id, and the records of every register which declares the kind, by their recorder: [references](#references-to-a-document) |

```csharp
// The receipt of the numbering above, read as an element is read.
var posted = await session.FindByNumberAsync<Receipt>(receipt.Number, day);
var ofTheDay = await session.SelectAsync<Receipt>(x => x.Date >= day && x.Posted);
var latest = await session.Query<Receipt>().OrderByDescending(x => x.Date).Page(limit: 20).ToListAsync();
var movements = await session.UsedByAsync<Receipt>(receipt.Id);
```

- Every reader answers the version with the document.
- **The order of a document kind is the date, then the id.** A query without a key, and every reader, answer the documents by their date, a tie ended by the id: documents stand on the axis of time. An index on `(date, id)` carries that whole order.
- A condition and a key go over the standard attributes the kind stores and the requisites: `Id`, `Number` where the kind has numbers, `Date`, `Posted`, `DeletionMark`, and the requisites. `NumberPrefix` is refused as a property which is not stored: "'NumberPrefix' is not a stored field of the document kind 'document_receipts' and cannot be used in its condition." `Version` is not a field either: it is no column of the table.
- A class that is neither a catalog nor a document kind of the store is refused by every reader: "'…' is not a catalog of this store, nor a document kind. Add it with Catalog<T>() or Document<T>()."

### The search by number

`FindByNumberAsync<T>(number, date)` finds the first document with the number. Where the numbers of the kind are unique within a period, the date is required, and any date of the period does: the numbers are unique there, so the answer is the document. Where they are unique across the whole kind, the date is not looked at.

```csharp
// Any moment of the year of the receipt finds it.
var found = await session.FindByNumberAsync<Receipt>(receipt.Number, day);
var byAnyDate = await session.FindByNumberAsync<Receipt>(receipt.Number, day.AddMonths(7));

// A payment is found by its number alone: its numbers are unique across the whole kind.
var payment = await session.FindByNumberAsync<Payment>(payment.Number);
```

- A document kind without numbers has no search by number: "The document kind 'document_adjustments' has no numbers: give it NumberLength to find its documents by number."
- A periodic kind without a date: "The numbers of the document kind 'document_receipts' are unique within the year of the date of the document: give the date of the document to find."

The search cuts the period of the date given, as a write cuts the period of the date of the document, and reads the first row of the period:

```sql
SELECT "id", "number", "number_period", "date", "posted", "deletion_mark", "store", ("xmin"::text)::bigint AS "version"
FROM "doc"."document_receipts"
WHERE "number" = @p0
    AND "number_period" = date_trunc('year', @p1 AT TIME ZONE @p2) AT TIME ZONE @p2
ORDER BY "date", "id"
LIMIT 1
```

## References to a document

A requisite of a document can be a reference, `Ref<TElement>`, to an element of a catalog or to a document of a document kind, as a dimension of a register and a requisite of an element can: [references](Catalogs#references). The reference names the document kind or the catalog by its class, and the column is a `uuid`, the id of the document or of the element.

```csharp
// The requisites of the adjustment above are references: Corrects to a receipt, Invoice to an
// invoice of the document kind document_sale_invoices.
[Document("document_adjustments")]
public sealed class Adjustment : Document
{
    [Requisite] public Ref<Receipt>? Corrects { get; set; }
    [Requisite] public Ref<SaleInvoice>? Invoice { get; set; }
}
```

- A reference comes from a `Guid` and from an object: `Corrects = receipt` holds the id of the receipt. `Ref<Receipt>.Empty` is the empty reference, and a NULL names nothing: both pass the check.
- The check on a write is the setting of the store, `WithReferenceChecks()`, and it covers a document as it covers an element and a record set: an insert and an update of a document carry the check of every requisite which is a reference in their statement, and a posting reads the references of every set before it writes. A reference which names nothing stored refuses the write: "The requisite 'Corrects' of the document '…' names the document '…' of the document kind 'document_receipts', which is not stored." For a requisite which names an element, the sentence says "the element '…' of the catalog '…'".
- The catalog or the document kind a reference names has to be in the store, by `Catalog<T>()`, `Document<T>()` or a `From`: one that is not is refused when the store is built.
- The movements of a document are not a reference: the recorder is a `Guid`, and the kind behind it is not stored.
- **`UsedByAsync<T>(id)`** answers what refers to a document: one `ElementUse` for every field of a register, of a catalog and of a document kind which is a reference to its class and holds the id, and one for the records of every register which declares its kind, with `IsRegister` true and `Field` the name `Recorder`. It answers with the check on or off, and after a delete too: the references to a deleted document stay.

```csharp
var uses = await session.UsedByAsync<Receipt>(receipt.Id);
// With one adjustment which corrects the receipt and one posting which put two movements in stock:
// { IsRegister = false, Name = "document_adjustments", Field = "Corrects", Count = 1 },
// { IsRegister = true,  Name = "document_stock",      Field = "Recorder", Count = 2 }
```

```sql
SELECT "use"."is_register", "use"."name", "use"."field", "use"."count"
FROM (
    SELECT false AS "is_register", 'document_adjustments' AS "name", 'Corrects' AS "field", count(*) AS "count"
    FROM "doc"."document_adjustments" "stored" WHERE "stored"."corrects" = @p0
    UNION ALL
    SELECT true AS "is_register", 'document_stock' AS "name", 'Recorder' AS "field", count(*) AS "count"
    FROM "reg"."document_stock" "stored" WHERE "stored"."recorder" = @p0
) AS "use"
WHERE @p0 <> '00000000-0000-0000-0000-000000000000'::uuid AND "use"."count" > 0
ORDER BY "use"."name", "use"."is_register", "use"."field"
```

- A document kind which nothing refers to answers an empty list. A delete does not look at what refers to the document: where the application wants a delete to be refused, it asks `UsedByAsync` first.

## Storage

The schema `doc`, one table per document kind: [Storage](Storage). The part of the documents of `store.Sql.CreateScript()` comes when the model has a document kind, after the parts of the registers and of the catalogs: `CREATE SCHEMA IF NOT EXISTS "doc";`, then the table, the index of the numbers and the index of the date of every kind. For `document_receipts`, `document_payments` and `document_adjustments` of this page:

```sql
CREATE SCHEMA IF NOT EXISTS "doc";
CREATE TABLE IF NOT EXISTS "doc"."document_receipts" (
    "id" uuid NOT NULL,
    "number" varchar(11) NOT NULL,
    "number_period" timestamptz NOT NULL,
    "date" timestamptz NOT NULL,
    "posted" boolean NOT NULL,
    "deletion_mark" boolean NOT NULL,
    "store" uuid,
    CONSTRAINT "pk_document_receipts" PRIMARY KEY ("id")
);
CREATE UNIQUE INDEX IF NOT EXISTS "ux_document_receipts_number" ON "doc"."document_receipts" ("number_period", "number");
CREATE INDEX IF NOT EXISTS "ix_document_receipts_date" ON "doc"."document_receipts" ("date", "id");
CREATE TABLE IF NOT EXISTS "doc"."document_payments" (
    "id" uuid NOT NULL,
    "number" varchar(11) NOT NULL,
    "date" timestamptz NOT NULL,
    "posted" boolean NOT NULL,
    "deletion_mark" boolean NOT NULL,
    CONSTRAINT "pk_document_payments" PRIMARY KEY ("id")
);
CREATE UNIQUE INDEX IF NOT EXISTS "ux_document_payments_number" ON "doc"."document_payments" ("number");
CREATE INDEX IF NOT EXISTS "ix_document_payments_date" ON "doc"."document_payments" ("date", "id");
CREATE TABLE IF NOT EXISTS "doc"."document_adjustments" (
    "id" uuid NOT NULL,
    "date" timestamptz NOT NULL,
    "posted" boolean NOT NULL,
    "deletion_mark" boolean NOT NULL,
    "corrects" uuid,
    "invoice" uuid,
    CONSTRAINT "pk_document_adjustments" PRIMARY KEY ("id")
);
CREATE INDEX IF NOT EXISTS "ix_document_adjustments_date" ON "doc"."document_adjustments" ("date", "id");
```

- `number` is a `varchar` of the length the kind names in `NumberLength`, `NOT NULL`; the column is absent when the length is zero, and so is the index `ux_<name>_number`.
- `number_period` stands on the table of a kind whose numbers are unique within a period alone: the start of the period of the number of a document as an instant, cut by PostgreSQL in the zone of the store. As a plain date it would be read through the time zone of the session.
- `date` and `number_period` are `timestamptz`, `NOT NULL`; so are `posted` and `deletion_mark`, which an insert of the library always fills. A requisite is nullable, whatever its property is: [Storage](Storage#null).
- The index `ux_<name>_number` is unique on `(number_period, number)` where the numbers are unique within a period, and on `(number)` where they are unique across the whole kind. The index `ix_<name>_date` stands on `(date, id)`, the order of the kind: [reading](#reading).
- No column stores the version of a document: every reader answers the system column `xmin` of the row, as for an element. Nor stands anything for the numbering: the next number is read from the numbers stored. In a store that keeps tenants the tenant comes in front of the table, the key and both indexes: [Tenants](Tenants).
- There are no foreign keys. The references a store checks are checked by the library inside its own statements, and nothing checks the recorder of a register beyond what the store checks references for.

## Tenants

A document belongs to the tenant of its transaction, as an element and a record do: the column `tenant_id` stands first on its table, and the policy of the table shows a tenant its documents alone.

- The primary key is `(tenant_id, id)`, the index of the numbers is unique on `(tenant_id, number_period, number)` or `(tenant_id, number)`, and the index of the date stands on `(tenant_id, date, id)`: an id, a number and a date are unique within a tenant, and two tenants can hold one number.
- **Every tenant numbers its documents apart.** The greatest number is read among the documents of the tenant alone, which the policy leaves to the session, so two tenants give one and the same number: `AB000000001` in each. The lock of the series is that of the tenant: the tenant of the transaction is a part of its key, and a tenant does not wait for the numbering of another. A number another tenant stored is free here.
- **A posting runs in the transaction of the tenant**, as every read and write of a store that keeps tenants does: the session refuses to read and to write without one, the posting included. The document and its movements are written in the tenant of the setting, and the movements it loses go from the rows of that tenant alone.
- `UsedByAsync` answers what refers to the document in the rows of the tenant alone, its recorder records among them.
- A requisite which maps to the column of the tenant is refused when the store is built: "which is the tenant of the store", as for a register and a catalog: [Tenants](Tenants).

## What is refused

`InvalidOperationException` unless said otherwise, and nothing is written where it says so:

| The operation | The message says |
|---|---|
| A reader, a query or a write of one row of a class which is neither a catalog nor a document kind of the store. | "is not a catalog of this store, nor a document kind. Add it with Catalog<T>() or Document<T>()." |
| `InsertAsync` or `UpdateAsync` of a document without a date. Nothing reaches the database. | "has no date: every document has one." |
| An insert with a number longer than `NumberLength`, or with a prefix that leaves no digit. Nothing reaches the database. | "has 12 characters; the number of the document kind 'document_payments' has at most 11." and "leaves no digit in the number" |
| An update of a document without an id, without a version, or without a number in a kind with numbers. Nothing reaches the database. | "has no id: an update writes a stored document", "has no version: an update writes a document as it was read", "is empty: every document of a document kind with numbers has one" |
| A numbered write in a transaction of another isolation level than `ReadCommitted`. Nothing reaches the database. | "number its documents in a transaction of the isolation level ReadCommitted" |
| A document whose number does not fit the digits left under its prefix. | "cannot be numbered in the period of its date" |
| An insert or an update whose id is stored already, or whose number is not unique in its period or kind. Nothing is written; inside a transaction it is aborted. | "is already stored in the document kind" and "is not unique among the documents of the year" |
| A posting of a marked document. Nothing reaches the database. | "is marked for deletion and cannot be posted: clear the mark first." |
| A posting with a set of a class which is not a register of the store, of a register the kind does not write, or a second set of one register. Nothing is written. | "is not a register of this store", "does not write the register", "has more than one set of the register" |
| A posting, an update or an unposting of a document another session changed since it was read. | "was changed by another session since it was read" |
| A delete, a mark or an unposting of a document that is not stored, or of another version than the one given. | "is not stored in the document kind" and "was changed by another session since it was read" |
| A write of a set whose recorder names no stored document of the kinds its register declares, in a store that checks references. Nothing is written, in the transaction of the caller too. | "the recorder '…' of its set names no stored document of the document kinds" |
| A reference of a document which names nothing stored, in a store that checks references. Nothing is written. | "names the document '…' of the document kind 'document_receipts', which is not stored." |
| `FindByNumberAsync` on a kind without numbers, or on a periodic kind without a date. | "has no numbers: give it NumberLength" and "are unique within the year of the date of the document: give the date of the document to find" |
| A condition or a key over `NumberPrefix` or `Version`, which are no stored fields. | "is not a stored field of the document kind 'document_receipts' and cannot be used in its" |

## What is not here

The documents stop at their core: no tabular sections, no journal of documents, no sequences and no numerators, and no set of documents written in one statement: `InsertManyAsync`, `UpdateManyAsync` and `DeleteManyAsync` are the methods of a set of elements, and there is no move of a document. There is no operational posting: the date is written as it is given, with no shift to the moment of posting, no point of actual relevance and no refusal of a future date. `Posted` cannot be set by hand: a posting alone sets it. A document is marked in one way, which always takes its movements: there is no mark which keeps them, as 1C:Enterprise has for documents whose register records are edited by hand. The number is a string, and there is no numeric number: a document numbered writes digits in all the room its prefix leaves. A register declares the document kinds which write it, and the kind behind a recorder is not stored: the recorder stays one id, and there is no composite type which names one of several, as there is none for a requisite ([#11](https://github.com/GonzoSpire/infobase/issues/11)). A document kind has no hierarchy and no owner, and no predefined documents. The rest is in [Differences from 1C](https://github.com/GonzoSpire/infobase#differences-from-1c) in the README.
