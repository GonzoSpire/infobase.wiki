# Storage

## The schema

Everything the library creates is in the schema `reg`, one table per register, and one more for the totals of a register that keeps them; in the schema `cat`, one table per catalog; and in the schema `doc`, one table per document kind. The name of the register, the catalog or the document kind is the name of its table.

A table has the standard columns of its kind, then the fields by kind: the dimensions, the resources, the requisites. A column is named after the snake_case form of its property, and every identifier is quoted.

In a store that keeps tenants, every table starts with the column `tenant_id`, and so does every key and index: [Tenants](Tenants).

For three of the registers of [Registers](Registers), an independent information register, a register without periodicity and a balance register, `store.Sql.CreateScript()` answers:

```sql
CREATE SCHEMA IF NOT EXISTS "reg";
CREATE TABLE IF NOT EXISTS "reg"."prices" (
    "period" timestamptz NOT NULL,
    "nomenclature" uuid NOT NULL,
    "price_type" uuid NOT NULL,
    "value" numeric,
    "note" text,
    CONSTRAINT "pk_prices" PRIMARY KEY ("period", "nomenclature", "price_type")
);
CREATE INDEX IF NOT EXISTS "ix_prices_dims" ON "reg"."prices" ("nomenclature", "price_type", "period");
CREATE TABLE IF NOT EXISTS "reg"."settings" (
    "key" text NOT NULL,
    "value" text,
    CONSTRAINT "pk_settings" PRIMARY KEY ("key")
);
CREATE TABLE IF NOT EXISTS "reg"."stock" (
    "period" timestamptz NOT NULL,
    "recorder" uuid NOT NULL,
    "line_number" integer NOT NULL,
    "movement" smallint NOT NULL,
    "warehouse" uuid,
    "nomenclature" uuid,
    "quantity" numeric,
    "amount" numeric,
    CONSTRAINT "pk_stock" PRIMARY KEY ("recorder", "line_number")
);
CREATE INDEX IF NOT EXISTS "ix_stock_dims" ON "reg"."stock" ("warehouse", "nomenclature", "period");
```

## Totals tables

A balance register with `TotalsPeriodicity` gets a second table, named after the first with `_totals`, and an index on the period of its own table. For `monthly_stock` of [Totals](Totals):

```sql
CREATE TABLE IF NOT EXISTS "reg"."monthly_stock_totals" (
    "period" timestamptz NOT NULL,
    "warehouse" uuid NOT NULL,
    "nomenclature" uuid NOT NULL,
    "quantity" numeric NOT NULL,
    "amount" numeric NOT NULL,
    CONSTRAINT "pk_monthly_stock_totals" PRIMARY KEY ("period", "warehouse", "nomenclature")
);
CREATE INDEX IF NOT EXISTS "ix_monthly_stock_period" ON "reg"."monthly_stock" ("period");
```

- A row is the balance of one combination of dimensions at the start of one interval. `period` is that start.
- Every column is `NOT NULL`, the dimensions and the resources included: a combination with a NULL dimension has no row, and a balance is never NULL.
- The index on the period serves the movements of one interval, which every balance from the totals reads.

## Catalog tables

The catalogs are in the schema `cat`, one table per catalog, with the standard columns the catalog has, then the requisites. For `nomenclature`, `units`, `countries` and `currencies` of [Catalogs](Catalogs), `store.Sql.CreateScript()` answers, after the registers:

```sql
CREATE SCHEMA IF NOT EXISTS "cat";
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
CREATE TABLE IF NOT EXISTS "cat"."units" (
    "id" uuid NOT NULL,
    "code" varchar(5),
    "description" varchar(150),
    "owner" uuid,
    "deletion_mark" boolean NOT NULL,
    "predefined" text,
    "factor" numeric,
    CONSTRAINT "pk_units" PRIMARY KEY ("id")
);
CREATE INDEX IF NOT EXISTS "ix_units_owner" ON "cat"."units" ("owner");
CREATE UNIQUE INDEX IF NOT EXISTS "ux_units_code" ON "cat"."units" ("owner", "code") NULLS NOT DISTINCT;
CREATE TABLE IF NOT EXISTS "cat"."countries" (
    "id" uuid NOT NULL,
    "description" varchar(150),
    "deletion_mark" boolean NOT NULL,
    "predefined" text,
    CONSTRAINT "pk_countries" PRIMARY KEY ("id")
);
CREATE TABLE IF NOT EXISTS "cat"."currencies" (
    "id" uuid NOT NULL,
    "code" varchar(3),
    "description" varchar(150),
    "deletion_mark" boolean NOT NULL,
    "predefined" text,
    CONSTRAINT "pk_currencies" PRIMARY KEY ("id")
);
CREATE UNIQUE INDEX IF NOT EXISTS "ux_currencies_code" ON "cat"."currencies" ("code") NULLS NOT DISTINCT;
CREATE UNIQUE INDEX IF NOT EXISTS "ux_currencies_predef" ON "cat"."currencies" ("predefined") WHERE "predefined" IS NOT NULL;
```

