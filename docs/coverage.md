# Coverage

How much of the file this reference describes. Per-type status is in the
[directory](directory.md#record-types-qdf-stream): of 127 record types seen,
25 are confirmed, 17 probable and 85 unknown.

| Area                                                     | Coverage | Main gaps                                                             |
| -------------------------------------------------------- | -------- | --------------------------------------------------------------------- |
| [Container](container.md), [record index](record-index.md) | Good     | Kind 1 and 3 pages; `seq` ≥ 1 records                                 |
| [String pool](strings.md)                                | Good     | `+4` hash-like field; whether `+8` is a reference count               |
| [Transactions](transactions.md)                          | Partial  | Memo location; investment action; most flag bits; `0x0b3` seq ≥ 1    |
| [Accounts](accounts.md)                                  | Partial  | Several subtypes and IRA types unverified                             |
| [Categories](categories.md), [tags](tags.md)             | Good     | Tax-line three-character code                                         |
| [Securities](securities.md)                              | Partial  | Some `.QPH` prefix and row bytes; quote record types                  |
| [Investment lots](investment-lots.md)                    | Partial  | Open lots and cost basis are not stored                               |
| [Loans](loans.md)                                        | Partial  | Calculation method; online, adjustable-rate and asset-linked loans    |
| [Budgets](budgets.md)                                    | Partial  | Some target flag bits; expense sign convention                        |
| [Paychecks](paychecks.md)                                | Partial  | Line types 3 and 4; stability of `+336` across builds                 |
| [Saved reports](saved-reports.md)                        | Partial  | Most component words; report type names; filter trailer               |
| [Scheduled transactions](scheduled-transactions.md)      | Thin     | Field offsets in `0x0fc`, `0x105`, `0x106`; schedule groups           |
| [Annotations](transaction-annotations.md)                | Partial  | Flag colours other than Green; cloud-only attachments                 |
| `.IDX`                                                   | Thin     | Row layout unverified                                                 |
| `.QEL`, `.QTX`, `KMS`                                    | None     | Not described                                                         |

**Good:** enough to read the area reliably. **Partial:** the common fields
are known; some fields or variants are not. **Thin:** structure only.
**None:** not described.

Each page's "Open questions" section lists its gaps in more detail.
