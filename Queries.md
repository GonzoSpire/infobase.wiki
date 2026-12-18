# Queries

A query composes the parts a reader takes, call by call: conditions, an order and a page. `session.Query<T>()` answers a query over the elements of a catalog or over the documents of a document kind, every call adds a part, and the last call builds the statement and answers the rows. A query stands beside the readers: the readers of a fixed shape, a hierarchy, an owner or a search by code or by number, are not replaced by it. What a document kind stores and answers is on [Documents](Documents#reading); this page says what holds for both.

```csharp
var open = session.Query<Nomenclature>().Where(x => !x.DeletionMark);

// A page of 20 elements from the 40th, by the code, and the total the page is cut from.
var page = await open.OrderBy(x => x.Code).Page(offset: 40, limit: 20).ToListAsync();
var total = await open.CountAsync();

// The first element in the order of the query, or null when there is none.
var newest = await open.OrderByDescending(x => x.Code).FirstAsync();
```

## The calls

| Call | What it adds |
|---|---|
| `Query<T>()` | A query over every element of the catalog `T`, or over every document of the document kind `T`, with nothing asked yet |
| `Where(condition)` | A condition the rows have to match, as [Conditions](Conditions) translates one, joined by `AND` with those the query has already |
| `OrderBy(key)`, `OrderByDescending(key)` | The first key of the order, from the smallest or from the greatest |
| `ThenBy(key)`, `ThenByDescending(key)` | A key after the first: the elements that tie on the keys before are ordered by it |
| `Page(offset, limit)` | A page of the rows, by an [offset and a limit](Catalogs#pages) as a reader takes them |

| Last call | What it answers |
|---|---|
| `ToListAsync()` | An `IReadOnlyList<T>`: the elements or documents that match the conditions, in the order of the query, with the version of every row |
| `FirstAsync()` | The first row the query answers, or null when there is none: the page of the query cut to one row |
| `CountAsync()` | A `long`: how many rows the conditions match |
| `ToStatement()` | The `SqlStatement` of the query, its `Text` and its `Parameters`, to run it another way |

```csharp
// A requisite is a key as well as a standard attribute, and keys are added one after another.
var partners = await session.Query<Partner>()
    .Where(x => x.Lead == manager)
    .OrderByDescending(x => x.Lead)
    .ThenBy(x => x.Description)
    .ToListAsync();

// The children of a parent are a condition of a query: a tree is read by SelectInHierarchyAsync.
var children = await session.Query<Nomenclature>().Where(x => x.Parent == lenses.Id).OrderBy(x => x.Code).ToListAsync();

// Only the SQL is needed: the statement is public.
SqlStatement statement = session.Query<Nomenclature>().Where(x => x.Service).OrderBy(x => x.Code).Page(limit: 20).ToStatement();

// The documents of a document kind are asked the same way: the latest receipts, twenty of them.
var latest = await session.Query<Receipt>().OrderByDescending(x => x.Date).Page(limit: 20).ToListAsync();
```

## The SQL it becomes

A page of the elements which are not marked for deletion, by the code, 20 from the 40th:

```sql
SELECT "id", "code", "description", "parent", "is_group", "deletion_mark", "article", "default_unit", "service", ("xmin"::text)::bigint AS "version"
FROM "cat"."nomenclature"
WHERE NOT ("deletion_mark")
ORDER BY "code", "id"
LIMIT @p0
OFFSET @p1
```

The count of the same query:

```sql
SELECT count(*)
FROM "cat"."nomenclature"
WHERE NOT ("deletion_mark")
```

- The conditions stand after `WHERE`, joined by `AND`. A simple comparison is parenthesized by itself, a `Boolean` property alone stands bare, and a compound condition is parenthesized as a whole, so that an `OR` inside it does not reach past the `AND`: `WHERE "deletion_mark" AND ("manager_id" = @p0) AND (("code" = @p1) OR ("code" = @p2))`.
- The parameters of the conditions come first, in the order of the `Where` calls, then those of the page: the limit before the offset. A first page carries no `OFFSET`.
- The count has no order and no page: one parameter per condition and nothing more.

## Rules

- **Every call answers a query of its own.** `Where`, `OrderBy`, `ThenBy` and `Page` change nothing of the query they are called on: a page and its total are asked of one query, and two pages of two queries built from it.
- **Nothing is filtered by default.** A marked element or document is answered like any other, and a condition says what is left out: `Where(x => !x.DeletionMark)` where the marked rows are not wanted.
- **Without a key the order is that of the catalog or of the document kind:** by code, else by description, else by id; by date, then by id, for a document kind. A query without a key and with one condition is the statement of `SelectAsync`, to the letter.
- **The id ends every order.** The keys are written in the order given, then the id, from the smallest: `ORDER BY "manager_id" DESC, "description", "id"`. The order is total, so no tie repeats or loses a row between two pages. A key which is the id ends the order by itself.
- **A key orders by its column as it is.** PostgreSQL puts a NULL last from the smallest and first from the greatest: an element without a value of the key comes last by `OrderBy` and first by `OrderByDescending`, where the order of the catalog puts a group without a code first among its siblings.
- **A key is a stored field of the element or of the document alone**, `x => x.Code`: a standard attribute the catalog or the document kind stores or a requisite, of any type, an enumeration included. `Version`, `CodePrefix`, `NumberPrefix` and a standard attribute the catalog or the document kind does not store are not fields, and neither is anything but a field: a member of a field, a comparison or an object of keys. The keys after the first go by `ThenBy`.
- **A query is ordered once and paged once.** A second `OrderBy`, a second `Page` and a `ThenBy` without a first key are refused by the call.
- **A null condition adds none**, as in a reader: `Where(condition)` where `condition` is null leaves the query as it is.
- **The count is by the conditions alone.** The keys and the page do not reach `CountAsync`.
- **The first element is the first row the query answers.** `FirstAsync` cuts the page of the query to one row and keeps its offset: with `Page(offset: 2)` it answers the third element of the order.
- **Every element answered carries the version of its row**, as from a reader.
- **A page is a place in the order**, not a set of rows: a row written before that place makes a row repeat on the page read next. The pages read in one transaction of the `RepeatableRead` isolation level see one snapshot: [pages](Catalogs#pages).
- **A query reads in a transaction alone in a store that keeps tenants**, as a reader does. The policy of the column leaves the rows of other tenants out of its rows and out of its count.
- **The statement is built by the last call.** A condition or a key which cannot be translated is refused there, before the database is touched, with the sentence a reader refuses a condition by.

## What is refused

The sentences of this list name the catalog; a query over the documents of a document kind is refused by the same sentences with the document kind named: "The query over the document kind 'document_receipts' is ordered already…", "'NumberPrefix' is not a stored field of the document kind 'document_receipts' and cannot be used in its order."

- A negative offset or limit, by the call of `Page`: `ArgumentOutOfRangeException`, "The offset of a page cannot be negative." or "The limit of a page cannot be negative."
- A second `OrderBy` or `OrderByDescending`: `InvalidOperationException`, "The query over the catalog 'partners' is ordered already: a key after the first goes by ThenBy or ThenByDescending."
- A `ThenBy` or `ThenByDescending` without a first key: "The query over the catalog 'partners' has no first key: ThenBy and ThenByDescending come after OrderBy or OrderByDescending."
- A second `Page`: "The query over the catalog 'partners' has a page already: every call answers a query of its own, so Page is asked of the query this one was built from."
- A key over a property the catalog or the document kind does not store: `NotSupportedException`, "'Version' is not a stored field of the catalog 'partners' and cannot be used in its order.", "'NumberPrefix' is not a stored field of the document kind 'document_receipts' and cannot be used in its order."
- A key which is not a field of the element or of the document: "Only a stored field of the element itself can order the elements of a catalog, like x => x.Code: x.Code.Length."
- A condition is refused as a reader refuses it: [Conditions](Conditions#what-is-rejected), and the message speaks of the condition, never of the order.
- A class which is neither a catalog nor a document kind of the store, by `Query<T>()`: "is not a catalog of this store, nor a document kind".

## What is not here

A query reads one catalog or one document kind alone. It does not walk a hierarchy: the children of a parent are a condition of it, and a tree is read by `SelectInHierarchyAsync`. There are no joins, no grouping and no query over the virtual tables, no conditions composed of pieces as values, no `IQueryable` and no streaming of the rows, and a page is asked by an offset and never from the last row read. The rest is in [Differences from 1C](https://github.com/GonzoSpire/infobase#differences-from-1c) in the README.
