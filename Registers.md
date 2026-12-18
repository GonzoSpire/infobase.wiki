# Registers

A register is one table in the schema `reg` that stores the records of one record class. The class is declared with attributes, and they say what kind of register it is.

There are two kinds, and each comes in two forms:

| | Information, independent | Information, subordinate to a recorder | Accumulation, balance | Accumulation, turnover |
|---|---|---|---|---|
| Attribute | `[InformationRegister]` | `[InformationRegister(WriteMode = RegisterWriteMode.RecorderSubordinate)]` | `[AccumulationRegister]` | `[AccumulationRegister(Kind = AccumulationRegisterKind.Turnover)]` |
| Periodicity | `Periodicity` of the attribute; `NonPeriodic` by default | `Periodicity` of the attribute | always `Second` | always `Second` |
| Standard columns | `period`, when periodic | `period` when periodic, `recorder`, `line_number` | `period`, `recorder`, `line_number`, `movement` | `period`, `recorder`, `line_number` |
| Primary key | the dimensions, with `period` in front when periodic | `recorder`, `line_number` | `recorder`, `line_number` | `recorder`, `line_number` |
| The period of a record comes from | the record | the record | `set.Period`, one for the set | `set.Period`, one for the set |
| Resources and requisites | any | any | at least one resource; no requisite | at least one resource |
| Writing a set | replaces the records with the same key; deletes those matching `Filter` first | replaces every record of the recorder | replaces every record of the recorder | replaces every record of the recorder |
| Virtual tables | `Records`, `SliceLast`, `SliceFirst` (periodic only) | `Records`, `SliceLast`, `SliceFirst` (periodic only) | `Records`, `Balance`, `Turnovers`, `BalanceAndTurnovers` | `Records`, `Turnovers` |
| Totals | none | none | optional: `TotalsPeriodicity` of the attribute | none |

