# Tenants

A store can keep tenants: the rows of one customer of the application are never seen or changed on behalf of another, and PostgreSQL itself enforces it. A defect of the code of the application cannot return a row of another tenant: the database shows none.

Nothing of it exists until the store is told to keep tenants. A store that keeps none is what it was, and every other page of this wiki is as it says.

```csharp
await using var store = new InfobaseStore(options => options
    .WithConnectionString(connectionString)
    .WithTenancy()                                  // the column tenant_id and the setting infobase.tenant_id
    .Register<Price>()
    .Catalog<Nomenclature>());

await store.EnsureCreatedAsync();

// The application sets the tenant inside its transaction, before it reads or writes.
await using var connection = new NpgsqlConnection(connectionString);
await connection.OpenAsync();
await using var transaction = await connection.BeginTransactionAsync();
await using (var set = new NpgsqlCommand("SELECT set_config('infobase.tenant_id', $1, true)", connection, transaction))
{
    set.Parameters.AddWithValue(tenantId.ToString());
    await set.ExecuteNonQueryAsync();
}

// The session rides the connection and the transaction of the application.
await using var session = await store.OpenSessionAsync(connection, transaction);
var prices = await session.SliceLastAsync<Price>(date);
await session.WriteAsync(receiptStock);
await transaction.CommitAsync();
```

## Turning it on

`WithTenancy` is a setting of the store, like the time zone.

| Parameter | Meaning | Default |
|---|---|---|
| `column` | The name of the column of the tenant, in every table. | `tenant_id` |
| `setting` | The name of the setting of the transaction that holds the tenant. | `infobase.tenant_id` |

The names are the application's to choose: `WithTenancy("customer_id", "app.customer_id")`. The column matches `^[a-z][a-z0-9_]{0,62}$` and is not the name of a column a table already has: `period`, `recorder`, `line_number`, `movement`, `id`, `code`, `description`, `parent`, `is_group`, `owner`, `deletion_mark`, `predefined`, `number`, `number_period`, `date`, `posted`; and not `version` either, the name under which the readers of the catalogs answer the version of a row. The setting matches `^[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*)*$`: lowercase letters, digits and underscores, in parts separated by dots.

`store.Tenancy` is the `InfobaseTenancy` of the store, with its `ColumnName` and its `SettingName`, or null when the store keeps no tenants.

### Checks at the build of the store

Rejected with `InvalidOperationException`:

- a column outside the pattern, or one of the columns a table already has: "The column of the tenant '…' must be a lowercase letter".
- a setting outside the pattern: "The setting of the tenant '…'".
- a field that maps to the column of the tenant, by `ColumnName` or by the snake_case form of its name: "maps to the column 'tenant_id', which is the tenant of the store". The tenant is a standard column: no field of a record or of an element is stored in it.

## The column of the tenant

The tenant is the standard column `tenant_id` of every table: every register, every totals table and every catalog. A record and an element have no property for it. It is no dimension: it takes no part in a slice, in a grouping or in a balance, and a condition cannot speak of it.

Every key and index starts with it:

| Table | Primary key |
|---|---|
| An information register with independent write mode, periodic | `tenant_id`, `period`, the dimensions |
| An information register with independent write mode, without periodicity | `tenant_id`, the dimensions |
| A register subordinate to a recorder, an accumulation register too | `tenant_id`, `recorder`, `line_number` |
| The totals table of a register | `tenant_id`, `period`, the dimensions |
| A catalog | `tenant_id`, `id` |
| A document kind | `tenant_id`, `id` |

The unique index of a code series is `ux_<name>_code` on `(tenant_id, code)`, `(tenant_id, owner, code)` or `(tenant_id, parent, code)`, the unique index of the names of the predefined elements is `ux_<name>_predef` on `(tenant_id, predefined)`, and the unique index of the numbers of a document kind is `ux_<name>_number` on `(tenant_id, number_period, number)` or `(tenant_id, number)`. The indexes `ix_<name>_dims`, `ix_<name>_period`, `ix_<name>_parent`, `ix_<name>_owner` and `ix_<name>_date` start with `tenant_id` too, so that a query of one tenant reads one range of every index.

So a code, an id and a recorder are unique within a tenant, and two tenants can hold one key of a register. No primary key guards a global uniqueness any more.