- `code` and `description` are a `varchar` of the length the catalog names in `CodeLength` and `DescriptionLength`; the column is absent when the length is zero.
- `parent` stands on a hierarchical catalog, `is_group` on one with the hierarchy of groups and elements, `owner` on an owned one.
- A hierarchical catalog gets `ix_<name>_parent` on `parent`, an owned one `ix_<name>_owner` on `owner`.
- A catalog with a code and a series gets the unique index `ux_<name>_code`: on `code` alone, on `(owner, code)` or on `(parent, code)`, always with `NULLS NOT DISTINCT`. A NULL is no value to a unique index unless told so, and the elements of the root of a hierarchy have no parent and share one series. In a store that keeps tenants the tenant comes in front: `(tenant_id, code)`, `(tenant_id, owner, code)` or `(tenant_id, parent, code)`.
- In a catalog with groups the index takes the rows with a code alone, `WHERE "code" IS NOT NULL`. A group may have no code, and two groups without one would meet on the index otherwise. In the other catalogs the library refuses an empty code before the database, so no row is without one. An index that exists is not altered, as the script creates what is absent alone: on a store made before a group could have no code the index stays whole, and a second group without a code there is refused by it as a duplicate. The partial index is for a new store, as [tenants](Tenants) are.
- `predefined` stands on every table of a catalog: the name of a [predefined element](Catalogs#predefined-elements), or NULL for every other row. A catalog that declares predefined elements gets the unique index `ux_<name>_predef` on the rows that have a name, with the tenant in front in a store that keeps them; a catalog that declares none gets no index, and its statements do not name the column. The script adds nothing to a table that exists: a catalog that gets predefined elements on a table made before the column is refused by `EnsureCreatedAsync`, `column "predefined" does not exist`, until the application adds it with `ALTER TABLE "cat"."<name>" ADD COLUMN "predefined" text;`. The index comes with the next run.
- No column stores the version of an element. Every reader answers the system column `xmin` of the row as `("xmin"::text)::bigint`, an insert and an update answer it with `RETURNING`, and an update writes only while the row is of the version the element carries: [Catalogs](Catalogs#the-version-of-an-element).
- A requisite which is a [reference](Catalogs#references) is a `uuid` column, as a `Guid` is, with no index. A dimension of a register which is a reference is the same, and no index comes for it either: `ix_<name>_dims` stands on a periodic register with dimensions whatever their types. No index stands on a requisite or on `description` in any catalog, and none on a requisite of a register: an application makes its own where a condition reads often.
- There are no foreign keys. The parent and the owner of an element are checked by the library, inside its own statements, and a reference is checked there where the store is told to check them.

## Document tables

The document kinds are in the schema `doc`, one table per document kind, with the standard columns the kind has, then the requisites. For `document_receipts`, `document_payments` and `document_adjustments` of [Documents](Documents), `store.Sql.CreateScript()` answers, after the registers and the catalogs:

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
- `number_period` stands on the table of a kind whose numbers are unique within the day, the month, the quarter or the year of the date alone: the start of that period of the number of a document, as an instant. It is cut by PostgreSQL in the zone of the store, by the same expression the write, the search by number, the lock of the series and the read of the greatest number carry: [Documents](Documents#numbers-and-their-periods). As a plain date it would be read through the time zone of the session.
- The index `ux_<name>_number` is unique on `(number_period, number)` where the numbers are unique within a period, and on `(number)` where they are unique across the whole kind.
- The index `ix_<name>_date` stands on `(date, id)`: the order of a document kind is by date, then by id, and the index carries that whole order.
- No column stores the version of a document: the readers answer the system column `xmin` of the row, as for an element. Nor stands anything for the numbering: the next number is read from the numbers stored, under a lock of the series, as the autonumbering of a catalog reads the next code. A requisite which is a reference is a `uuid`, with no index, as in a catalog.
- There are no foreign keys. Where the store checks references, a requisite of a document which is one is checked inside the statements of the library, as in a catalog; the recorder of a register is checked for the kinds its register declares, and nothing else stands for it.

## Names

- `Naming.SnakeCase` gives the name of a column from the name of a property: `PriceType` becomes `price_type`, `NomenclatureID` becomes `nomenclature_id`, `XMLParser` becomes `xml_parser`. `ColumnName` on the field attribute replaces it. A standard column is refused as a name, and in a catalog so are `path`, `visited` and `trail`, which the reader of a hierarchy gives to columns of its own query.
- The name of a register matches `^[a-z][a-z0-9_]{0,58}$`: it names the table and its constraint `pk_<name>`.
- The name of a catalog matches `^[a-z][a-z0-9_]{0,52}$`: up to 53 characters, so that `ux_<name>_predef` fits in the 63 bytes PostgreSQL gives an identifier. A longer one is refused when the store is built.
- The name of a document kind matches `^[a-z][a-z0-9_]{0,52}$`: up to 53 characters, so that `ux_<name>_number` fits. A longer one is refused when the store is built.
- A periodic register with dimensions gets the index `ix_<name>_dims` on the dimensions and the period. Without a period the primary key already covers the dimensions.

PostgreSQL gives an identifier 63 bytes, and every name the library derives from the name of a register has to fit in them. The table and `pk_<name>` fit any allowed name. The index `ix_<name>_dims` fits a name of 55 characters: a periodic register with dimensions should keep its name that short. A name of 56 to 59 characters is accepted too, and the server then cuts the suffix off the name of the index, with a notice: the index is called `ix_<name>_dim`, `_di`, `_d` or `ix_<name>_`. The name of the register always fits inside, so the index keeps a name of its own. A register that keeps totals has a name of at most 50 characters, so that `pk_<name>_totals` and `ix_<name>_period` fit; a longer one is refused. The totals table `<name>_totals` cannot have the name of another register: the store is not built.

## Column types

| C# | PostgreSQL |
|---|---|
| `Guid` | `uuid` |
| `string` | `text` |
| `bool` | `boolean` |
| `short` | `smallint` |
| `int` | `integer` |
| `long` | `bigint` |
| `float` | `real` |
| `double` | `double precision` |
| `decimal` | `numeric`, without precision or scale |
| `DateTimeOffset`, `DateTime` | `timestamptz` |
| `DateOnly` | `date` |
| An enumeration over `short`, `int` or `long` | `smallint`, `integer` or `bigint`: its underlying integer |
| `Ref<TElement>`, a reference to an element of a catalog or to a document of a document kind | `uuid`: the id of the element or of the document |

A nullable property has the same type as its property. `SqlType` on the field attribute replaces the type derived from the property. An enumeration is stored as its underlying integer, so it has to be over a `short`, an `int` or a `long`; one over another type is refused, as [the rules of a field](Registers#the-rules) say. A reference is stored as the id it holds, and the catalog or the document kind it names has to be in the store: [references](Catalogs#references).

The columns of a table of a document kind are the standard ones the kind stores and the requisites, with the types the [document tables](#document-tables) show.

## NULL

`NOT NULL` stands on the key columns only: the standard columns, and the dimensions of a register with independent write mode. Every other column is nullable, whatever the nullability of its property.

A dimension of a register subordinate to a recorder that keeps no totals can hold NULL: a write does not check the record, and the virtual tables group NULL as one value.

A write refuses a record with a null in a dimension before the database is touched, in two cases: a register with independent write mode, whose dimensions are key columns; and a register that keeps totals, where a combination with a NULL dimension has no row. Such a register refuses a dimension of a nullable type outright.

In a table of a catalog, `NOT NULL` stands on `id`, `is_group` and `deletion_mark` alone. The columns `code`, `parent` and `owner` are nullable, and the library is what refuses an empty code of an element, a missing parent and a missing owner: in its own statements, before anything is written. A group may have no code. Where the store checks them, the library refuses a reference to an element which is not stored the same way, and lets a NULL and the empty reference through: [references](Catalogs#references).

In a table of a document kind `NOT NULL` stands on every standard column: `id`, `number` and `number_period` where the kind stores them, and `date`, `posted` and `deletion_mark` always. The library refuses a document without a date before the database is touched, it alone sets the two flags, and a document of a kind with numbers is never stored without a number. The requisites are nullable, as in a catalog.

In a store that keeps tenants the column `tenant_id` is `NOT NULL` in every table.

## Creating the schema

- `await store.EnsureCreatedAsync()` creates the schemas and the tables where they do not exist yet: it runs `CreateScript()` in a transaction. In a store that keeps no tenants it then writes the [predefined elements](Catalogs#predefined-elements) that are absent, as `session.WritePredefinedAsync()` does.
- `store.Sql.CreateScript()` answers the script: the part of the registers always, the part of the catalogs when the model has one, the part of the document kinds when it has one of those. Give it to the tool that manages the migrations of the application.
- Everything in the script is `IF NOT EXISTS`: it is safe to run again, and it never alters a table that exists.
- In a store that keeps tenants the script also enables and forces the row-level security of every table and creates its policy, under a guard that keeps the script safe to run again: [Tenants](Tenants#the-row-level-security).

There are no migrations. A change of a record class does not change its table: a new field needs an `ALTER TABLE` of the application.

## Values

Every value of the application is a parameter: `@p0`, `@p1` and so on, in the order of their creation. The only literals in the SQL are the constants of the library itself, like `"movement" = 1`, and the names of the registers and of the catalogs in the statement which reads what refers to an element. The empty reference of a check is a literal of the library too, `'00000000-0000-0000-0000-000000000000'::uuid`. The tenant of a new row is the one value that is neither: the server evaluates it.

| A value | Goes to PostgreSQL as |
|---|---|
| A `DateTimeOffset` | UTC: the column is a `timestamptz` |
| A `DateTime` | UTC too: `Unspecified` is read as UTC, `Local` is converted |
| An enumeration | Its underlying integer |
| A reference | Its id, a `uuid` |
| `null` | `DBNull` |
| The tenant of a new row | Not a parameter: `NULLIF(current_setting('infobase.tenant_id', true), '')::uuid`, evaluated by the server in the transaction |