In a store that keeps tenants every table starts with the column `tenant_id`, and every primary key with it: [Tenants](Tenants#the-column-of-the-tenant).

An information register keeps a value per combination of dimensions: a price, a setting, a course. An accumulation register keeps movements written by recorders and sums them. A balance register leaves a balance, because every movement is an income or an expense; a turnover register only adds up.

An information register subordinate to a recorder can have no periodicity, and it has none unless `Periodicity` is set. It then has no `period` column: `RecordsAsync` works, and a slice throws, as for any register without periodicity.

A periodic register with dimensions gets an index on the dimensions and the period. An independent register needs a key, so it has a periodicity or at least one dimension. A balance register that keeps totals gets a second table and an index on its period: [Totals](Totals).

## Declaring a register

A record class has one of the two register attributes and inherits its base class. A field is a property marked as a dimension, a resource or a requisite.

```csharp
using Infobase;
using Infobase.Registers;

// An information register: a price holds for a day, and anyone may write it.
[InformationRegister("prices", Periodicity = RegisterPeriodicity.Day)]
public sealed class Price : InformationRecord
{
    [Dimension] public Guid Nomenclature { get; set; }
    [Dimension] public Guid PriceType { get; set; }
    [Resource] public decimal Value { get; set; }
    [Requisite] public string? Note { get; set; }
}

// A balance register: its movements are written by recorders, and every one has a direction.
[AccumulationRegister("stock")]
public sealed class StockMovement : AccumulationRecord
{
    [Dimension] public Guid Warehouse { get; set; }
    [Dimension] public Guid Nomenclature { get; set; }
    [Resource] public decimal Quantity { get; set; }
    [Resource] public decimal Amount { get; set; }
}

// A turnover register: its records only add up, and it may keep a requisite.
[AccumulationRegister("sales", Kind = AccumulationRegisterKind.Turnover)]
public sealed class Sale : AccumulationRecord
{
    [Dimension] public Guid Warehouse { get; set; }
    [Resource] public decimal Quantity { get; set; }
    [Requisite] public Guid? Order { get; set; }
}
```

The name of a register names its table and its constraints: a lowercase letter, then lowercase letters, digits or underscores, up to 59 characters. A periodic register with dimensions names its index `ix_<name>_dims` too: keep such a name to 55 characters, as PostgreSQL gives an identifier 63 bytes ([Storage](Storage#names)). A register that keeps totals has a limit of 50 characters, in [the rules](#the-rules).

An information register or an accumulation register declares in `Recorders`, on its attribute, the document kinds whose documents write it: `[AccumulationRegister("stock", Recorders = [typeof(Receipt)])]`. The `Recorder` of a record and of a set stays a `Guid`, and a document converts to its id; a register which declares none takes any recorder id, and a register with independent write mode declares none, as [the rules](#the-rules) say. What the register does with its recorders, and how the documents are written into it, is on [Documents](Documents#the-recorders-a-register-declares).

### The standard properties

The base classes carry the properties that every register stores the same way. Which of them a table has depends on the kind of the register.

| Property | Meaning | Stored by |
|---|---|---|
| `Period` | The period of the record. A periodic register is not written without it. | Periodic registers |
| `Recorder` | The recorder that owns the record. | Registers subordinate to a recorder |
| `LineNumber` | The line number of the record in the set of its recorder. Assigned when the set is written. | Registers subordinate to a recorder |
| `Movement` | The direction of the movement: `MovementType.Income` or `MovementType.Expense`. | Balance registers |

### The fields

| Attribute | Role |
|---|---|
| `[Dimension]` | A part of the key of a record. The virtual tables group by all the dimensions. |
| `[Resource]` | The value that balances and turnovers are calculated for. |
| `[Requisite]` | Data of a record that takes no part in calculations. |

Both field attributes take two optional settings:

- `ColumnName` replaces the snake_case form of the property name. See [A custom column name](#a-custom-column-name).
- `SqlType` replaces the PostgreSQL type derived from the property.

A field can be a `Guid`, a `string`, a `bool`, a `short`, an `int`, a `long`, a `float`, a `double`, a `decimal`, a `DateTimeOffset`, a `DateTime` or a `DateOnly`, nullable or not. The PostgreSQL type of each is listed in [Storage](Storage#column-types).

A field can also be of an enumeration type, nullable or not. It is stored as its underlying integer: the enumeration has to be over a `short`, an `int` or a `long`, and its column is a `smallint`, an `integer` or a `bigint`. When a record or an element is read, the member comes back from the integer, and a condition compares the field with a member of the enumeration, as it compares `Movement` with `MovementType.Income`. An enumeration can be a dimension or a requisite; a resource it cannot be, as [the rules](#the-rules) say.

A dimension or a requisite can also be a reference to an element of a catalog. Its type is `Ref<TElement>`, with the element class of a catalog of the store, and its column is a `uuid`, the id of the element. When a record is read, the id comes back as a reference, and a condition compares the field with a `Guid`, with an element or with a reference. A resource cannot be a reference. What a store does with them is in [References](Catalogs#references): it can refuse a write whose reference names no stored element.

The columns of a table go by kind, not by declaration: all the dimensions, then all the resources, then all the requisites. The order of declaration holds inside a group only.

## The rules

The store refuses a record class that cannot be stored in one table. All of it is checked when the store is built, with `Register<T>()` or `RegisterFrom`, and nothing reaches the database. The exception is `InvalidOperationException`; the last column quotes the fragment its message has.

The class:

| Rule | The message says |
|---|---|
| It has exactly one of `[InformationRegister]` and `[AccumulationRegister]`. | "has both" or "has neither" |
| It is a non-abstract class with a public parameterless constructor. | "public parameterless constructor" |
| An information register inherits `InformationRecord` and not `AccumulationRecord`. | "must inherit InformationRecord" |
| An accumulation register inherits `AccumulationRecord`. | "must inherit AccumulationRecord" |
| Its name matches `^[a-z][a-z0-9_]{0,58}$`. | "must start with a lowercase letter" |
| An accumulation register has at least one `[Resource]`. | "at least one [Resource]" |
| A balance register has no `[Requisite]`: only a turnover register stores requisites. | "only a turnover register stores requisites" |
| An independent register has a periodicity or a dimension, so its records have a key. | "have no key" |
| A register with independent write mode declares no `Recorders`: it has no recorder, and no document writes it. | "has Recorders and independent write mode" |
| A register that keeps totals is a balance register. | "only a balance register keeps totals" |
| The intervals of the totals are a day at the shortest: `TotalsPeriodicity` is not `Second`. | "cannot be kept by Second" |
| A register that keeps totals has a name of at most 50 characters: it names a second table and its indexes. | "has more than 50 characters" |

A field:

| Rule | The message says |
|---|---|
| It is a public instance property with a public getter and setter. | "public getter and setter" |
| Its column is not `period`, `recorder`, `line_number` or `movement`: every register table uses them for its own columns. | "which every register table uses" |
| No other field of the class has the same column. | "more than one field with the column" |
| Its type is one of the supported ones; an enumeration is over a `short`, an `int` or a `long`. | `NotSupportedException`: "is not supported for a field of a record or of an element" |
| A resource is not of an enumeration type: a resource is summed, and the values of an enumeration are not amounts to add up. It can be a dimension or a requisite. | "of an enumeration type: a resource is summed" |
| A resource is not of a reference type: a resource is summed, and a reference is not summed. It can be a dimension or a requisite. | "of a reference type: a resource is summed" |
| A dimension of a register that keeps totals is not of a nullable type: the totals are kept per combination of dimensions. | "nullable dimension" |
| A resource of a register that keeps totals adds up: it is a `short`, an `int`, a `long`, a `float`, a `double` or a `decimal`. | "needs numeric resources" |

The model of the store:

| Rule | The message says |
|---|---|
| A record class is registered once. `Register<Price>()` together with a `RegisterFrom` that finds `Price` is twice. | "is registered more than once" |
| A name is used by one record class only. | "is used by more than one record class" |
| Exactly one of a connection string and a data source is set. This check comes before any register is inspected. | "exactly one of a connection string or a data source" |
| The totals table of a register, `<name>_totals`, is not the name of another register. | "is the name of the register" |
| A reference of a field names a catalog of the store or a document kind of it, registered with `Catalog<T>()`, `Document<T>()` or a `From`. | "is not a catalog of this store" or "is not a document kind of this store" |
| A document kind a register declares in `Recorders` is a document kind of the store. | "is not a document kind of this store" |

At run time, an operation that does not fit the register is refused with `InvalidOperationException`:

| The operation | The message says |
|---|---|
| A record class that is not a register of the store. | "is not a register of this store" |
| An operation of another kind: a slice of an accumulation register, turnovers of an information register. | "is a register of kind" |
| A slice of a register without periodicity. | "has no periodicity" |
| `Balance` or `BalanceAndTurnovers` of a turnover register. | "has no balances" |
| `RecalculateTotalsAsync` of a register without totals. | "keeps no totals" |
| A write of a register that keeps totals in a transaction of another isolation level than `ReadCommitted`. Nothing reaches the database. | "isolation level ReadCommitted" |
| A set of an independent register with two records of one key. Nothing is written: the rules of the zone are read first where the register is periodic, which round the period of the key. | "more than one record with the" |
| A write of a record with a null in a dimension of a register with independent write mode, or of one that keeps totals. Nothing reaches the database. | "a dimension of its records cannot be null" |
| A write of a set whose reference names no stored element or document, or whose recorder names no stored document of the kinds its register declares, in a store that checks references. Nothing is written. | "which is not stored" and "names no stored document of the document kinds" |
| A write of a record of a periodic information register left without a period, or of a set of an accumulation register with records and without `Period`. Nothing reaches the database, in every time zone of the store. | "has no period" or "set Period of the set" |
| A write of the set of an information register with a `Period` on the set: every record has its own period. Nothing reaches the database. | "the Period of the set is not looked at" |

## Registering

A register belongs to a store when it is registered in the settings of the store.

```csharp
await using var store = new InfobaseStore(options => options
    .WithConnectionString(connectionString)
    .Register<Price>()
    .Register<StockMovement>()
    .RegisterFrom(typeof(Sale).Assembly));
```

| Method | Meaning |
|---|---|
| `Register<T>()` | Adds the register of a record class. |
| `Register(Type recordType)` | The same, with a type that the application has at run time. |
| `RegisterFrom(Assembly assembly)` | Adds every marked non-abstract class of an assembly, in the order of their full names. |

The store does not connect when it is built: the connection string is first used by `EnsureCreatedAsync` or `OpenSessionAsync`. A data source given with `WithDataSource` stays open when the store is disposed; one built from a connection string closes with the store. `WithTenancy` is a setting of the store too: [Tenants](Tenants). `WithReferenceChecks` is one as well: [References](Catalogs#references).

## Reading the model

`store.Model` is the model of the store: the registers, by record class, and the catalogs, by element class. Its types are in `Infobase.Metadata`; a `RegisterDefinition` and its `RegisterField` are in `Infobase.Registers`, a `CatalogDefinition` and its `CatalogField` in `Infobase.Catalogs`.

```csharp
var register = store.Model.Get<StockMovement>();   // throws when the class is not a register of the store

foreach (var definition in store.Model.Registers)
{
    Console.WriteLine($"{definition.Name}: {definition.QuotedTableName}");
}
```

`RegisterDefinition` describes one register:

| Property | Meaning |
|---|---|
| `RecordType`, `Name` | The record class and the name, which is also the name of the table. |
| `Kind` | `RegisterKind.Information` or `RegisterKind.Accumulation`. |
| `AccumulationKind` | `AccumulationRegisterKind.Balance` or `Turnover`; null for an information register. |
| `Periodicity`, `WriteMode` | The periodicity and the write mode. |
| `TotalsPeriodicity`, `HasTotals` | The periodicity of the intervals of the totals, or null when the register keeps none; whether it keeps them. |
| `IsPeriodic`, `HasRecorder`, `HasMovement` | Whether the table has the column `period`, the columns `recorder` and `line_number`, the column `movement`. |
| `Dimensions`, `Resources`, `Requisites`, `Fields` | The fields by kind; `Fields` is all of them. |
| `KeyColumns` | The columns of the primary key; `tenant_id` comes first in a store that keeps tenants. |
| `TenantColumn` | The column of the tenant of the store, which every key starts with; null when the store keeps no tenants. |
| `QuotedTableName`, `QuotedTotalsTableName` | The table quoted for SQL, for example `"reg"."prices"`; the totals table of a register that keeps them. |

A `RegisterField` has the `Kind`, the `PropertyName`, the `ColumnName`, the `SqlType`, the `IsNullable` and the `ClrType`. It has a `Reference` when it is a reference: the element class of the catalog it names, or null.

## A custom column name

`ColumnName` replaces the snake_case form of the property name everywhere: the column of the table, the column a condition speaks of, and the column the record is read back from. The property can be called as the application likes.

```csharp
[InformationRegister("rates", Periodicity = RegisterPeriodicity.Day)]
public sealed class Rate : InformationRecord
{
    [Dimension(ColumnName = "currency_code")]
    public string Currency { get; set; } = string.Empty;

    [Resource(ColumnName = "rate")]
    public decimal Value { get; set; }
}

// The columns are `currency_code` and `rate`.
await session.WriteAsync(new RegisterSet<Rate> { Records = { new Rate { Period = day, Currency = euro, Value = 3.4m } } });

// The records come back into Currency and Value, and a condition names the property.
var records = await session.RecordsAsync<Rate>(x => x.Currency == euro);
// One record, with Value 3.4.
```

Into the record class the register tells where a field is stored, so its column goes to its field whatever the property is called. A row class has no register to ask: its properties go by the names of the columns. A resource declared with `ColumnName = "qty"` answers the column `qty_income` in a turnover table, so a row class needs `QtyIncome` there, as [Rows](Virtual-Tables#rows) says.
