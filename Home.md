# Infobase

Infobase is the kernel of a business application on .NET and PostgreSQL, with the semantics of 1C:Enterprise. In 1C:Enterprise an infobase is the data of an application together with the description of its objects; the library is what holds both for a .NET application.

This wiki is the reference: what every object is, what every method answers and which rules it follows. The [README](https://github.com/GonzoSpire/infobase) is the overview, with the installation and the quick start.

Today the library holds the registers. Catalogs and documents are on the [roadmap](https://github.com/GonzoSpire/infobase#roadmap), and nothing of them is in the code yet.

## The pages

| Page | What it explains |
|---|---|
| [Registers](Registers) | The kinds of a register, how a record class is declared, checked and registered |
| [Record sets](Record-Sets) | How records are written: replacing by key, replacing the records of a recorder, filters, transactions |
| [Virtual tables](Virtual-Tables) | How records are read: the records, the slices, the balances, the turnovers, and the rows they answer |
| [Time and periodicity](Time-and-Periodicity) | Periods and their rounding, moments and boundaries, the time zone of the store |
| [Conditions](Conditions) | The typed lambdas of a virtual table: the condition, the having and the grouping, and the SQL they become |
| [Totals](Totals) | How a balance register keeps the balance of every interval: the table, the writes that correct it, the recalculation |
| [Storage](Storage) | The schema, the tables, the columns and the creation script |

What the library does not have relative to the 1C:Enterprise platform is listed in [Differences from 1C](https://github.com/GonzoSpire/infobase#differences-from-1c) in the README.

## Namespaces

The store, the session and the SQL statement are in `Infobase`. Everything that belongs to the registers is in `Infobase.Registers`: the attributes, the base classes of a record, the record set, the moment, the periodicities and the description of a register. The model of the store is in `Infobase.Metadata`.

```csharp
using Infobase;
using Infobase.Registers;
```

## The words

The README, this wiki and the code use one vocabulary.

| Word | Meaning |
|---|---|
| register | One table in the schema `reg` that stores the records of one record class. An information register, or an accumulation register: a balance register or a turnover register. |
| record | An object of the record class: a class marked with `[InformationRegister]` or `[AccumulationRegister]`. |
| record set | `RegisterSet<T>`: the records of one register written in one call, like a record set of 1C:Enterprise. |
| recorder | The `Guid` that owns the records of a register subordinate to it: the document that wrote them. |
| dimension | A part of the key of a record. The virtual tables group by all the dimensions, or by those of a grouping. |
| resource | The value that balances and turnovers are calculated for. |
| requisite | Data of a record that takes no part in calculations: an attribute, in the English interface of 1C. |
| period | `Period` of a record: a `DateTimeOffset`, rounded down to the periodicity of its register when the record is written. |
| moment, boundary | The point of time a slice or a balance is built on. `At`: the records with that period are included. `StartOf`: the records with that period are left after it. |
| movement | The income or the expense of a record of a balance register. |
| balance, turnover | The sum of the incomes minus the expenses up to a moment; the income and the expense of a period, or the plain sum for a turnover register. |
| slice | The last or the first record of a combination of dimensions. |
| virtual table | A query of the library that aggregates records: a slice, the balances, the turnovers. |
| infobase | The data of one application together with the description of its objects, as 1C:Enterprise calls it. |
| store, session, model | `InfobaseStore`, one for the application; `InfobaseSession`, one connection; `InfobaseModel`, the registers of the store. |
| condition | The typed lambda of a virtual table, `Expression<Func<T, bool>>`. It selects the records before they are summed. |
| grouping | The lambda that names the dimensions a virtual table groups by, `Expression<Func<T, object?>>`: a dimension, or an object of dimensions. Without one, all the dimensions. |
| having | The typed lambda over the columns a virtual table answers. It selects the rows after they are summed. A having is not a condition. |
| filter | The lambda of a record set, `RegisterSet<T>.Filter`. It deletes before the write. A filter is not a condition. |
| totals | The balance of a balance register at the start of an interval, per combination of dimensions, in the table `<name>_totals`. A write corrects them by its difference. |
| horizon | The latest start of an interval the totals of a register cover: the start of the interval after the current one. |
| recalculation | `RecalculateTotalsAsync`: the totals of a register are built again from its movements. |
