# Coverage

How much of the file this reference describes. Per-type status is in the
[directory](directory.md#record-types-qdf-stream): of 132 record types seen,
37 are confirmed, 18 probable and 77 unknown.

| Area                                                       | Coverage |
| ---------------------------------------------------------- | -------- |
| [Container](container.md), [record index](record-index.md) | Good     |
| [String pool](strings.md)                                  | Good     |
| [Transactions](transactions.md)                            | Partial  |
| [Accounts](accounts.md)                                    | Partial  |
| [Categories](categories.md), [tags](tags.md)               | Good     |
| [Securities](securities.md)                                | Partial  |
| [Investment lots](investment-lots.md)                      | Partial  |
| [Loans](loans.md)                                          | Partial  |
| [Budgets](budgets.md)                                      | Partial  |
| [Paychecks](paychecks.md)                                  | Partial  |
| [Saved reports](saved-reports.md)                          | Partial  |
| [Scheduled transactions](scheduled-transactions.md)        | Partial  |
| [Memorized transactions](memorized-transactions.md)        | Partial  |
| [Annotations](transaction-annotations.md)                  | Partial  |
| [`.IDX`](container.md#register-index-idx)                  | Good     |
| [`.QEL`](container.md#online-store-qel)                    | Partial  |
| [`.QTX`](container.md#tax-planner-qtx)                     | Partial  |
| `KMS`                                                      | None     |

- **Good:** enough to read the area reliably.
- **Partial:** the common fields are known. Some fields or variants are not.
- **Outline:** the container and its markers are known, but not the records.
- **None:** not described.

[Open questions](open-questions.md) lists the gaps in each area.
