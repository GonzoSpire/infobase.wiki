# Infobase

Infobase is the kernel of a business application on .NET and PostgreSQL, with the semantics of 1C:Enterprise. In 1C:Enterprise an infobase is the data of an application together with the description of its objects; the library is what holds both for a .NET application.

This wiki is the reference: what every object is, what every method answers and which rules it follows. The [README](https://github.com/GonzoSpire/infobase) is the overview, with the installation and the quick start.

Today the library holds the registers, the catalogs and the documents, the references to their elements and documents, queries over the elements of a catalog or over the documents of a document kind, and a store can keep tenants. What the documents are still short of is listed in [Differences from 1C](https://github.com/GonzoSpire/infobase#differences-from-1c) in the README.

## The pages

| Page | What it explains |
|---|---|
| [Registers](Registers) | The kinds of a register, how a record class is declared, checked and registered |
| [Record sets](Record-Sets) | How records are written: replacing by key, replacing the records of a recorder, filters, transactions |
| [Virtual tables](Virtual-Tables) | How records are read: the records, the slices, the balances, the turnovers, and the rows they answer |
| [Time and periodicity](Time-and-Periodicity) | Periods and their rounding, moments and boundaries, the time zone of the store |
| [Conditions](Conditions) | The typed lambdas of a virtual table: the condition, the having and the grouping, and the SQL they become |
| [Totals](Totals) | How a balance register keeps the balance of every interval: the table, the writes that correct it, the recalculation |
| [Catalogs](Catalogs) | How an element class is declared, the hierarchies and the owners, codes, their series and the autonumbering, the version of an element, the predefined elements, how elements are written, marked, deleted, read and paged, and the references to an element or a document: the check on a write and what refers to it |
| [Queries](Queries) | How a query composes conditions, an order and a page over the elements of a catalog or over the documents of a document kind, call by call, and answers its rows, its first row or its count |
| [Documents](Documents) | How a document kind is declared, the numbers and their periods, the recorders a register declares, how a document is written, posted, unposted, marked and deleted, how it is read, and the references to a document |
| [Storage](Storage) | The schemas, the tables, the columns and the creation script |
| [Tenants](Tenants) | How a store keeps tenants: the column of the tenant, the setting of the transaction, a session over the connection of the application, the row-level security |

What the library does not have relative to the 1C:Enterprise platform is listed in [Differences from 1C](https://github.com/GonzoSpire/infobase#differences-from-1c) in the README.

## Namespaces

The store, the session, the SQL statement and `InfobaseTenancy` are in `Infobase`, and so is `[Requisite]`, which a record, an element and a document share. `Ref<TElement>`, the type of a reference, is in `Infobase` too: its type argument is the element class of a catalog or the document class of a document kind, as `InfobaseQuery<T>`, the query over the elements of a catalog or over the documents of a document kind, is. Everything that belongs to the registers is in `Infobase.Registers`: the attributes, the base classes of a record, the record set, the moment, the periodicities and the description of a register. Everything that belongs to the catalogs is in `Infobase.Catalogs`: the attributes, the base class of an element, the hierarchies, the code series and the description of a catalog. Everything that belongs to the documents is in `Infobase.Documents`: the attribute, the base class of a document, `Posting`, the periodicities of the number and the description of a document kind. The model of the store is in `Infobase.Metadata`.

```csharp
using Infobase;
using Infobase.Catalogs;
using Infobase.Documents;
using Infobase.Registers;
```

## The words

The README, this wiki and the code use one vocabulary.

| Word | Meaning |
|---|---|
| register | One table in the schema `reg` that stores the records of one record class. An information register, or an accumulation register: a balance register or a turnover register. |
| record | An object of the record class: a class marked with `[InformationRegister]` or `[AccumulationRegister]`. |
| catalog | One table in the schema `cat` that stores the elements of one element class: a class marked with `[Catalog]`. |
| element | An object of the element class, with its standard attributes and its requisites. A group is an element with `IsGroup` = true. |
| group | An element that other elements and groups can stand under. Only a catalog with the hierarchy `GroupsAndElements` has them, and there only a group can be a parent. |
| parent | The `Parent` of an element: a group in a hierarchy of groups and elements, an element in a hierarchy of elements. Null at the root. In an owned catalog a parent has the owner of the element under it. |
| owner | The catalog whose elements own the elements of another catalog: the `Owner` of its attribute. Every element and group of an owned catalog has an owner. |
| owned catalog | A catalog with an owner. It has one. |
| code, description | `Code` and `Description` of an element: a string of at most `CodeLength` and `DescriptionLength` characters. A catalog has no code when the length is zero, and no description likewise. In a catalog with a code every element has one, given by the application or by the autonumbering; a group may have none where there is no autonumbering. |
| code series | The scope in which the codes of a catalog are unique: the whole catalog, the owner or the parent. `None`: they are not checked. |
| autonumbering | The giving of a code by the library to an element of a catalog with `Autonumbering` written without one: the prefix of the element and the next number of its code series. The next number is one more than the greatest code stored, as in 1C:Enterprise: a code given by hand moves the numbering past it, and a transaction that is rolled back gives its number back. |
| number | The digits of a code given by the autonumbering, after the prefix: one more than the greatest number stored under the prefix in the code series, or given in the same write, in all the digits the code has left. |
| prefix | `CodePrefix` of an element: what stands before the number of the code given to it by the autonumbering. Null by default, and then the number fills the code. |
| deletion mark | `DeletionMark` of an element, set and cleared by `SetDeletionMarkAsync`, which reaches everything under an element and the elements of the catalogs owned by it and by everything under it. A marked element is read like any other. A predefined element is never marked, and neither is an element whose mark would reach one. |
| predefined element | An element declared in the element class, by a static property marked `[Predefined]` whose name it is known by. `EnsureCreatedAsync` and `WritePredefinedAsync` write the ones that are absent, and `GetPredefinedAsync` reads one by its name. It is written, updated and read like any other element. A declaration changes nothing of one that is stored, and the library neither deletes one nor marks it for deletion. |
| declaration | The static property of an element class marked `[Predefined]`: the predefined element as an insert takes it, and the names of its parent and of its owner among the predefined elements. It is read once, when the store is built, and it is checked there as an insert checks an element. |
| version | `Version` of an element: what tells the element as it was read from the same element changed since. It is read with the element, set by an insert and an update, and required by an update: a write refuses an element whose stored row is of another version, as the optimistic lock of 1C:Enterprise does. |
| move | `MoveAsync`: the giving of another parent to an element of a hierarchical catalog, or of the root. The element alone is written, by its id, and everything under it goes with it without a write of its own, as in 1C:Enterprise: what is under it keeps its parent and the version of its row. |
| set of elements | The elements of one catalog written, updated or deleted in one call, `InsertManyAsync`, `UpdateManyAsync` or `DeleteManyAsync`: one statement, and written as a whole. One element refused refuses the set, and nothing is written. The elements of a set do not refer to one another: the parent of an element of a set is stored before the set is written, and so is an element that a reference of the set names. |
| refused element | An element of a set that fails a check, with the reason: the sentence the write of that element alone would be refused with. They are the `Refused` of the `CatalogWriteException` the set throws. |
| page | The rows a reader or a query of a catalog or of a document kind answers when an offset or a limit is given: at most `limit` rows from the `offset`-th on, in the order of the reader or of the query and after the conditions. A page is a place in that order, not a set of rows: one written before the place shifts the rows of the page read next. No reader counts the rows; a query does, by `CountAsync`, whatever its order and its page. |
| offset, limit | The two numbers a page is asked by. The offset says how many rows are left out before the first one answered, zero by default; the limit says how many are answered at most, and null, the default, answers every row. |
| query | `InfobaseQuery<T>`, which `Query<T>()` of a session answers over the elements of a catalog or over the documents of a document kind: conditions, an order and a page, composed call by call, and each call answers a query of its own. A last call builds the statement and answers the rows, the first row or the count. Nothing is filtered by default: a marked element or document is answered like any other. The readers of a fixed shape, a hierarchy, an owner or a search by code or by number, stand beside it. |
| order | The keys a query sorts by, each a stored field of the element or of the document, from the smallest or from the greatest: `OrderBy` or `OrderByDescending`, then `ThenBy` or `ThenByDescending`. The `Id` ends every order, so that no tie repeats or loses a row between two pages. A query which names no key answers in the order of the catalog or of the document kind: by code, else by description, else by id; by date, then by id. |
| document | An object of the document class, with its standard attributes and its requisites: a document of 1C:Enterprise, written on its own or posted together with its movements. |
| document kind | One table in the schema `doc` that stores the documents of one document class: a class marked with `[Document]` that inherits `Document`. The registers which declare the kind in `Recorders` are written by its documents. |
| date | The `Date` of a document: a `DateTimeOffset` to a second, which a write truncates; a document is not written without one. It is written as it is given, and a record set of a posting which names no period takes it for its period. |
| document number | The `Number` of a document: a string of at most `NumberLength` characters, unique within its period, given by the application or by the numbering of its kind. A length of zero means the kind has no numbers. |
| period of a number | The span the `NumberPeriodicity` of a document kind cuts from the `Date` of a document, in the zone of the store: `NonPeriodic`, a day, a month, a quarter or a year. The numbers of a kind are unique and numbered within it. |
| posting | `PostAsync`, which writes a `Posting`: a document together with the record sets it puts in the registers, in one transaction, and sets `Posted` on it. Only a register which declares the document kind takes a set of the posting. |
| unposting | `UnpostAsync`: the movements of the document go from every register which declares its kind, and `Posted` is cleared. It posts nothing again. |
| posted | The `Posted` of a document, the library's alone: posting sets it, and unposting and a deletion mark clear it. An insert stores false whatever the object says, and an update never touches it. |
| record set | `RegisterSet<T>`: the records of one register written in one call, like a record set of 1C:Enterprise. |
| recorder | The `Guid` that owns the records of a register subordinate to it: the document that wrote them, by its id. A register declares in `Recorders` the document kinds which may write it, and one that declares none takes any id. |
| dimension | A part of the key of a record. The virtual tables group by all the dimensions, or by those of a grouping. |
| resource | The value that balances and turnovers are calculated for. |
| requisite | Data of a record, of an element or of a document that takes no part in calculations: an attribute, in the English interface of 1C. |
| period | `Period` of a record: a `DateTimeOffset`, rounded down to the periodicity of its register when the record is written. A record of a periodic register is not written without one. |
| moment, boundary | The point of time a slice or a balance is built on. `At`: the records with that period are included. `StartOf`: the records with that period are left after it. |
| movement | The income or the expense of a record of a balance register. |
| balance, turnover | The sum of the incomes minus the expenses up to a moment; the income and the expense of a period, or the plain sum for a turnover register. |
| slice | The last or the first record of a combination of dimensions. |
| virtual table | A read of the library that aggregates records: a slice, the balances, the turnovers. |
| infobase | The data of one application together with the description of its objects, as 1C:Enterprise calls it. |
| store, session, model | `InfobaseStore`, one for the application; `InfobaseSession`, one connection; `InfobaseModel`, the registers, the catalogs and the document kinds of the store. |
| condition | The typed lambda of a virtual table, of a reader of a catalog or of a document kind or of a query, `Expression<Func<T, bool>>`. In a virtual table it selects the records before they are summed; in a catalog or a document kind it selects the rows that are answered. A query takes one condition per `Where`, and joins them by `AND`. |
| grouping | The lambda that names the dimensions a virtual table groups by, `Expression<Func<T, object?>>`: a dimension, or an object of dimensions. Without one, all the dimensions. |
| having | The typed lambda over the columns a virtual table answers. It selects the rows after they are summed. A having is not a condition. |
| filter | The lambda of a record set, `RegisterSet<T>.Filter`. It deletes before the write. A filter is not a condition. |
| totals | The balance of a balance register at the start of an interval, per combination of dimensions, in the table `<name>_totals`. A write corrects them by its difference. |
| horizon | The latest start of an interval the totals of a register cover: the start of the interval after the current one. |
| recalculation | `RecalculateTotalsAsync`: the totals of a register are built again from its movements. |
| tenant | A part of a store that holds the rows of one customer of the application. On behalf of one tenant the rows of another are neither seen nor changed. |
| reference | A field of a record class, of an element class or of a document class whose type is `Ref<TElement>`, with the element class of a catalog of the store or the document class of a document kind of it: it names an element of that catalog or a document of that kind, by its id. A dimension and a requisite can be a reference, and a resource cannot. The parent and the owner of an element are not references: the library always checks them. |
| empty reference | A reference that names no element and no document: `Ref<TElement>.Empty`, which a `Guid.Empty` gives, and a NULL. It passes the check of references, and nothing is referred to through it. |
| check of references | The setting of the store, `WithReferenceChecks`: a write is refused when a reference names an element or a document that is not stored, and when the recorder of a set of a register which declares its recorders is no stored document of a declared kind. It is off by default. A delete of an element never looks at what refers to it; a delete of a document takes its movements along. |
| use | A field of a register, of a catalog or of a document kind that holds the id of an element or of a document, and the recorder of a register which declares the document kind: the element or the document is used through it. `UsedByAsync` answers one use per field that holds the id, with how many records, elements or documents, as `FindByRef` does in 1C:Enterprise. |
