# Quicken QDF format

A reference for the Quicken Classic for Windows data file (`.QDF`). Layouts were
observed with build 27.1.69.53, and some were also seen with 27.1.68.x. Other
versions may differ.

## Who this is for

People writing their own reader for Quicken data, checking what an export
contains, or preserving long-lived financial records in an open format.

This reference describes record layouts. It assumes you already have the
record bytes of the `.QDF` stream pages and attachment streams, and it does
not cover how to obtain them. [Coverage](docs/coverage.md) summarizes what is
known and what is not.

## Conventions

- Integers are little-endian, and record types are written `0x0f7`.
- Offsets are always hexadecimal, such as `+0x5F`. Sizes, counts and strides
  are decimal.
- Shared encodings (dates, amounts, shares, text, handles) are in
  [data types](docs/data-types.md).
- Fields not confirmed in real files are marked **unverified**.
- All examples are invented.

## File at a glance

```mermaid
flowchart LR
    F["Quicken data file (CFB container)"] --> Q[".QDF stream: 4,112-byte pages"]
    F --> I[".IDX stream: register index"]
    F --> P[".QPH stream: price history"]
    F --> A["Attach storage: attachment files"]
    F --> L[".QEL stream: online store"]
    F --> T[".QTX stream: Tax Planner scenarios"]
    F --> K["KMS storage: sign-in"]
    Q --> R["Records by type, e.g. 0x0f7, via the record index"]
```

## Pages

Start with the [directory](docs/directory.md), which lists every stream and
record type and links to the page that covers it. For a byte-by-byte
walkthrough, see
[worked example: index entry to register row](docs/record-index.md#worked-example-index-entry-to-register-row).

### Structure

| Page                                     | Covers                                                             |
| ---------------------------------------- | ------------------------------------------------------------------ |
| [Container](docs/container.md)           | [CFB][ms-cfb] streams, `.QDF` page framing, `.IDX`, `.QEL`, `.QTX` |
| [Directory](docs/directory.md)           | Every stream and record type: item size, parent, purpose           |
| [Record index](docs/record-index.md)     | Page kinds, slots, record pointers, index leaves, type table       |
| [String pool](docs/strings.md)           | Type `0x000` text records                                          |
| [Data types](docs/data-types.md)         | Dates, amounts, share64, text, handles, pointers                   |
| [Coverage](docs/coverage.md)             | How well each area is understood                                   |
| [Open questions](docs/open-questions.md) | Unresolved points, by page                                         |

[ms-cfb]: https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-cfb/53989ce4-7b05-4f8d-829b-d08d6148375b

### Records

| Page                                                       | Covers                                                                     |
| ---------------------------------------------------------- | -------------------------------------------------------------------------- |
| [Transactions](docs/transactions.md)                       | Register rows, cleared status, transfers and split lines                   |
| [Accounts](docs/accounts.md)                               | Account families, IRA types, flags and credit limits                       |
| [Categories](docs/categories.md)                           | Category descriptions, group references and tax codes                      |
| [Tags](docs/tags.md)                                       | Tag record names, descriptions and hidden status                           |
| [Securities](docs/securities.md)                           | Security names and tickers, `.QPH` price history                           |
| [Investment lots](docs/investment-lots.md)                 | Specific-ID lot assignments and security lot method                        |
| [Scheduled transactions](docs/scheduled-transactions.md)   | Schedules (`0x0fc`, `0x105`, `0x100`)                                      |
| [Memorized transactions](docs/memorized-transactions.md)   | Memorized rows (`0x106`), flags (`0x10f`), splits (`0x10a`)                |
| [Transaction annotations](docs/transaction-annotations.md) | Notes, flags and attachments (`0x113`, `0x14e`, `0x14d`, `Attach` streams) |
| [Budgets](docs/budgets.md)                                 | Budget header, years and groups (`0x144`, `0x14b`, `0x146`)                |
| [Loans](docs/loans.md)                                     | Loan details and rate changes (`0x0cb`, `0x0cc`)                           |
| [Paychecks](docs/paychecks.md)                             | Paycheck definitions (`0x0c6`) and register links                          |
| [Cache and view state](docs/state-records.md)              | Tax Planner cache, window and column layout, filters (`0x116`)             |
| [Saved reports](docs/saved-reports.md)                     | Report definitions (`0x120`)                                               |
| [Sign-in records](docs/sign-in.md)                         | Quicken ID storage (`KMS` streams) and saved institution logins (`0x0f5`)  |

## Behavior and data integrity

- [Historical budget items](docs/budgets.md#historical-budget-maintenance)
  can disappear without an explicit budget edit.
- [Scheduled transactions](docs/scheduled-transactions.md#schedule-link-maintenance)
  can lose their link to an entered transaction during a read.
- [Budget target IDs](docs/budgets.md#target-kind) can identify different
  objects depending on the target kind.

## Implementations

Projects known to use parts of this reference, listed alphabetically.
Inclusion is not an endorsement, and none is the reference implementation.

- [quicken-exporter](https://github.com/davidski/quicken-exporter): exports
  accounts, transactions, investments, budgets and reports to SQLite.
- [quicken-qdf-export](https://github.com/barberd/quicken-qdf-export): a Python
  tool that exports transactions to QIF, OFX and CSV.

Other implementations exist that are not yet public. To add yours, open a pull
request.

## License

[MIT](LICENSE).

Unofficial. Not affiliated with or endorsed by Quicken Inc. Quicken is a
trademark of its owner.
