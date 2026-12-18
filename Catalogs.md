# Catalogs

A catalog is one table in the schema `cat` that stores the elements of one element class. The class is declared with attributes, as a record class is, and they say how the catalog is built: whether it is hierarchical, who owns it, and what its code and description are.

An element class is marked with `[Catalog]` and inherits `CatalogElement`. Its requisites are marked with `[Requisite]`, the attribute a record and an element share. The attributes, the base class and the enumeration live in the namespace `Infobase.Catalogs`; `[Requisite]` lives in `Infobase`.

```csharp
using Infobase;
using Infobase.Catalogs;

// Goods in groups and elements, with a code of 11 characters.
[Catalog("nomenclature", Hierarchy = CatalogHierarchy.GroupsAndElements, CodeLength = 11)]
public sealed class Nomenclature : CatalogElement
{
    [Requisite] public string? Article { get; set; }
    [Requisite] public Guid DefaultUnit { get; set; }
    [Requisite] public bool Service { get; set; }
}

// Units of goods: owned by the nomenclature, with a code of 5 characters unique within the owner,
// and numbered by the library: a unit written without a code gets the next one of its owner.
[Catalog("units", Owner = typeof(Nomenclature), CodeLength = 5, CodeSeries = CodeSeries.WithinOwner, Autonumbering = true)]
public sealed class Unit : CatalogElement
{
    [Requisite] public decimal Factor { get; set; }
}

// Warehouses: a flat catalog whose codes the library gives across the whole catalog.
[Catalog("warehouses", CodeLength = 6, Autonumbering = true)]
public sealed class Warehouse : CatalogElement
{
}

// Projects in a hierarchy of elements, numbered by the library within the parent, where the root is one series.
[Catalog("projects", Hierarchy = CatalogHierarchy.Elements, CodeLength = 6, CodeSeries = CodeSeries.WithinParent, Autonumbering = true)]
public sealed class Project : CatalogElement
{
}

// Jobs in a hierarchy of elements: an element can be the parent of another, and a code is unique within the parent.
[Catalog("jobs", Hierarchy = CatalogHierarchy.Elements, CodeLength = 8, CodeSeries = CodeSeries.WithinParent)]
public sealed class Job : CatalogElement
{
    [Requisite] public DateOnly? Due { get; set; }
}

// Countries: a flat catalog with a description alone.
[Catalog("countries")]
public sealed class Country : CatalogElement
{
}

// Partners: a flat catalog with a code and a requisite stored under a name of its own.
[Catalog("partners", CodeLength = 9)]
public sealed class Partner : CatalogElement
{
    [Requisite(ColumnName = "manager_id")] public Guid Lead { get; set; }
}

// Currencies: a flat catalog with predefined elements, declared in the class by a static property marked [Predefined].
[Catalog("currencies", CodeLength = 3)]
public sealed class Currency : CatalogElement
{
    [Predefined] public static Currency Usd => new() { Code = "USD", Description = "US dollar" };
    [Predefined] public static Currency Eur => new() { Code = "EUR", Description = "Euro" };
}
```

The store is built with `Catalog<T>()`, `Catalog(Type)` or `CatalogFrom(Assembly)`, next to `Register<T>()`:

```csharp
await using var store = new InfobaseStore(options => options
    .WithConnectionString(connectionString)
    .Register<Price>()
    .Catalog<Nomenclature>()
    .Catalog<Unit>());
```

## The settings of a catalog

| Setting | Meaning | Default |
|---|---|---|
| `Hierarchy` | `None`: every element is at the root. `GroupsAndElements`: only a group can be a parent, and `IsGroup` says which one an element is. `Elements`: an element can be the parent of another, and there are no groups. | `None` |
| `Owner` | The element class of the catalog that owns this one. Every element and group of an owned catalog has an owner, and so does its parent: an element and its parent have one owner. | none: the catalog is not owned |
| `CodeLength` | Maximum length of the code. Zero: the catalog has no code. In a catalog with a code every element has one; a group may have none. | 0 |
| `DescriptionLength` | Maximum length of the description. Zero: no description. | 150 |
| `CodeSeries` | Where codes are unique: `WholeCatalog`, `WithinOwner`, `WithinParent`, or `None` to turn the check off. | `WholeCatalog` |
| `Autonumbering` | Whether the library gives a code to an element written without one, a group too: the prefix of the element and the next number of the code series in all the remaining digits. The catalog has a code and a series other than `None`. | `false` |