`RegisterDefinition.KeyColumns` starts with `tenant_id`, and its `TenantColumn` is the column. In a store that keeps no tenants the key is as [Registers](Registers#reading-the-model) says, and `TenantColumn` is null.

## The setting of the tenant

PostgreSQL gives the column of a new row its value, and it is the same setting the policy of every table goes by.

```sql
INSERT INTO "reg"."prices" ("tenant_id", "period", "nomenclature", "price_type", "value", "note")
VALUES
    (NULLIF(current_setting('infobase.tenant_id', true), '')::uuid, @p0, @p1, @p2, @p3, @p4)
ON CONFLICT ("tenant_id", "period", "nomenclature", "price_type") DO UPDATE SET "value" = EXCLUDED."value", "note" = EXCLUDED."note"
```

The application sets the setting in its transaction, before it reads or writes. The third argument of `set_config` makes it last for the transaction alone.

```csharp
await using var transaction = await connection.BeginTransactionAsync();
await using (var set = new NpgsqlCommand("SELECT set_config('infobase.tenant_id', $1, true)", connection, transaction))
{
    set.Parameters.AddWithValue(tenantId.ToString());
    await set.ExecuteNonQueryAsync();
}
```

- Set it on the transaction, never on the session. A setting of the session outlives the transaction and reaches the next user of the pooled connection.
- Without the setting nothing is read and nothing is written: the policy shows no row, and the column takes no NULL, so the database refuses the insert.
- The tenant of a statement is that of its transaction. A session carries none, and there is no second source to disagree with the setting.

## A session in a store that keeps tenants

A session works in the transaction of the application, the one where the setting is already set.

| Method | Meaning |
|---|---|
| `OpenSessionAsync()` | Opens a connection of the store for a session. In a store that keeps tenants the session needs a transaction: `BeginTransactionAsync` opens one on `session.Connection`, and the setting is set on the connection after it. |
| `OpenSessionAsync(connection, transaction)` | Opens a session over the connection of the application and its transaction. The session owns neither of them. |

The session over the connection of the application opens nothing and closes nothing:

- It neither opens nor closes the connection. `DisposeAsync` of the session leaves it to the application.
- It opens, commits and rolls back no transaction. `CommitAsync` and `RollbackAsync` throw `InvalidOperationException`, "The transaction is the caller's", and `BeginTransactionAsync` throws "The session already has a transaction".
- A transaction of another connection is refused: "The transaction is open on another connection".

Whatever else runs on that connection and in that transaction sees the same tenant.

Without a transaction every read and every write of the session throws `InvalidOperationException` before the database is touched: "The store keeps tenants and the session has no transaction". Nothing would be read and nothing written there, and the session says so instead of answering an empty list.

The statements of `store.Sql` are public as before. Run on a connection of the application, they follow its setting like the statements of a session.

## The row-level security

`CreateScript` and `EnsureCreated` enable and force the row-level security of every table and create its policy. For `prices`:

```sql
CREATE TABLE IF NOT EXISTS "reg"."prices" (
    "tenant_id" uuid NOT NULL,
    "period" timestamptz NOT NULL,
    "nomenclature" uuid NOT NULL,
    "price_type" uuid NOT NULL,
    "value" numeric,
    "note" text,
    CONSTRAINT "pk_prices" PRIMARY KEY ("tenant_id", "period", "nomenclature", "price_type")
);
CREATE INDEX IF NOT EXISTS "ix_prices_dims" ON "reg"."prices" ("tenant_id", "nomenclature", "price_type", "period");
ALTER TABLE "reg"."prices" ENABLE ROW LEVEL SECURITY;
ALTER TABLE "reg"."prices" FORCE ROW LEVEL SECURITY;
DO $infobase$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM pg_policies WHERE schemaname = 'reg' AND tablename = 'prices' AND policyname = 'tenant') THEN
        CREATE POLICY "tenant" ON "reg"."prices" USING ("tenant_id" = NULLIF(current_setting('infobase.tenant_id', true), '')::uuid);
    END IF;
END
$infobase$;
```

- The policy `tenant` lets a session see and change the rows whose `tenant_id` is the setting of its transaction. `USING` alone serves as the check of a new row too: a row is written only in the transaction of its tenant.
- `FORCE` binds the owner of the table as well. Only a superuser and a role with `BYPASSRLS` see every tenant: run the application under neither, and give the migrations a login of their own.
- `CREATE POLICY` has no `IF NOT EXISTS`. The policy is created when no policy of its name is on the table, so the script is safe to run again, and a policy the application put in its place stays.
- The value of the column and the policy come from one setting, so an insert of the library passes the check by itself.

## Totals

In a store that keeps tenants the totals are those of the tenant of the transaction: the policy leaves the horizon, the intervals and the rows of every other tenant out of what a statement reads. A tenant that never had a movement gets its totals from its first write, as a register does.

`RecalculateTotalsAsync` recalculates the tenant of its transaction. To recalculate every tenant, run it once per tenant, in a transaction of each.

The totals table is locked as a whole, as [Totals](Totals#writing) says: the writes of every tenant share the lock. A recalculation, or the first write of a tenant without totals, pauses the writes of the register in every tenant while it runs.

## Codes given by the library

A catalog with [autonumbering](Catalogs#autonumbering) numbers every tenant apart. The greatest code is read among the rows of the tenant alone, which the policy leaves to the session, so two tenants give one and the same code: `00000000001` in each.

The lock a numbered write takes is that of the series in the tenant: the tenant of the transaction is a part of its key. A tenant does not wait for the numbering of another.

## Documents

A [document](Documents) belongs to the tenant of its transaction, as an element and a record do. The column `tenant_id` stands first on its table, the primary key is `(tenant_id, id)`, the unique index of the numbers is on `(tenant_id, number_period, number)` or `(tenant_id, number)`, and the index of the date starts with the tenant: an id, a number and a date are unique within a tenant, and two tenants can hold one number.

A document kind with numbers numbers every tenant apart, as a catalog with [autonumbering](Catalogs#autonumbering) does: the greatest number is read among the documents of the tenant alone, so two tenants give one and the same number, and the lock of the series is that of the tenant, which the tenant of the transaction is a part of. A number another tenant stored is free here.

A [posting](Documents#posting) runs in the transaction of the tenant, as every read and write of the session does: the document and its movements are written there, and the movements a posting, an unposting, a delete or a mark takes away go from the rows of that tenant alone. `UsedByAsync` answers what refers to a document in the rows of the tenant of the transaction alone, the records it is the recorder of among them.

## Predefined elements

A [predefined element](Catalogs#predefined-elements) is a row of a tenant like any other: the policy keeps the rows of the tenants apart, and no row can be one for all of them. `EnsureCreatedAsync` writes none in a store that keeps tenants, whatever the catalogs declare: its connection holds no tenant. The application writes them in the transaction of a tenant, when it creates the tenant:

```csharp
// In the transaction of the new tenant, its setting set on the connection.
await using var session = await store.OpenSessionAsync(connection, transaction);
await session.WritePredefinedAsync();
```

- Every tenant has the predefined elements of its own, with ids of their own where a declaration gives none, and a tenant created later numbers its codes [apart](#codes-given-by-the-library) too.
- `GetPredefinedAsync(name)` answers the element of the tenant of the transaction, and null until that tenant has written it.
- The lock a write of the predefined elements takes is that of the catalog in the tenant: the tenant is a part of its key, and a tenant does not wait for the predefined write of another.
- Without a transaction `WritePredefinedAsync` and `GetPredefinedAsync` are refused as every other read and write is, before the database is touched.

## References

A [reference](Catalogs#references) is checked among the rows of the tenant of the transaction: the policy leaves the elements of other tenants out, so a reference to an element of another tenant is refused as one to an element that is not stored. `UsedByAsync` answers what refers to an element in the rows of the tenant alone.

## What to watch for

- **Set the setting on the transaction.** `set_config` with `true` makes it last for the transaction alone. A setting of the session outlives it on a pooled connection.
- **A session without a transaction refuses to read and to write.** Open it over the transaction of the application with `OpenSessionAsync(connection, transaction)`, or begin one and set the setting on the connection.
- **The application owns no table and bypasses no policy.** The login of the application is neither the owner of the tables nor a superuser, and has no `BYPASSRLS`; without that, it sees every tenant whatever the policy says.
- **No primary key guards a global uniqueness.** An id, a code and a recorder are unique within a tenant. A `Guid` made by the library or by the application is unique in practice all the same.
- **A tenant is the one boundary.** What a user of a tenant may see and change inside it is the business of the application.

## What is not here

An existing store does not get its tenants: `EnsureCreated` adds nothing to a table that exists, so tenancy is for a new store. One column, a `uuid`: a tenant of another type is not here. No restrictions by user or by role, as the RLS of 1C:Enterprise has: the library keeps tenants apart, and the access inside a tenant is the application's.
