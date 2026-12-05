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

// Units of goods: owned by the nomenclature, with a code of 5 characters unique within the owner.
[Catalog("units", Owner = typeof(Nomenclature), CodeLength = 5, CodeSeries = CodeSeries.WithinOwner)]
public sealed class Unit : CatalogElement
{
    [Requisite] public decimal Factor { get; set; }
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

A catalog without a code has the series `None`: there is nothing to be unique.

## The standard attributes

Every element has them, and which a catalog stores follows from its settings. A standard attribute the catalog does not store is left out of a write, as `Period` of a record of a register without periodicity: it is reset on the object before the statement.

| Property | Column | Stored when |
|---|---|---|
| `Id` | `id` | always: the primary key |
| `Code` | `code`, `varchar(CodeLength)` | `CodeLength` is not zero |
| `Description` | `description`, `varchar(DescriptionLength)` | `DescriptionLength` is not zero |
| `Parent` | `parent` | the catalog is hierarchical |
| `IsGroup` | `is_group` | `Hierarchy` is `GroupsAndElements` |
| `Owner` | `owner` | the catalog has an owner |
| `DeletionMark` | `deletion_mark` | always |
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
- Its name matches `^[a-z][a-z0-9_]{0,52}$`: up to 53 characters. It names the table `cat.<name>`, its constraint `pk_<name>` and its indexes `ix_<name>_parent`, `ix_<name>_owner` and `ux_<name>_code`, and PostgreSQL cuts an identifier at 63 bytes.
- A requisite is a public instance property with a public getter and setter, marked `[Requisite]`. `ColumnName` replaces the snake_case form of its name; `SqlType` replaces the PostgreSQL type derived from the property. The types are those of [a field of a record](Registers#the-fields), an enumeration among them.
- The column of a requisite is neither a standard column nor `path`, `visited` or `trail`: the reader of a hierarchy selects every column of the catalog into a recursive query and gives these names to columns of its own, and PostgreSQL refuses two columns of one name there.
- The owner named by `Owner` is a catalog of the store. A catalog is not owned in a circle.
- A catalog and a register may share a name: they live in two schemas. Two catalogs may not.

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

A requisite:

- is not a public property with a public getter and setter: "public getter and setter".
- maps to `id`, `code`, `description`, `parent`, `is_group`, `owner`, `deletion_mark` or `version`: "which every catalog table uses for its own columns". The column is refused stored by the catalog or not.
- maps to `path`, `visited` or `trail`: "which the reader of a hierarchy of the library gives to a column of its own query". The snake_case form of a property is enough to hit the first, as with a requisite called `Path`.
- repeats the column of another: "more than one field with the column".
- is marked `[Dimension]` or `[Resource]`: `NotSupportedException`, "a field of an element is a requisite".
- carries two field attributes: "is marked with 2 field attributes: a property is one field".
- has a type outside the supported ones: `NotSupportedException`.

The model:

- the same element class twice: "is registered more than once". The same name twice: "is used by more than one element class".
- an owner that is not a catalog of the store: "is not a catalog of this store".
- an owner that is owned in a circle: "in a circle".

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

await session.SetDeletionMarkAsync<Nomenclature>(lenses.Id);
await session.SetDeletionMarkAsync<Nomenclature>(lenses.Id, mark: false);

await session.DeleteAsync<Nomenclature>(lens.Id);
await session.DeleteAsync<Nomenclature>(lenses.Id);
```

- `InsertAsync` inserts an element. An element without an id gets one before the statement, and it is set on the object, so the application can refer to it right away. An element is never inserted marked: `DeletionMark` is set to false. The version of the new row is set on the object after the statement.
- `UpdateAsync` writes a stored element: its code, its description, its parent, its owner and its requisites. Its kind and its deletion mark stay. An element that is not stored is refused, and so is one without an id, and one without a version, which was not read. Nothing is written when the stored row is of another version. The version of the written row is set on the object after the statement.
- `DeleteAsync(id, version = 0)` deletes an element, or a group with nothing under it. A version other than zero makes it refuse an element of another version.
- `SetDeletionMarkAsync(id, mark = true, version = 0)` sets or clears the mark, and checks the version the same way when one is given.

### What is refused before the database is touched

`InvalidOperationException`, and nothing reaches the database:

- a catalog with a code and an element whose code is empty or longer than `CodeLength`: "the code of the element '…' is empty", "has at most 11". A group may have no code: an empty one is left out of the write, as the code of a catalog without one. A code too long is refused for a group too.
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

### Deleting

- In a hierarchy, an element with elements or groups under it is not deleted: "has elements or groups under it and cannot be deleted". One with nothing under it is, an empty group too. A marked element is deleted like any other.
- An owner takes the elements of its owned catalogs with it, and of those they own: a nomenclature takes its units, and a unit takes its packages. They go first, the deepest catalog first, then the owner.
- An element that is not stored is refused: "is not stored", and one that is no longer of the version given: "was changed by another session since it was read".
- What refers to the element elsewhere is not looked at: a dimension of a register or a requisite of another element is a `Guid`, and it stays as it was.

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

### The elements of a set do not refer to one another

The parent of an element of a set is stored before the set is written, on an insert and on an update: a group and the elements under it are two calls. A file is loaded by one call per level of its hierarchy, as the id of each group is set on its object by the call that writes it.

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

## Reading

| Reader | What it answers |
|---|---|
| `GetAsync(id)` | The element with the id, or null |
| `FindByCodeAsync(code, owner?, parent?)` | The first element with the code, in the order of the catalog, or null |
| `FindByDescriptionAsync(description)` | The first element with the description, or null: a description is not checked for uniqueness |
| `SelectAsync(condition, offset, limit)` | Every element that matches a condition, as [Conditions](Conditions) translates one; [a page](#pages) of them when an offset or a limit is given |
| `SelectByParentAsync(parent?, condition?, offset, limit)` | The elements and groups directly under a parent that match the condition; without a parent, those of the root. A page of them when an offset or a limit is given |
| `SelectByOwnerAsync(owner, condition?, offset, limit)` | The elements and groups of one owner that match the condition. A page of them when an offset or a limit is given |
| `SelectInHierarchyAsync(parent?, condition?, offset, limit)` | Everything under a parent, on every level and without the parent itself, that matches the condition; without a parent, everything in the catalog. A page of them when an offset or a limit is given |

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
- No reader counts the rows. A last page is one with fewer rows than its limit; to know whether another page follows, ask for one row more than is shown. A page from past the last row is empty, and so is one with a limit of zero.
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
    "article" text,
    "default_unit" uuid,
    "service" boolean,
    CONSTRAINT "pk_nomenclature" PRIMARY KEY ("id")
);
CREATE INDEX IF NOT EXISTS "ix_nomenclature_parent" ON "cat"."nomenclature" ("parent");
CREATE UNIQUE INDEX IF NOT EXISTS "ux_nomenclature_code" ON "cat"."nomenclature" ("code") NULLS NOT DISTINCT WHERE "code" IS NOT NULL;
```

No column stores the version of an element: the readers answer the system column `xmin` of the row.

## Conditions over elements

A condition of a catalog is a typed lambda over the element, translated as a condition of a register is: [Conditions](Conditions). The standard attributes the catalog stores and the requisites are its fields; one the catalog does not store is refused: "'Code' is not a stored field of the catalog 'countries' and cannot be used in its condition." `Version` is not a field either: it is no column of the table.

## What is not here

No predefined elements, no tabular sections, no autonumbering of codes, no numeric code and no fixed length, one owner at most. The elements of a set do not refer to one another: a group is written before what goes under it. A page is asked by an offset and a limit alone: the readers do not go on from the last element read, and none of them counts the rows. No pessimistic lock of an element: the version is checked by a write alone, and an application that needs a lock holds a transaction with `SELECT … FOR UPDATE`. No requisite belongs to one type of element alone: every requisite belongs to every element, and an element that has no use for one leaves it empty. The rest is in [Differences from 1C](https://github.com/GonzoSpire/infobase#differences-from-1c) in the README.