A catalog without a code has the series `None`: there is nothing to be unique. [Autonumbering](#autonumbering) needs both.

## The standard attributes

Every element has them, and which a catalog stores follows from its settings. A standard attribute the catalog does not store is left out of a write, as `Period` of a record of a register without periodicity: it is reset on the object before the statement.

| Property | Column | Stored when |
|---|---|---|
| `Id` | `id` | always: the primary key |
| `Code` | `code`, `varchar(CodeLength)` | `CodeLength` is not zero. In a catalog with autonumbering an element written without one gets it from the library |
| `CodePrefix` | never | an insert into a catalog with autonumbering reads it, for an element written without a code |
| `Description` | `description`, `varchar(DescriptionLength)` | `DescriptionLength` is not zero |
| `Parent` | `parent` | the catalog is hierarchical |
| `IsGroup` | `is_group` | `Hierarchy` is `GroupsAndElements` |
| `Owner` | `owner` | the catalog has an owner |
| `DeletionMark` | `deletion_mark` | always |
| `Predefined` | `predefined`, `text` | the catalog declares predefined elements: the name of the predefined element the row is, or NULL. No write of the application gives a name: [predefined elements](#predefined-elements) |
| `Version` | `("xmin"::text)::bigint` | never: it is the system column of the row, which every reader answers |

Then come the requisites, each in the order of its declaration, as a column of the snake_case form of its property, or of `ColumnName`.

In a store that keeps tenants the table starts with the column `tenant_id`, and the primary key is `(tenant_id, id)`: [Tenants](Tenants).

## The version of an element

The version of an element is the number of the transaction that wrote its row last, which PostgreSQL keeps in the system column `xmin`. It is what tells the element as it was read from the same element changed since, as the optimistic lock of 1C:Enterprise does.

- Every reader answers the version with the element. An element that was not read has none: its `Version` is 0.
- An insert and an update set the version on the object, so that it can be written again right after it was written.
- An update writes only while the stored row is still of the version the element carries. An element without a version is refused before the database is touched; one whose row is of another version is refused by the statement: another session changed it since it was read.
- `DeleteAsync` and `SetDeletionMarkAsync` overwrite nothing, so they check the version when the application gives it, after the id, and refuse the same way.
- A mark changes the version of everything it reaches. Read an element again before you change it after a mark on what is above it.
- `Version` is no field of a condition: it is no column of the table.

## Rules of an element class

- It has `[Catalog]` and inherits `CatalogElement`. A class with `[Catalog]` and a register attribute is neither: a class is one of them.
- It is a non-abstract class with a public parameterless constructor.
- Its name matches `^[a-z][a-z0-9_]{0,52}$`: up to 53 characters. It names the table `cat.<name>`, its constraint `pk_<name>` and its indexes `ix_<name>_parent`, `ix_<name>_owner`, `ux_<name>_code` and `ux_<name>_predef`, and PostgreSQL cuts an identifier at 63 bytes.
- A requisite is a public instance property with a public getter and setter, marked `[Requisite]`. `ColumnName` replaces the snake_case form of its name; `SqlType` replaces the PostgreSQL type derived from the property. The types are those of [a field of a record](Registers#the-fields), an enumeration and a reference among them.
- The column of a requisite is neither a standard column nor `path`, `visited` or `trail`: the reader of a hierarchy selects every column of the catalog into a recursive query and gives these names to columns of its own, and PostgreSQL refuses two columns of one name there.
- The owner named by `Owner` is a catalog of the store. A catalog is not owned in a circle.
- A reference of a requisite names a catalog of the store or a document kind of it: [references](#references).
- A catalog and a register, and a catalog and a document kind, may share a name: they live in different schemas. Two catalogs may not.
- A predefined element is declared by a public static property marked `[Predefined]`, which answers an element of the class, never null. `Parent` and `Owner` of the attribute name another declaration, of the same catalog or of the catalog that owns this one: [predefined elements](#predefined-elements).

### Checks at the build of the store

Rejected with `InvalidOperationException` unless said otherwise. The fragments in quotes are what the tests assert.

The class:

- has no `[Catalog]`: "has no [Catalog]". Has `[Catalog]` and a register attribute: "has both".
- is not a non-abstract class with a public parameterless constructor: "public parameterless constructor".
- does not inherit `CatalogElement`: "must inherit CatalogElement".
- has a name outside the pattern: "must start with a lowercase letter".
- has a negative `CodeLength` or `DescriptionLength`: "has a negative length".
- has the series `WithinOwner` or `WithinParent` and no code: "and no code".
- has the series `WithinOwner` and no owner: "WithinOwner and no owner".
- has the series `WithinParent` and no hierarchy: "WithinParent and no hierarchy".
- has autonumbering and no code: "has autonumbering and no code".
- has autonumbering and the code series `None`: "has autonumbering and the code series None". A number is given where codes are unique.

A requisite:

- is not a public property with a public getter and setter: "public getter and setter".
- maps to `id`, `code`, `description`, `parent`, `is_group`, `owner`, `deletion_mark`, `predefined` or `version`: "which every catalog table uses for its own columns". The column is refused stored by the catalog or not.
- maps to `path`, `visited` or `trail`: "which the reader of a hierarchy of the library gives to a column of its own query". The snake_case form of a property is enough to hit the first, as with a requisite called `Path`.
- repeats the column of another: "more than one field with the column".
- is marked `[Dimension]` or `[Resource]`: `NotSupportedException`, "a field of an element is a requisite".
- carries two field attributes: "is marked with 2 field attributes: a property is one field".
- has a type outside the supported ones: `NotSupportedException`.

A declaration of a predefined element, a property marked `[Predefined]`:

- is not a public static property with a public getter that answers an element of the class, an instance property or a private one marked like a declaration included: "must be a public static property with a public getter that answers an element of the class".
- answers null: "answers null: it is an element of the class, as an insert takes it".
- names a parent, and the catalog is not hierarchical: "has the parent 'Root', and the catalog is not hierarchical". Names a parent the catalog does not declare: "has the parent 'Root', which is not a predefined element of the catalog".
- names a parent that is not a group where only a group can be a parent: "has the parent 'NotAGroup', which is not a group of the catalog: only a group can be a parent there".
- is its own parent: "cannot be its own parent". With others, is a parent of one of its ancestors: "are parents of one another in a circle: 'One' is under 'Two' and 'Two' under 'One'".
- gives a parent or an owner both in its attribute and in its element: "gives a parent in its attribute and in its element: one of them".
- names an owner, and the catalog has no owner: "has the owner 'Something', and the catalog has no owner".
- shares an id with another declaration: "have one id '…': one id, one element". Shares a code with one, where the code series makes it one: "have one code 'USD': one code, one element in its code series".
- cannot be written as an insert checks an element, an empty code, a code too long, an element of an owned catalog without an owner: "cannot be written:", then the sentence of the insert.

The model:

- the same element class twice: "is registered more than once". The same name twice: "is used by more than one element class".
- an owner that is not a catalog of the store: "is not a catalog of this store".
- a reference of a requisite that names a class which is neither a catalog nor a document kind of the store: "is not a catalog of this store", or "is not a document kind of this store" for a class which inherits `Document`.
- an owner that is owned in a circle: "in a circle".
- a declaration that names an owner which is not a predefined element of the catalog that owns its own: "has the owner 'Truck', which is not a predefined element of the catalog 'countries'".

## Writing an element

An element is written on its own, or in a [set of elements](#writing-a-set-of-elements), in the transaction of the session or in one of its own. In a store that keeps tenants, in the transaction of the application alone: [Tenants](Tenants).

```csharp
// A group needs no code in a catalog with a code; an element needs one.
var lenses = new Nomenclature { Description = "Lenses", IsGroup = true };
await session.InsertAsync(lenses);
// lenses.Id was empty: a new one is set on the object before the statement, and the version of the row after it
var lens = new Nomenclature { Code = "00000000001", Description = "Lens 50mm", Parent = lenses.Id, Service = true };
await session.InsertAsync(lens);

// The element carries the version of its row: an update writes only while the row is of that version.
lens.Description = "Lens 50mm f/1.8";
await session.UpdateAsync(lens);

// A group moves under another one in one call, with everything under it: only the group is written.
var optics = new Nomenclature { Description = "Optics", IsGroup = true };
await session.InsertAsync(optics);
await session.MoveAsync<Nomenclature>(lenses.Id, optics.Id);

await session.SetDeletionMarkAsync<Nomenclature>(lenses.Id);
await session.SetDeletionMarkAsync<Nomenclature>(lenses.Id, mark: false);

await session.DeleteAsync<Nomenclature>(lens.Id);
await session.DeleteAsync<Nomenclature>(lenses.Id);
```

- `InsertAsync` inserts an element. An element without an id gets one before the statement, and it is set on the object, so the application can refer to it right away. An element is never inserted marked: `DeletionMark` is set to false. Nor is it inserted predefined, whatever its object says: a predefined element comes from its declaration. The version of the new row is set on the object after the statement. In a catalog with autonumbering an element written without a code gets the next one of its code series, and the code is set on the object too: [autonumbering](#autonumbering).
- `UpdateAsync` writes a stored element: its code, its description, its parent, its owner and its requisites. Its kind, its deletion mark and its name of a predefined element stay. An element that is not stored is refused, and so is one without an id, and one without a version, which was not read. Nothing is written when the stored row is of another version. The version of the written row is set on the object after the statement.
- `DeleteAsync(id, version = 0)` deletes an element, or a group with nothing under it. A version other than zero makes it refuse an element of another version. A predefined element is never deleted, and neither is an element that owns one: [predefined elements](#predefined-elements).
- `SetDeletionMarkAsync(id, mark = true, version = 0)` sets or clears the mark, and checks the version the same way when one is given. A predefined element is never marked, and neither is an element whose mark would reach one: [predefined elements](#predefined-elements).
- `MoveAsync(id, parent, version = 0)` moves an element under another parent, or to the root, and everything under it moves with it: the element alone is written. It checks the version the same way when one is given: [moving](#moving).

### What is refused before the database is touched

`InvalidOperationException`, and nothing reaches the database:

- a catalog with a code and without autonumbering, and an element whose code is empty or longer than `CodeLength`: "the code of the element '…' is empty", "has at most 11". A group may have no code: an empty one is left out of the write, as the code of a catalog without one. A code too long is refused for a group too. In a catalog with autonumbering an element or a group left without a code is one the write numbers.
- in a catalog with autonumbering, a prefix that leaves no digit of the code for the number: "leaves no digit". The prefix is looked at when the element is to be numbered, and only then.
- a description longer than `DescriptionLength`: "has at most 150".
- an element of an owned catalog without an owner: "has none".
- an element that is its own parent: "cannot be its own parent".
- an update of an element without an id: "has no id".
- an update of an element without a version: "has no version: an update writes an element as it was read. Read it first, change it, then write it."

The kind of an element comes before its code: in a catalog without groups `IsGroup` is set to false first, so an object cannot pass for a group to escape its code.

### What the statement itself checks

The library checks the parent and the owner inside the statement: when one of them fails, nothing is written, and the database is then asked which one did. No foreign key stands on the tables.

- The parent exists: "is not an element of the catalog 'nomenclature'".
- In a hierarchy of groups and elements, the parent is a group: "is not a group of the catalog 'nomenclature': only a group can be a parent there".
- The parent is neither the element itself nor below it: "is the element itself or below it in the catalog 'jobs': an element cannot be its own ancestor".
- In an owned catalog with a hierarchy, the parent has the owner of the element: "has another owner in the catalog 'contracts': an element and its parent have one owner".
- The owner exists: "is not an element of the catalog 'nomenclature'".
- On an update, the element is stored: "is not stored in the catalog 'countries'"; and it is still of the version it was read with: "was changed by another session since it was read: read it again and repeat the change".
- On an update, the kind does not change: "the kind of a stored element cannot change".
- On an update in an owned catalog with a hierarchy, nothing of another owner is under the element when its owner would change: "cannot change: elements or groups under it have another owner. Move what is under it out of it first". What is under a parent has the owner of the parent, and 1C:Enterprise does not carry a new owner down to what is under it: the library keeps what is under it out of another owner instead.
- Where the store checks references, a requisite which is a reference names a stored element of its catalog: "names the element '…' of the catalog 'currencies', which is not stored". The empty reference and a NULL pass: [references](#references).

An insert under a group of `nomenclature` is one statement, and it answers the version of the new row:

```sql
WITH RECURSIVE "above" AS (
    SELECT "id", "parent" FROM "cat"."nomenclature" WHERE "id" = @p3
    UNION ALL
    SELECT "element"."id", "element"."parent" FROM "cat"."nomenclature" "element"
        JOIN "above" ON "element"."id" = "above"."parent"
) CYCLE "id" SET "visited" TO true DEFAULT false USING "trail"
INSERT INTO "cat"."nomenclature" ("id", "code", "description", "parent", "is_group", "deletion_mark", "article", "default_unit", "service")
SELECT @p0, @p1, @p2, @p3, @p4, false, @p5, @p6, @p7
WHERE EXISTS (SELECT 1 FROM "cat"."nomenclature" WHERE "id" = @p3 AND "is_group")
  AND NOT EXISTS (SELECT 1 FROM "above" WHERE "id" = @p0)
RETURNING ("xmin"::text)::bigint
```

An update of that element writes it only while the row is of the version it was read with, `@p7`:

```sql
WITH RECURSIVE "above" AS (
    SELECT "id", "parent" FROM "cat"."nomenclature" WHERE "id" = @p2
    UNION ALL
    SELECT "element"."id", "element"."parent" FROM "cat"."nomenclature" "element"
        JOIN "above" ON "element"."id" = "above"."parent"
) CYCLE "id" SET "visited" TO true DEFAULT false USING "trail"
UPDATE "cat"."nomenclature" AS "stored"
SET "code" = @p0, "description" = @p1, "parent" = @p2, "article" = @p3, "default_unit" = @p4, "service" = @p5
WHERE "stored"."id" = @p6
  AND ("stored"."xmin"::text)::bigint = @p7
  AND "stored"."is_group" = @p8
  AND EXISTS (SELECT 1 FROM "cat"."nomenclature" WHERE "id" = @p2 AND "is_group")
  AND NOT EXISTS (SELECT 1 FROM "above" WHERE "id" = @p6)
RETURNING ("xmin"::text)::bigint
```

An element at the root of a catalog without an owner, and an update of an element of a flat catalog, have nothing to check but the version.

### Uniqueness

The primary key and the index of the code series are what makes a code unique. A violation reaches the application as an `InvalidOperationException` from the methods of the session; the statements alone answer the exception of PostgreSQL.

- the id of a stored element: "'…' is already stored in the catalog 'countries': insert a new element, or update the stored one".
- a code: "The code '00000000002' of the element '…' is not unique in the catalog 'nomenclature'", "among the elements of the owner '…' in the catalog 'units'", or "among the elements of the root of the catalog 'jobs'".

In a store that keeps tenants an id and a code are unique within a tenant: two tenants can have one code.

A violation inside a transaction, the session's or the application's, aborted that transaction: the sentence ends with "The transaction is aborted: roll it back.", and the exception of PostgreSQL stays as the inner exception. Without a transaction the write had one of its own, which is gone with the error, and the session is free to go on.

### The deletion mark

`SetDeletionMarkAsync` marks an element, everything under it in a hierarchy, and the elements of the catalogs owned by the element and by everything under it, of those they own, and so on, as in 1C:Enterprise: a marked group takes the units of every element in it along. `mark: false` clears the mark the same way. A marked element is read like any other: a condition like `x => !x.DeletionMark` is what leaves it out. An element that is not stored is refused: "is not stored", and one that is no longer of the version given: "was changed by another session since it was read".

A mark changes the version of everything it reaches: an element under a marked group is no longer of the version it was read with.

A predefined element is never marked, and neither is an element whose mark would reach one: itself, a predefined element under it, or one among the elements of the catalogs it owns. Nothing is marked then: [predefined elements](#predefined-elements).

### Deleting

- In a hierarchy, an element with elements or groups under it is not deleted: "has elements or groups under it and cannot be deleted". One with nothing under it is, an empty group too. A marked element is deleted like any other.
- An owner takes the elements of its owned catalogs with it, and of those they own: a nomenclature takes its units, and a unit takes its packages. They go first, the deepest catalog first, then the owner.
- An element that is not stored is refused: "is not stored", and one that is no longer of the version given: "was changed by another session since it was read".
- What refers to the element through a reference is not looked at, as a delete from code does not look in 1C:Enterprise: a dimension of a register or a requisite of another element keeps the id, and it still answers. Ask `UsedByAsync` what refers to an element where a delete should be refused: [references](#references).
- A predefined element is never deleted, and neither is an element that owns one, in any catalog of the chain of its owners: the cascade would take it along: [predefined elements](#predefined-elements).

### Moving

`MoveAsync` moves an element under another parent, or to the root, in one statement. As in 1C:Enterprise a move of a group is a write of the group alone: every element points to its parent, so what is under the moved element goes with it without a write of its own.

```csharp
// The lenses, with the lens under them, go under the optics: the group alone is written.
await session.MoveAsync<Nomenclature>(lenses.Id, optics.Id);

// An element goes back to the root by a null parent.
await session.MoveAsync<Nomenclature>(lenses.Id, null);
```

- The element alone is written, by its id: not its code, its description, its owner or its requisites, which are neither read nor written. What is under it keeps its parent and the version of its row.
- The moved element changes version. An object read before the move is refused by an update until the element is read again; an object read before the move under the moved element is written as it was.
- The parent is checked as an update checks it: it exists, it is a group in a hierarchy of groups and elements, in an owned catalog it has the owner the element is stored with, and it is neither the element itself nor below it. The sentences are those of an update: "is not an element of the catalog 'nomenclature'", "is not a group of the catalog 'nomenclature': only a group can be a parent there", "has another owner in the catalog 'contracts': an element and its parent have one owner", and "is the element itself or below it in the catalog 'nomenclature': an element cannot be its own ancestor". An element given as its own parent is refused with the last one.
- An element that is not stored is refused: "is not stored in the catalog 'nomenclature'", and one that is no longer of the version given: "was changed by another session since it was read: read it again and repeat the change". A version of zero checks nothing.
- A flat catalog is refused before a transaction opens: "'…' is not hierarchical, so it has no parents: MoveAsync needs a hierarchical catalog".
- The code of the element stays as it is, whatever the series of the catalog. Where the codes are unique within the parent, the code can be taken under the new parent, the root included: the index of the code series refuses the move, and the sentence says so without the code, which the move does not read: "The code of the element '…' of the catalog 'jobs' is not unique among the elements of the parent '…' in the catalog 'jobs'". Inside a transaction the violation aborts it, as [uniqueness](#uniqueness) says.
- No lock is taken. Two transactions that move two elements under each other each see the tree as it stands, both pass, and what they leave is a cycle, as two updates that change a parent do. Every recursive query stops at a cycle, so no read hangs.
- One element moves per call. A set is moved by `UpdateManyAsync`, with the parent changed on every element read.

A move under a group of `nomenclature` is one statement:

```sql
WITH RECURSIVE "above" AS (
    SELECT "id", "parent" FROM "cat"."nomenclature" WHERE "id" = @p0
    UNION ALL
    SELECT "element"."id", "element"."parent" FROM "cat"."nomenclature" "element"
        JOIN "above" ON "element"."id" = "above"."parent"
) CYCLE "id" SET "visited" TO true DEFAULT false USING "trail"
UPDATE "cat"."nomenclature" AS "stored"
SET "parent" = @p0
WHERE "stored"."id" = @p1
  AND ("stored"."xmin"::text)::bigint = @p2
  AND EXISTS (SELECT 1 FROM "cat"."nomenclature" WHERE "id" = @p0 AND "is_group")
  AND NOT EXISTS (SELECT 1 FROM "above" WHERE "id" = @p1)
```

To the root there is nothing to check but the version: `UPDATE "cat"."nomenclature" AS "stored" SET "parent" = NULL WHERE "stored"."id" = @p0`.

## Writing a set of elements

A set of elements is written, updated or deleted in one call and in one statement: `InsertManyAsync`, `UpdateManyAsync` and `DeleteManyAsync`. A set is written as a whole: when one element fails a check, nothing is written, in the transaction of the caller as elsewhere, and `CatalogWriteException` names every element that fails a check with its reason. An empty set writes nothing and does not touch the database.

```csharp
var lenses = new Nomenclature { Description = "Lenses", IsGroup = true };
var frames = new Nomenclature { Description = "Frames", IsGroup = true };
await session.InsertManyAsync(new[] { lenses, frames });                 // the Id and the Version of each are set

var lens = new Nomenclature { Code = "00000000001", Description = "Lens 50mm", Parent = lenses.Id };
var frame = new Nomenclature { Code = "00000000002", Description = "Frame", Parent = frames.Id };
await session.InsertManyAsync(new[] { lens, frame });

// An update takes the elements as they were read; a delete takes the id and the version of each.
lens.Description = "Lens 50mm f/1.8";
frame.Description = "Frame 24x36";
await session.UpdateManyAsync(new[] { lens, frame });
await session.DeleteManyAsync<Nomenclature>(new[] { (lens.Id, lens.Version), (frame.Id, frame.Version) });

// One refused element refuses the set: nothing is written, and the exception names what failed.
try
{
    await session.InsertManyAsync(new[]
    {
        new Nomenclature { Code = "00000000003", Description = "Lens cap", Parent = lenses.Id },
        new Nomenclature { Code = "00000000004", Description = "Tripod", Parent = Guid.NewGuid() },
    });
}
catch (CatalogWriteException error)
{
    // Nothing is written. error.Refused holds the tripod alone:
    // "The parent '…' of the element '…' is not an element of the catalog 'nomenclature'."
}
```

- Every element is checked as the write of one element checks it: [what is refused before the database is touched](#what-is-refused-before-the-database-is-touched) and [what the statement itself checks](#what-the-statement-itself-checks) hold for each of them.
- The rows go to PostgreSQL as one array per column, so that a set of any size is one statement. The statement writes only when every row passes its checks, and it raises no error when it writes nothing: the transaction of the caller is not aborted and goes on.
- On the happy path the statement is the only round trip. When it writes nothing, one more statement reads a row of flags per element, and the exception is built from them.
- An id or a code that is stored already is one of the checks of the statement, with its reason. For one element it is still the exception of PostgreSQL, which aborts a transaction; for a set, only another session storing one while the set is being written answers that exception.
- `CatalogWriteException` is an `InvalidOperationException` with `CatalogName` and `Refused`: the elements that fail a check, in the order of the set, each with its `Id`, its `Reason` and the `Element` as it was given, which is null for a delete. Its message carries the first ten reasons. An element that passes its own checks and is not written because the set is refused is not among them: to skip what is refused, write the set again without it.
- A delete takes the elements by their ids and by the versions they were read with, as `DeleteAsync` does, and zero means no check. One element with elements or groups under it refuses the set. An owner takes the elements of its owned catalogs with it, for every element of the set.
- The elements written without a code get one, in the order of the set and each in its own series: [autonumbering](#autonumbering).

### The elements of a set do not refer to one another

The parent of an element of a set is stored before the set is written, on an insert and on an update: a group and the elements under it are two calls. A file is loaded by one call per level of its hierarchy, as the id of each group is set on its object by the call that writes it. The same holds for a reference: an element that a reference of the set names is stored before the set is, and a reference to an element of the same set refuses the set, where the store checks references: [references](#references).

### What refuses a set before the database is touched

`CatalogWriteException`, and nothing reaches the database. Every element that fails is named, not the first one alone, in the order of the set, each with the sentence the write of one element would be refused with:

- an element that cannot be written, as [one is above](#what-is-refused-before-the-database-is-touched): an empty code, a code or a description too long, an element without an owner, an update without an id or a version.
- two elements of the set with one id: "The set has more than one element with the id '…' in the catalog 'nomenclature': one id, one element." Both are named, and a delete says the same of two rows.
- two elements with one code where the code series makes it one: "The set has more than one element with the code '…' in the catalog 'nomenclature': one code, one element.", "among the elements of the owner '…' in the catalog 'units'", or "among the elements of the root of the catalog 'jobs'". Two groups without a code are no double.
- a parent that is in the set: "The parent '…' of the element '…' is written in the same set: write it first, then what goes under it."

### What the statement of a set checks

The checks are those of the write of one element, for each row, and what the set needs on top of them. An insert of two elements under a group of `nomenclature`:

```sql
WITH "set" AS (
    SELECT * FROM unnest(@p0, @p1, @p2, @p3, @p4, @p5, @p6, @p7) AS "source" ("id", "code", "description", "parent", "is_group", "article", "default_unit", "service")
),
"checked" AS (
    SELECT "id", "code", "description", "parent", "is_group", "article", "default_unit", "service", (
        NOT EXISTS (SELECT 1 FROM "cat"."nomenclature" "stored" WHERE "stored"."id" = "set"."id")
        AND NOT EXISTS (SELECT 1 FROM "cat"."nomenclature" "stored" WHERE "stored"."code" IS NOT DISTINCT FROM "set"."code" AND "set"."code" IS NOT NULL)
        AND ("set"."parent" IS NULL OR EXISTS (SELECT 1 FROM "cat"."nomenclature" WHERE "id" = "set"."parent" AND "is_group"))
    ) AS "ok"
    FROM "set"
)
INSERT INTO "cat"."nomenclature" ("id", "code", "description", "parent", "is_group", "deletion_mark", "article", "default_unit", "service")
SELECT "id", "code", "description", "parent", "is_group", false, "article", "default_unit", "service"
FROM "checked"
WHERE (SELECT bool_and("ok") FROM "checked")
RETURNING "id", ("xmin"::text)::bigint
```

- `"ok"` says whether the row passes every check: its id and its code are free among the stored rows, and its parent is stored and can stand above it. The write stands on `(SELECT bool_and("ok") FROM "checked")`: all the rows pass, or none is written.
- The statement answers the id and the version of every new row, and the version is set on each object.
- An insert of a set has no ancestors to walk: a new element stands under a stored parent, so nothing stored stands under it, and no element of the set stands under another.
- An update of a set looks for the parent of each element among the ancestors of the element **in the tree as the set would leave it**. Two moves that pass alone can make a cycle together: A under X and B under Y, where X is stored under B and Y under A. One statement sees the stored tree, so the walk follows the parent that the set gives to an element of the set:

```sql
"above" AS (
    SELECT "set"."id", "element"."id" AS "ancestor", CASE WHEN "written"."id" IS NULL THEN "element"."parent" ELSE "written"."parent" END AS "parent"
    FROM "set"
        JOIN "cat"."nomenclature" "element" ON "element"."id" = "set"."parent"
        LEFT JOIN "set" "written" ON "written"."id" = "element"."id"
    UNION ALL
    SELECT "above"."id", "element"."id", CASE WHEN "written"."id" IS NULL THEN "element"."parent" ELSE "written"."parent" END
    FROM "above"
        JOIN "cat"."nomenclature" "element" ON "element"."id" = "above"."parent"
        LEFT JOIN "set" "written" ON "written"."id" = "element"."id"
) CYCLE "id", "ancestor" SET "visited" TO true DEFAULT false USING "trail"
```

  `"written"` is the element of the set when the walk meets one: its parent is the one the set gives it, a null at the root included. The cycle clause names two columns, as a row of the walk is told by the element of the set and by its ancestor. A cycle clause over several columns needs PostgreSQL 18.
- A delete of a set checks every row as `DeleteAsync` does, and stands on all of them passing:

```sql
WITH "set" AS (
    SELECT * FROM unnest(@p0, @p1) AS "source" ("id", "version")
),
"checked" AS (
    SELECT "id", "version", (
        EXISTS (SELECT 1 FROM "cat"."nomenclature" WHERE "id" = "set"."id")
        AND ("set"."version" = 0 OR EXISTS (SELECT 1 FROM "cat"."nomenclature" WHERE "id" = "set"."id" AND ("xmin"::text)::bigint = "set"."version"))
        AND NOT EXISTS (SELECT 1 FROM "cat"."nomenclature" "child" WHERE "child"."parent" = "set"."id")
    ) AS "ok"
    FROM "set"
),
"deleted" AS (
    DELETE FROM "cat"."nomenclature"
    WHERE "id" IN (SELECT "id" FROM "checked")
      AND (SELECT bool_and("ok") FROM "checked")
    RETURNING "id"
)
SELECT "id" FROM "deleted"
```

## Autonumbering

A catalog with `Autonumbering` gives a code to an element written without one, a group too: the `CodePrefix` of the element and the next number of its code series, with leading zeros in all the digits the code has left after the prefix. The next number is one more than the greatest code stored of that form in that series; 1C:Enterprise issues the number after the greatest one of the series and the prefix too, and of any form, as [the form of the code](#autonumbering) says. The library keeps no counter and adds no table: the codes stored are the counter.

```csharp
var lenses = new Nomenclature { Description = "Lenses", IsGroup = true };
await session.InsertAsync(lenses);
var lens = new Nomenclature { Code = "00000000001", Description = "Lens 50mm", Parent = lenses.Id };
await session.InsertAsync(lens);

// A unit written without a code gets the first number of its owner: the owner is the code series.
var pcs = new Unit { Description = "pcs", Owner = lens.Id, Factor = 1m };
await session.InsertAsync(pcs);
// pcs.Code is "00001"

// A code given by hand moves the numbering past it.
await session.InsertAsync(new Unit { Code = "00040", Description = "dozen", Owner = lens.Id, Factor = 12m });
var box = new Unit { Description = "box", Owner = lens.Id, Factor = 10m };
await session.InsertAsync(box);
// box.Code is "00041"

// The prefix is followed by the number in the digits the code has left, and it is a numbering of its own.
var pack = new Warehouse { Description = "Pack", CodePrefix = "AB" };
await session.InsertAsync(pack);
// pack.Code is "AB001": the codes of the catalog without the prefix are not counted in it

// A set is numbered in the order of the set, each element in its own series.
var frame = new Nomenclature { Code = "00000000002", Description = "Frame" };
await session.InsertAsync(frame);
await session.InsertManyAsync(new[]
{
    new Unit { Description = "pcs", Owner = frame.Id, Factor = 1m },
    new Unit { Description = "dozen", Owner = lens.Id, Factor = 12m },
    new Unit { Description = "box", Owner = frame.Id, Factor = 10m },
});
// "00001" and "00002" of the frame, "00042" of the lens
```

- **The form of the code.** A numbered code is the prefix and a number in all the remaining digits: `00001` in a code of five, `AB001` after a prefix of two. The numbering counts only the codes of that form. A code given by hand of another form, `9` or `AB1`, is no number to go past, and it is never a code the library can give, so nothing collides: `9` and `00009` are two codes, not one number twice. An application that keeps a number in a code writes it in all the digits. 1C:Enterprise increases the right numeric part of any greatest code, whatever its form: a code given by hand of another form can be the greatest there, and the numberer goes on from it, until that code is corrected or deleted ([1C:ИТС, «Автонумерация»](https://its.1c.ru/db/content/metod8dev/src/developers/platform/metod/applied/i8102745.htm), [«Особенности работы механизма автонумерации»](https://its.1c.ru/db/metod8dev/content/1550/hdoc)). Here such a code is left alone, which is a difference.
- **Inside the transaction.** A numbered write is three statements: the lock of the series, the greatest code stored, and the write. The lock is an advisory lock of the transaction, and it lives until the transaction ends: in the transaction of the application, as long as the application keeps it open. The numbered writes of one series wait for it, and each gets the next number, so two writes never take one number. A write of a code given by hand takes no lock. In a hierarchy of elements the root is one series among the others.
- **`ReadCommitted` alone.** Under another isolation level the greatest code would be read as of the start of the transaction, not as it stands after the wait for the lock. A numbered write in such a transaction is refused before the database is touched: "The catalog 'units' has autonumbering, which reads the greatest code stored before it writes: number its elements in a transaction of the isolation level ReadCommitted." A code given by hand is written as in any catalog.
- **A set.** The elements of a set written without a code are numbered in the order of the set, each after every code the set holds in its series that is of the form under its prefix: a code given by hand, wherever it stands in the set, or a code the library gave to an element before it. So two codes of one set never meet, under two prefixes whose rooms lie one inside the other too, as no prefix and `2`: each goes past what the other was given. An element whose number would not fit the digits left is refused before the write: the set throws `CatalogWriteException` and names it, and nothing is written.
- **A rollback, a delete.** A transaction that is rolled back gives its number back, as nothing is stored but the element. The number of a deleted element that was the greatest is taken again, as in 1C:Enterprise.
- **When the numbers are used up.** When every number of the digits left is stored, the element cannot be numbered: "The element '…' cannot be numbered among the elements of the owner '…' in the catalog 'units': every number of 1 digit after the prefix '0000' is taken." An element written alone throws `InvalidOperationException`.
- **What stays on the object.** A code the library gave stays on the element when its write is refused, as its id does.
- **In a store that keeps tenants** every tenant numbers from its own codes, and its lock is its own: [Tenants](Tenants).
- **Nothing is added to the store.** No table, no sequence and no column: a store that exists numbers from its first write.

A write that numbers locks the series of every element it numbers, in one statement. The scopes are sorted, and every session sorts them the same way, so that two sets never wait for each other:

```sql
SELECT pg_advisory_xact_lock(hashtextextended('cat.units|' || "source"."owner"::text, 0))
FROM unnest(@p0) AS "source" ("owner")
```

Then it reads the greatest code stored under every series and prefix, in one statement. The code is read backwards from the room the prefix leaves, from the prefix with zeroes to the prefix with nines, by the index of the code series:

```sql
SELECT "series"."owner", "series"."prefix", "greatest"."code"
FROM (SELECT DISTINCT "owner", "prefix" FROM unnest(@p0, @p1) AS "source" ("owner", "prefix")) AS "series"
LEFT JOIN LATERAL (
    SELECT "stored"."code"
    FROM "cat"."units" "stored"
    WHERE "stored"."owner" = "series"."owner"
      AND "stored"."code" >= "series"."prefix" || repeat('0', 5 - char_length("series"."prefix"))
      AND "stored"."code" <= "series"."prefix" || repeat('9', 5 - char_length("series"."prefix"))
    ORDER BY "stored"."code" DESC
    LIMIT 1
) AS "greatest" ON true
```

The first read does not check the form of the code: the planner expects few rows of a form and would read the whole series to find them. When the greatest code of the room is of another form, an unpadded `9` given by hand, the series is read once more for the form alone.

## Predefined elements

A predefined element belongs to the application and not to the user, as a predefined item does in 1C:Enterprise: the code knows it without a search. It is declared in the element class, by a public static property marked `[Predefined]` that answers an element as an insert takes it. The name of the property is the name of the predefined element, and the name is what tells a stored element from its declaration.

```csharp
// A predefined group, and an element declared under it: the attribute names its parent as the code does, by nameof.
[Catalog("categories", Hierarchy = CatalogHierarchy.GroupsAndElements, CodeLength = 4)]
public sealed class Category : CatalogElement
{
    [Predefined] public static Category Office => new() { IsGroup = true, Description = "Office" };
    [Predefined(Parent = nameof(Office))] public static Category Paper => new() { Code = "0001", Description = "Paper" };
}

// A predefined vehicle with its requisite, and a predefined wheel of the truck: the owner is the predefined element of that name.
[Catalog("vehicles", CodeLength = 5)]
public sealed class Vehicle : CatalogElement
{
    [Requisite] public int Axes { get; set; }

    [Predefined] public static Vehicle Truck => new() { Code = "TRUCK", Description = "Truck", Axes = 3 };
}

[Catalog("wheels", Owner = typeof(Vehicle), CodeLength = 4, CodeSeries = CodeSeries.WithinOwner, Autonumbering = true)]
public sealed class Wheel : CatalogElement
{
    [Predefined(Owner = nameof(Vehicle.Truck))] public static Wheel Front => new() { Description = "Front" };
}

await store.EnsureCreatedAsync();                                               // the tables, then the predefined elements that are absent
var dollar = await session.GetPredefinedAsync<Currency>(nameof(Currency.Usd));
var paper = await session.GetPredefinedAsync<Category>(nameof(Category.Paper));
var front = await session.GetPredefinedAsync<Wheel>(nameof(Wheel.Front));
// dollar.Code is "USD", paper.Parent is the id of the predefined group Office,
// and front has the truck for its owner and the first number of the truck for its code, "0001".
```

- **The declaration.** The property is read once, when the store is built, and it is never written itself: every write stores a copy of what it answered. `Parent` and `Owner` of the attribute name another declaration, of the same catalog or of the catalog that owns this one. Without them the `Parent` and the `Owner` of the element are ids of stored elements, as for any insert; given both ways, by a name and by an id, a declaration is refused. `DeletionMark` of the declared object counts for nothing, as on an insert.
- **The name is the identity.** A write reads the names that are stored and writes a declaration when its name is absent. An `Id` the declaration gives is the id of its row; without one, every write gives a new one. A declaration changes nothing of an element that is stored, not its code, its description, its requisites, its parent or its owner, which a user may change as in 1C:Enterprise.
- **What goes first.** A predefined parent is stored before the elements declared under it, and a catalog before the catalogs it owns, whose declarations name their owners. Each level is one statement, that of a set, with the checks of a set: one refused element refuses its level and throws `CatalogWriteException`, which names it. A declaration whose requisite is a reference is checked as any element is, where the store checks references; the catalogs are ordered by their owners alone, so a declaration that refers to a predefined element of a catalog written after it, or of the same level, is refused with its sentence. The catalog it refers to is declared first: [references](#references).
- **When it is written.** `EnsureCreatedAsync` writes the predefined elements that are absent right after the script, and `session.WritePredefinedAsync()` writes them at any time: a write finds nothing to do when they are all stored. Nothing happens at all when no catalog declares any. In a store that keeps tenants the rows belong to a tenant, and the application calls `WritePredefinedAsync` in the transaction of a tenant when it creates it: [Tenants](Tenants).
- **The lock.** The write takes an advisory lock of the transaction on the catalog before it reads the names stored, so that two sessions that write the same elements wait for one another and the second writes nothing. The lock lives until the transaction ends, as the lock of a code series does.
- **A code.** An element declared with a code is written with it, and one declared without a code gets the next one of its code series in a catalog with [autonumbering](#autonumbering), by a numbered write. A declared code that is stored already refuses the element, as it refuses an insert.
- **Reading.** `GetPredefinedAsync(name)` answers the element of that name with its version, the element `GetAsync` answers by its id, or null when it is not stored. A name the class does not declare is refused before the database is touched: "The catalog 'currencies' has no predefined element named 'Uds': its predefined elements are 'Usd' and 'Eur'." Every reader answers a predefined element like any other, with `Predefined` set to its name and to null for the others, and `Predefined` is a field of a condition: `x => x.Predefined != null`.
- **An update, a move.** A predefined element is updated and moved like any other, and the name is never written by them, whatever the object says.
- **A delete** never takes a predefined element: "The element '…' of the catalog 'currencies' is the predefined element 'Usd' and cannot be deleted." Nor an element that owns one, in any catalog of the chain of its owners, which the cascade would take along: "owns a predefined element, in the catalogs it owns, and cannot be deleted." In a set the same refusals are reasons of a `CatalogWriteException`.
- **A mark** never reaches a predefined element: "The element '…' of the catalog 'currencies' is the predefined element 'Usd' and cannot be marked for deletion." Nor is it set on an element whose mark would reach one, a group with a predefined element under it or an element with one among the elements of the catalogs it owns: "has a predefined element under it, or in the catalogs it owns, and cannot be marked for deletion." Nothing is marked then, and clearing a mark is refused the same way.
- **A declaration removed** from the class leaves its row, with its name. `GetPredefinedAsync` refuses that name from then on, a condition over `Predefined` still answers the row, and a delete and a mark still refuse it: the SQL of the application alone removes it.
- **A store that exists.** The column `predefined` stands on every table of a new store, and the index `ux_<name>_predef` on the table of a catalog that declares predefined elements. A catalog that declares none works as before, and its statements do not name the column. Nothing in the library adds a column to a table that exists: a catalog that gets predefined elements on such a table is refused by `EnsureCreatedAsync` until the application adds it, `ALTER TABLE "cat"."<name>" ADD COLUMN "predefined" text;`, and the index comes with the next run.

A predefined element is read by its name, and the index of the names makes one row at the most:

```sql
SELECT "id", "code", "description", "deletion_mark", "predefined", ("xmin"::text)::bigint AS "version"
FROM "cat"."currencies"
WHERE "predefined" = @p0
```

A delete of the catalog carries its guard, and the delete of an owner one for every catalog of its chain:

```sql
DELETE FROM "cat"."currencies" WHERE "id" = @p0 AND ("xmin"::text)::bigint = @p1
    AND "predefined" IS NULL
```

```sql
DELETE FROM "cat"."vehicles" WHERE "id" = @p0
    AND "predefined" IS NULL
    AND NOT EXISTS (SELECT 1 FROM "cat"."wheels" WHERE "owner" = @p0 AND "predefined" IS NOT NULL)
```

A write locks the catalog, reads the names stored with their ids, and writes each level that is absent by the statement of a set, with the name among its columns:

```sql
SELECT pg_advisory_xact_lock(hashtextextended('cat.currencies|predefined', 0));
```

```sql
SELECT "predefined", "id"
FROM "cat"."currencies"
WHERE "predefined" IS NOT NULL
ORDER BY "predefined"
```

## Reading

| Reader | What it answers |
|---|---|
| `GetAsync(id)` | The element with the id, or null |
| `GetPredefinedAsync(name)` | The predefined element with the name, or null when it is not stored: [predefined elements](#predefined-elements) |
| `FindByCodeAsync(code, owner?, parent?)` | The first element with the code, in the order of the catalog, or null |
| `FindByDescriptionAsync(description)` | The first element with the description, or null: a description is not checked for uniqueness |
| `SelectAsync(condition, offset, limit)` | Every element that matches a condition, as [Conditions](Conditions) translates one; [a page](#pages) of them when an offset or a limit is given |
| `SelectByParentAsync(parent?, condition?, offset, limit)` | The elements and groups directly under a parent that match the condition; without a parent, those of the root. A page of them when an offset or a limit is given |
| `SelectByOwnerAsync(owner, condition?, offset, limit)` | The elements and groups of one owner that match the condition. A page of them when an offset or a limit is given |
| `SelectInHierarchyAsync(parent?, condition?, offset, limit)` | Everything under a parent, on every level and without the parent itself, that matches the condition; without a parent, everything in the catalog. A page of them when an offset or a limit is given |
| `UsedByAsync(id)` | What refers to an element: one `ElementUse` for every field of a register or of a catalog that holds its id in a reference, with the number of rows: [references](#references) |

```csharp
var pcs = await session.FindByCodeAsync<Unit>("00001", owner: lens.Id);
var sameCodeUnderAnotherParent = await session.FindByCodeAsync<Job>("SAME-001", parent: second.Id);
var children = await session.SelectByParentAsync<Nomenclature>(lenses.Id);
var tree = await session.SelectInHierarchyAsync<Nomenclature>(lenses.Id, x => !x.IsGroup);
var services = await session.SelectAsync<Nomenclature>(x => x.Service && x.Parent == lenses.Id);
var page = await session.SelectAsync<Nomenclature>(offset: 40, limit: 20);
```

- Every reader answers the version with the element.
- The order is that of the catalog: by code, else by description, else by id; the id ends a tie. In a catalog with groups and a code a group without a code comes first among its siblings, by its description: it sorts as if its code were empty. `SelectInHierarchyAsync` answers in depth first, a parent before its children and siblings in the order of the catalog.
- A condition of the last three readers selects the rows that are answered. In a hierarchy it stands on the result of the traversal: an element is answered under a parent that does not match the condition.
- The series of the catalog says what tells an element from another with the same code in `FindByCodeAsync`: the series `WithinOwner` needs the owner, "unique within an owner"; the series `WithinParent` takes null for the root. A scope the catalog does not store is refused: "has no owner", "is not hierarchical".
- A catalog without a code has no search by code: "has no code". One without a description has no search by description: "has no description".
- `SelectByParentAsync` and `SelectInHierarchyAsync` need a hierarchical catalog: "is not hierarchical". `SelectByOwnerAsync` needs an owned one: "has no owner".
- A class that is not a catalog of the store: "is not a catalog of this store".
- A cycle made without the library, which its own writes refuse, does not hang `SelectInHierarchyAsync`: the traversal is cut where an element would come back, and each element appears once.
- The four readers that answer several rows take an offset and a limit after the condition: [pages](#pages).
- A query composes the parts a reader takes, call by call: conditions, an order and a page: [queries](Queries). The children of a parent are a condition of it, `Where(x => x.Parent == lenses.Id)`, and `SelectInHierarchyAsync` stays the reader of a tree.

### Pages

`SelectAsync`, `SelectByParentAsync`, `SelectByOwnerAsync` and `SelectInHierarchyAsync` answer a page of their rows: `offset` rows are left out, and at most `limit` are answered. Both come after the condition, and both are optional: without a limit every row is answered from the offset, and an offset of zero, the default, leaves none out.

```csharp
// The first two pages of 20 rows each.
var first = await session.SelectAsync<Nomenclature>(offset: 0, limit: 20);
var second = await session.SelectAsync<Nomenclature>(offset: 20, limit: 20);

// Every row from the 40th on, and the first 20.
var rest = await session.SelectAsync<Nomenclature>(offset: 40);
var head = await session.SelectAsync<Nomenclature>(limit: 20);

// The condition comes first: the offset counts the rows that match it.
var services = await session.SelectAsync<Nomenclature>(x => x.Service, offset: 40, limit: 20);
```

A page of 20 countries from the 40th:

```sql
SELECT "id", "description", "deletion_mark", ("xmin"::text)::bigint AS "version"
FROM "cat"."countries"
ORDER BY "description", "id"
LIMIT @p0
OFFSET @p1
```

- The page is cut from the rows of the reader in its order: the order of the catalog for three of them, and the depth-first order of the tree for `SelectInHierarchyAsync`. The condition comes first: the offset counts the rows that match it, not the rows of the catalog.
- A clause stands for what is given alone: a reader without an offset or a limit is the statement it was, the first page carries no `OFFSET`, and a page with a limit alone is `LIMIT` alone.
- No reader counts the rows; a query does, by `CountAsync`: [queries](Queries). From a reader, a last page is one with fewer rows than its limit; to know whether another page follows, ask for one row more than is shown. A page from past the last row is empty, and so is one with a limit of zero.
- A page is a place in the order of the catalog, not a set of elements. An element written before that place between two pages makes a row repeat on the page read next, and one deleted there loses a row. The pages read in one transaction of the `RepeatableRead` isolation level see one snapshot, as PostgreSQL keeps one for a whole transaction; read one after the other without such a transaction, they see the data as it stands when each of them is read.
- In a hierarchy the page is cut from the rows the traversal answers, by the path of the tree, so a child can come without the parent that precedes it. The traversal goes through the whole tree all the same: the limit leaves rows out of the answer, not out of the walk.
- A negative offset or a negative limit is refused before the database is touched: `ArgumentOutOfRangeException`, "The offset of a page cannot be negative." or "The limit of a page cannot be negative."
- Every page answers the version with its elements.

## Storage

The schema `cat`, one table per catalog: [Storage](Storage). For `nomenclature`:

```sql
CREATE TABLE IF NOT EXISTS "cat"."nomenclature" (
    "id" uuid NOT NULL,
    "code" varchar(11),
    "description" varchar(150),
    "parent" uuid,
    "is_group" boolean NOT NULL,
    "deletion_mark" boolean NOT NULL,
    "predefined" text,
    "article" text,
    "default_unit" uuid,
    "service" boolean,
    CONSTRAINT "pk_nomenclature" PRIMARY KEY ("id")
);
CREATE INDEX IF NOT EXISTS "ix_nomenclature_parent" ON "cat"."nomenclature" ("parent");
CREATE UNIQUE INDEX IF NOT EXISTS "ux_nomenclature_code" ON "cat"."nomenclature" ("code") NULLS NOT DISTINCT WHERE "code" IS NOT NULL;
```

No column stores the version of an element: the readers answer the system column `xmin` of the row. Nothing stands for the [autonumbering](#autonumbering) either: the next number is read from the codes stored. Nor for a [reference](#references): its column is a `uuid`, as that of a `Guid`, and no index stands on it. The column `predefined` stands on every table, empty where the catalog declares no predefined element, and a catalog that declares some gets one index more, `ux_<name>_predef`, unique on the rows that have a name:

```sql
CREATE UNIQUE INDEX IF NOT EXISTS "ux_currencies_predef" ON "cat"."currencies" ("predefined") WHERE "predefined" IS NOT NULL;
```

## Conditions over elements

A condition of a catalog is a typed lambda over the element, translated as a condition of a register is: [Conditions](Conditions). The standard attributes the catalog stores and the requisites are its fields; one the catalog does not store is refused: "'Code' is not a stored field of the catalog 'countries' and cannot be used in its condition." `Version` is not a field either: it is no column of the table. Nor is `CodePrefix`: it is read by an insert alone. `Predefined` is a field in a catalog that declares predefined elements, `x => x.Predefined != null` and `x => x.Predefined == "Usd"`, and is refused in one that declares none, as the statements of that catalog do not name the column.

## References

A dimension of a register and a requisite of an element can be a reference to an element of a catalog, and a requisite of a document can be one to an element of a catalog or to a document of a document kind: [Documents](Documents#references-to-a-document). Its type is `Ref<TElement>`, with the element class of the catalog or the document class of the document kind: as the type of an attribute in 1C:Enterprise is the reference to a catalog, the type here says which table a field names, and the library reads it when the store is built. The column is a `uuid`, the id of the element or of the document, and no index stands on it. A resource cannot be a reference, since a resource is summed. The parent and the owner of an element are not references: the library always checks them, and no setting turns that off.

```csharp
using Infobase;
using Infobase.Catalogs;
using Infobase.Registers;

// Discounts per nomenclature, for a day: a dimension which is a reference, and a nullable requisite which is one.
[InformationRegister("discounts", Periodicity = RegisterPeriodicity.Day)]
public sealed class Discount : InformationRecord
{
    [Dimension] public Ref<Nomenclature> Nomenclature { get; set; }
    [Resource] public decimal Percent { get; set; }
    [Requisite] public Ref<Currency>? Currency { get; set; }
}

// A deal of a partner in a currency: requisites which are references.
[Catalog("deals", CodeLength = 5)]
public sealed class Deal : CatalogElement
{
    [Requisite] public Ref<Partner> Partner { get; set; }
    [Requisite] public Ref<Currency>? Currency { get; set; }
}

// Goods on hand per partner: an accumulation register whose dimension is a reference.
[AccumulationRegister("partner_stock", TotalsPeriodicity = RegisterPeriodicity.Day)]
public sealed class PartnerStockMovement : AccumulationRecord
{
    [Dimension] public Ref<Partner> Partner { get; set; }
    [Resource] public decimal Quantity { get; set; }
}
```

The catalog or the document kind a reference names has to be in the store, by `Catalog<T>()`, `Document<T>()` or a `From`. A store whose reference names a class that is neither in it is not built: "The reference of the dimension 'Nomenclature' of the register 'discounts' is to '…', which is not a catalog of this store. Add it with Catalog<T>() or CatalogFrom()." A class which inherits `Document` has the sentence of its own: "is to '…', which is not a document kind of this store. Add it with Document<T>() or DocumentFrom()."

**The value.** `Ref<TElement>` holds the id and nothing else. It comes from a `Guid` and from an element, and two references are equal when their ids are:

```csharp
var partner = new Partner { Code = "000000001", Description = "Acme" };
await session.InsertAsync(partner);
var dollar = await session.GetPredefinedAsync<Currency>(nameof(Currency.Usd));

var deal = new Deal { Code = "00001", Description = "Big", Partner = partner, Currency = dollar };
// deal.Partner holds partner.Id, and deal.Currency holds dollar.Id.
await session.InsertAsync(deal);

await session.WriteAsync(new RegisterSet<Discount> { Records = { new Discount { Period = day, Nomenclature = lens, Percent = 10m } } });
// The record is stored with lens.Id, and it comes back as a Ref<Nomenclature> which holds that id.
```

`Ref<Partner>.Empty` is the empty reference, which a `Guid.Empty` gives too, and the conversion of an element which is null. The empty reference and a NULL name no element: they pass the check, and nothing refers through them.

**The check on a write.** The check is a setting of the store, and it is off by default. With it off a reference is a `Guid` to the library: no statement changes, and a write stores any id.

```csharp
await using var store = new InfobaseStore(options => options
    .WithConnectionString(connectionString)
    .WithReferenceChecks()
    .Register<Discount>()
    .Register<PartnerStockMovement>()
    .Catalog<Nomenclature>()
    .Catalog<Partner>()
    .Catalog<Currency>()
    .Catalog<Deal>());
```

With the check on, a write is refused when a reference names an element or a document that is not stored:

- **A record set** is refused before anything is written, with `InvalidOperationException`, so the records the write would replace and the totals of the register stay as they were, in the transaction of the application too: "Nothing was written to the register 'discounts': the dimension 'Nomenclature' of its records names the element '…' of the catalog 'nomenclature', which is not stored." Several elements are named in one sentence, in order, and past the tenth the sentence counts the rest. Every field of the set which is a reference is read in one statement, with the ids the records hold:

```sql
SELECT DISTINCT "source"."id"
FROM unnest(@p0) AS "source" ("id")
WHERE NOT EXISTS (SELECT 1 FROM "cat"."nomenclature" "stored" WHERE "stored"."id" = "source"."id")
```

  A field whose references are all empty or NULL reads nothing.
- **An element** is refused by its insert and by its update, as by a missing parent: the statement answers no row, the database is asked which check failed, and the session throws `InvalidOperationException`: "The requisite 'Partner' of the element '…' names the element '…' of the catalog 'partners', which is not stored." The check stands in the statement next to those of the parent and the owner:

```sql
INSERT INTO "cat"."deals" ("id", "code", "description", "deletion_mark", "partner", "currency")
SELECT @p0, @p1, @p2, false, @p3, @p4
WHERE (@p3::uuid = '00000000-0000-0000-0000-000000000000'::uuid OR EXISTS (SELECT 1 FROM "cat"."partners" WHERE "id" = @p3::uuid))
  AND (@p4::uuid IS NULL OR @p4::uuid = '00000000-0000-0000-0000-000000000000'::uuid OR EXISTS (SELECT 1 FROM "cat"."currencies" WHERE "id" = @p4::uuid))
RETURNING ("xmin"::text)::bigint
```

  A parameter is cast to an id because a parameter whose value is NULL has no type of its own for PostgreSQL.
- **A set of elements** carries the check of every reference in its `"ok"`, as it carries the checks of the parent: the set is refused as a whole, the transaction of the caller stays usable, and `CatalogWriteException` names the elements with the same sentence.
- **The elements of a set do not refer to one another**: a reference to an element of the same set is refused, as a parent of the set is.
- **A predefined element** is written by the statement of a set, and its references are checked there too: [what goes first](#predefined-elements).

**What refers to an element.** `UsedByAsync<TElement>(id)` answers what refers to an element: an `ElementUse` for every field of a register and of a catalog which is a reference to that catalog and holds the id, with how many records or elements. It answers with the check on or off. The same reader answers what refers to a document, the records the document is the recorder of among them: [Documents](Documents#references-to-a-document).

```csharp
var uses = await session.UsedByAsync<Partner>(partner.Id);
// With two movements and two deals of the partner:
// { IsRegister = true,  Name = "partner_stock", Field = "Partner", Count = 2 },
// { IsRegister = false, Name = "deals",        Field = "Partner", Count = 2 }
```

```sql
SELECT "use"."is_register", "use"."name", "use"."field", "use"."count"
FROM (
    SELECT true AS "is_register", 'partner_stock' AS "name", 'Partner' AS "field", count(*) AS "count"
    FROM "reg"."partner_stock" "stored" WHERE "stored"."partner" = @p0
    UNION ALL
    SELECT false AS "is_register", 'deals' AS "name", 'Partner' AS "field", count(*) AS "count"
    FROM "cat"."deals" "stored" WHERE "stored"."partner" = @p0
) AS "use"
WHERE @p0 <> '00000000-0000-0000-0000-000000000000'::uuid AND "use"."count" > 0
ORDER BY "use"."name", "use"."is_register", "use"."field"
```

- `Name` is the name of the register or of the catalog as its attribute gives it, `Field` the name of the property, and `Count` the number of rows which hold the id. The uses come in the order of their names.
- A field which holds no row with the id is left out. The empty reference is referred to by nothing: the list is empty.
- In a store that keeps tenants the policy of every table leaves the rows of other tenants out: a tenant finds what refers to the element in its own rows alone.
- No index stands on a requisite, on the description or on a column which holds a reference: an application makes its own where a condition reads often. The statement reads every table which has the reference, as a condition over one is a plain scan.

**A delete.** `DeleteAsync` does not look at what refers to an element, as a delete from code does not in 1C:Enterprise: the references to a deleted element stay, and `UsedByAsync` still answers them. Where the application wants a delete to be refused, it asks `UsedByAsync` first. A delete of a document takes its movements along instead: [Documents](Documents#the-deletion-mark-and-deleting).

**A condition over a reference** compares it with a `Guid`, with an element or with a reference, and it becomes the SQL of a condition over a `Guid`: [Conditions](Conditions#references).

## What is not here

No tabular sections and no fixed length, one owner at most, and a code is a string: there is no numeric code, and an application that gives a number by hand writes it in all the digits. The predefined elements are written where they are absent and never updated from their declaration, they have one description and no synonym in several languages, and a declaration removed from the class leaves its row: [predefined elements](#predefined-elements). The autonumbering numbers on an insert alone: an update never gives a code, and there is no postfix and no numbering by period. The elements of a set do not refer to one another: a group is written before what goes under it. One element is moved per call: no call moves a set of elements to one parent, and `UpdateManyAsync` moves a set whose elements were read. A page is asked by an offset and a limit alone: neither a reader nor a query goes on from the last element read, and no reader counts the rows, which a query does. No pessimistic lock of an element: the version is checked by a write alone, and an application that needs a lock holds a transaction with `SELECT … FOR UPDATE`. No requisite belongs to one type of element alone: every requisite belongs to every element, and an element that has no use for one leaves it empty. A reference is checked on a write alone, and where the store is told to: no index stands on a requisite, on the description or on the column of a reference, a delete does not look at what refers to an element, a property of the type `Guid` is never checked, and the write of the predefined elements orders the catalogs by their owners alone. A reference names one catalog or one document kind: there is no composite type which names one of several, as 1C:Enterprise has, and an application gives a requisite to each. The serialization of a reference is the application's. The rest is in [Differences from 1C](https://github.com/GonzoSpire/infobase#differences-from-1c) in the README.
