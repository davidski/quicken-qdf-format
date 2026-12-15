# Coverage

How much of the file this reference describes. Per-type status is in the
[directory](directory.md#record-types-qdf-stream): of 131 record types seen,
29 are confirmed, 20 probable and 82 unknown.

| Area                                                     | Coverage |
| -------------------------------------------------------- | -------- |
| [Container](container.md), [record index](record-index.md) | Good     |
| [String pool](strings.md)                                | Good     |
| [Transactions](transactions.md)                          | Partial  |
| [Accounts](accounts.md)                                  | Partial  |
| [Categories](categories.md), [tags](tags.md)             | Good     |
| [Securities](securities.md)                              | Partial  |
| [Investment lots](investment-lots.md)                    | Partial  |
| [Loans](loans.md)                                        | Partial  |
| [Budgets](budgets.md)                                    | Partial  |
| [Paychecks](paychecks.md)                                | Partial  |
| [Saved reports](saved-reports.md)                        | Partial  |
| [Scheduled transactions](scheduled-transactions.md)      | Partial  |
| [Annotations](transaction-annotations.md)                | Partial  |
| `.IDX`                                                   | Thin     |
| `.QEL`, `.QTX`, `KMS`                                    | None     |

**Good:** enough to read the area reliably. **Partial:** the common fields
are known; some fields or variants are not. **Thin:** structure only.
**None:** not described.

[Open questions](open-questions.md) lists the gaps in each area.
