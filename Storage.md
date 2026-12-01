# Storage

## The schema

Everything the library creates is in the schema `reg`, one table per register, and one more for the totals of a register that keeps them. The name of the register is the name of its table.

A table has the standard columns of its kind, then the fields by kind: the dimensions, the resources, the requisites. A column is named after the snake_case form of its property, and every identifier is quoted.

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

## Names

- `Naming.SnakeCase` gives the name of a column from the name of a property: `PriceType` becomes `price_type`, `NomenclatureID` becomes `nomenclature_id`, `XMLParser` becomes `xml_parser`. `ColumnName` on the field attribute replaces it.
- The name of a register matches `^[a-z][a-z0-9_]{0,58}$`: it names the table and its constraint `pk_<name>`.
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

A nullable property has the same type as its property. `SqlType` on the field attribute replaces the type derived from the property.

## NULL

`NOT NULL` stands on the key columns only: the standard columns, and the dimensions of a register with independent write mode. Every other column is nullable, whatever the nullability of its property.

A dimension of a register subordinate to a recorder that keeps no totals can hold NULL: a write does not check the record, and the virtual tables group NULL as one value.

A write refuses a record with a null in a dimension before the database is touched, in two cases: a register with independent write mode, whose dimensions are key columns; and a register that keeps totals, where a combination with a NULL dimension has no row. Such a register refuses a dimension of a nullable type outright.

## Creating the schema

- `await store.EnsureCreatedAsync()` creates the schema and the tables where they do not exist yet: it runs `CreateScript()` in a transaction.
- `store.Sql.CreateScript()` answers the script. Give it to the tool that manages the migrations of the application.
- Everything in the script is `IF NOT EXISTS`: it is safe to run again, and it never alters a table that exists.

There are no migrations. A change of a record class does not change its table: a new field needs an `ALTER TABLE` of the application.

## Values

Every value of the application is a parameter: `@p0`, `@p1` and so on, in the order of their creation. The only literals in the SQL are the constants of the library itself, like `"movement" = 1`.

| A value | Goes to PostgreSQL as |
|---|---|
| A `DateTimeOffset` | UTC: the column is a `timestamptz` |
| A `DateTime` | UTC too: `Unspecified` is read as UTC, `Local` is converted |
| An enumeration | Its underlying integer |
| `null` | `DBNull` |
