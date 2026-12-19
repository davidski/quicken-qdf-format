# Coverage

This page summarizes how much of each area of the file this reference
describes. Per-type status is in the
[directory](directory.md#record-types-qdf-stream). Of the 133 record types
listed, 43 are confirmed, 24 are probable and 66 are unknown.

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
| [Cache and view-state records](state-records.md)           | Partial  |
| [`.IDX`](container.md#register-index-idx)                  | Good     |
| [`.QEL`](container.md#online-store-qel)                    | Partial  |
| [`.QTX`](container.md#tax-planner-qtx)                     | Partial  |
| `KMS`                                                      | Partial  |

Coverage levels:

- **Good:** enough to read the area reliably.
- **Partial:** the common fields are known. Some fields or variants are not.

For the gaps in each area, see [open questions](open-questions.md).
