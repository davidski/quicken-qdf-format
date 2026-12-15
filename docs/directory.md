# Directory

Every stream and record type described in this reference, with pointers to the
page that covers it.

## Container entries

| Entry       | Kind    | Contents                                        | Page                                                                     |
| ----------- | ------- | ----------------------------------------------- | ------------------------------------------------------------------------ |
| `.QDF`      | stream  | Paged datastore holding the record types below  | [container](container.md), [record index](record-index.md)               |
| `.IDX`      | stream  | Index with pointers to `0x0f7` register slots   | [container](container.md)                                                |
| `.QEL`      | stream  | Online-services and downloaded-transaction data | [container](container.md)                                                |
| `.QPH`      | stream  | Security price history                          | [securities](securities.md#price-history-qph)                            |
| `.QTX`      | stream  | Tax data                                        | [container](container.md)                                                |
| `Attach`    | storage | Attachment files under `Attach/Txn/<%08X ref>/` | [transaction annotations](transaction-annotations.md#attachment-streams) |
| `KMS`       | storage | AWS KMS-related key-management section          | [container](container.md#streams)                                        |
| `KMS/KRBDP` | stream  | AWS KMS metadata; Quicken Cloud user ID          | [sign-in](sign-in.md)                                                    |
| `KMS/KUN`   | stream  | Quicken ID sign-in email                        | [sign-in](sign-in.md)                                                    |

## Record types (`.QDF` stream)

Type numbers are hexadecimal. Item size is the fixed record width in bytes;
variable-length types give the base or minimum size. Parent is the type whose
record IDs index this type (see [record index](record-index.md#type-table)); blank means the
type indexes itself. Status: **confirmed** (layout decoded and consistent
with Quicken's data), **probable** (role likely, layout or role
unverified), **unknown** (present, role not identified). Types not listed
were not seen.

| Type    |     Item size | Parent  | Purpose                                                                | Status    | Page                                                          |
| ------- | ------------: | ------- | ---------------------------------------------------------------------- | --------- | ------------------------------------------------------------- |
| `0x000` |               |         | String pool: payees, names, memos                                      | confirmed | [strings](strings.md#records)                                 |
| `0x001` | | | File header; on a kind-6 page, not in a leaf chain; investment-type table at `+0x36` | confirmed | [record index](record-index.md#file-header-0x001) |
| `0x010` |            16 |         | Last-issued 48-bit ID allocator; on a kind-6 page, not in a leaf chain | probable  | [record index](record-index.md#id-allocator-0x010-16-bytes)   |
| `0x038` | 46 | | Written in runs beside transactions; shares their key space; not an institution directory | unknown | |
| `0x04d` | 4056 | | Kind-6 slot: Quicken ID email and cloud user ID | probable | [sign-in](sign-in.md#quicken-id) |
| `0x04f` |            78 |         |                                                                        | unknown   |                                                               |
| `0x050` |           150 |         |                                                                        | unknown   |                                                               |
| `0x051` |           102 |         |                                                                        | unknown   |                                                               |
| `0x054` |           408 |         |                                                                        | unknown   |                                                               |
| `0x055` |           292 |         |                                                                        | unknown   |                                                               |
| `0x056` |            86 |         |                                                                        | unknown   |                                                               |
| `0x05a` |            30 |         |                                                                        | unknown   |                                                               |
| `0x05b` |            18 |         |                                                                        | unknown   |                                                               |
| `0x05c` | 1024 | | Kind-6 slot: Quicken ID email and cloud user ID | probable | [sign-in](sign-in.md#quicken-id) |
| `0x05d` |           270 |         |                                                                        | unknown   |                                                               |
| `0x062` | | | Kind-6 slot: Quicken ID email and an item-type list | probable | [sign-in](sign-in.md#quicken-id) |
| `0x063` |            92 |         |                                                                        | unknown   |                                                               |
| `0x067` |           282 |         | Catalog rewritten on every save                                        | unknown   |                                                               |
| `0x069` |            38 |         |                                                                        | unknown   |                                                               |
| `0x07f` |           135 |         | Tag catalog                                                            | confirmed | [tags](tags.md)                                               |
| `0x080` |           850 |         | Account and category display-name catalog                              | confirmed | [accounts](accounts.md), [categories](categories.md)          |
| `0x086` |           961 |         | Downloaded transaction ID (FITID) to register reference                | confirmed | [transactions](transactions.md#fitids-0x086)                  |
| `0x08e` |           961 |         | Downloaded payee, paired with `0x0b7`                                  | probable  |                                                               |
| `0x096` |            50 |         | Generic cross-family identity links; 48-bit group ID and stamp         | confirmed | [record index](record-index.md#identity-links-0x096-50-bytes) |
| `0x097` |               |         |                                                                        | unknown   |                                                               |
| `0x099` |            36 |         |                                                                        | unknown   |                                                               |
| `0x09c` |           100 |         |                                                                        | unknown   |                                                               |
| `0x09d` |         47760 |         | Spans several slots; role unknown                                      | unknown   |                                                               |
| `0x0a0` |            39 |         |                                                                        | unknown   |                                                               |
| `0x0a2` |            14 |         |                                                                        | unknown   |                                                               |
| `0x0a3` |           278 |         | Account records (parent of `0x0a4`–`0x0ae`, `0x0cd`, `0x0e5`, `0x0e7`) | confirmed | [accounts](accounts.md)                                       |
| `0x0a4` |            52 | `0x0a3` |                                                                        | unknown   |                                                               |
| `0x0a6` |           132 | `0x0a3` |                                                                        | unknown   |                                                               |
| `0x0a7` |           266 | `0x0a3` | Financial institution ID (BID) at `+0x8a`                              | confirmed | [accounts](accounts.md#financial-institution-id-bid)          |
| `0x0a8` |            36 | `0x0a3` |                                                                        | unknown   |                                                               |
| `0x0a9` |            22 | `0x0a3` |                                                                        | unknown   |                                                               |
| `0x0aa` |            24 | `0x0a3` |                                                                        | unknown   |                                                               |
| `0x0ab` |            44 | `0x0a3` |                                                                        | unknown   |                                                               |
| `0x0ac` |            46 | `0x0a3` |                                                                        | unknown   |                                                               |
| `0x0ad` |          5493 | `0x0a3` |                                                                        | unknown   |                                                               |
| `0x0ae` |           191 | `0x0a3` | Financial institution ID (BID) at `+6`                                 | confirmed | [accounts](accounts.md#financial-institution-id-bid)          |
| `0x0b3` |           778 | `0x0f7` | Split lines, up to 10 per record                                       | confirmed | [transactions](transactions.md#split-lines-0x0b3)             |
| `0x0b7` |           211 |         | User side of downloaded payee, paired with `0x08e`                     | probable  |                                                               |
| `0x0b8` |           360 | `0x0b7` |                                                                        | unknown   |                                                               |
| `0x0ba` |            16 | `0x0b7` |                                                                        | unknown   |                                                               |
| `0x0c2` |          2059 | `0x0fc` | Scheduled-transaction sidecar                                          | probable  | [record index](record-index.md#type-table)                    |
| `0x0c6` |          2561 |         | Paycheck definitions                                                   | confirmed | [paychecks](paychecks.md)                                     |
| `0x0cb` |          2560 |         | Loan details, one per loan account                                     | confirmed | [loans](loans.md)                                             |
| `0x0cc` |            28 |         | Loan rate and payment changes                                          | confirmed | [loans](loans.md#rate-changes-0x0cc)                          |
| `0x0cd` |          1031 | `0x0a3` |                                                                        | unknown   |                                                               |
| `0x0e7` |            78 | `0x0a3` |                                                                        | unknown   |                                                               |
| `0x0e9` |           125 |         | Catalog rewritten on every save                                        | unknown   |                                                               |
| `0x0eb` |           316 |         |                                                                        | unknown   |                                                               |
| `0x0ee` |          2478 | `0x0c6` |                                                                        | unknown   |                                                               |
| `0x0ef` |           160 |         |                                                                        | unknown   |                                                               |
| `0x0f0` |          5312 |         |                                                                        | unknown   |                                                               |
| `0x0f2` |           390 |         | Securities: name, symbol, flags, type index, asset class and CUSIP    | confirmed | [investment lots](investment-lots.md#security-metadata-0x0f2)  |
| `0x0f3` |           278 | `0x0f2` | Security ID per financial institution (BID)                            | confirmed | [securities](securities.md#associated-record-0x0f3)           |
| `0x0f4` |            67 |         |                                                                        | unknown   |                                                               |
| `0x0f5` | 209 | | Saved online-login rows: BID, login, realm | probable | [sign-in](sign-in.md#online-login-rows-0x0f5) |
| `0x0f7` |           211 |         | Register transaction, one per transaction                              | confirmed | [transactions](transactions.md)                               |
| `0x0f8` |           360 | `0x0f7` | Register companion body: price, transfer account, cash legs, link      | confirmed | [transactions](transactions.md#companion-body-0x0f8)          |
| `0x0f9` |           248 | `0x0f7` | Specific-ID investment lot assignments                                 | confirmed | [investment lots](investment-lots.md)                         |
| `0x0fa` |            56 |         | Transient token naming a record type                                   | probable  | [record index](record-index.md#token-0x0fa-56-bytes)          |
| `0x0fc` |           211 |         | Scheduled transactions: register-layout row, one per schedule          | confirmed | [scheduled-transactions](scheduled-transactions.md#schedule-row-0x0fc) |
| `0x0fd` |           360 |         | Schedule companion; transfer account at `+0x12C` on investment schedules | probable  | [scheduled-transactions](scheduled-transactions.md#transfer-account) |
| `0x0fe` |            78 |         |                                                                        | unknown   |                                                               |
| `0x100` |           778 |         | Schedule split lines, `0x0b3` layout                                   | confirmed | [scheduled-transactions](scheduled-transactions.md#split-lines-0x100) |
| `0x101` |           308 |         |                                                                        | unknown   |                                                               |
| `0x105` |           280 |         | Scheduled-transaction body: recurrence, amount rule, entry mode        | confirmed | [scheduled-transactions](scheduled-transactions.md#schedule-body-0x105) |
| `0x106` |           211 |         | Memorized transactions                                                 | probable  | [scheduled-transactions](scheduled-transactions.md)           |
| `0x107` |               |         | Memorized-transaction companion; one per `0x106` record                | probable  | [scheduled-transactions](scheduled-transactions.md)           |
| `0x10a` |               |         |                                                                        | unknown   |                                                               |
| `0x10f` |               |         | Memorized-transaction companion; one per `0x106` record                | probable  | [scheduled-transactions](scheduled-transactions.md)           |
| `0x111` |               |         |                                                                        | unknown   |                                                               |
| `0x113` |            85 | `0x0f7` | Transaction note and flag, variable length                             | confirmed | [transaction-annotations](transaction-annotations.md)         |
| `0x116` |               |         |                                                                        | unknown   |                                                               |
| `0x118` |               |         |                                                                        | unknown   |                                                               |
| `0x119` |               |         |                                                                        | unknown   |                                                               |
| `0x11a` |               |         |                                                                        | unknown   |                                                               |
| `0x11c` |               |         |                                                                        | unknown   |                                                               |
| `0x11e` |               |         |                                                                        | unknown   |                                                               |
| `0x11f` |               |         |                                                                        | unknown   |                                                               |
| `0x120` |           466 |         | Saved report definitions                                               | confirmed | [saved-reports](saved-reports.md)                             |
| `0x121` |               |         |                                                                        | unknown   |                                                               |
| `0x124` |               |         |                                                                        | unknown   |                                                               |
| `0x125` |               |         | Payee latest register date                                             | probable  | [transactions](transactions.md#register-dates)                |
| `0x127` |           256 | `0x0f7` | Register sidecar                                                       | probable  | [record index](record-index.md#type-table)                    |
| `0x128` |          2546 | `0x0f7` | Register sidecar                                                       | probable  | [record index](record-index.md#type-table)                    |
| `0x129` |               |         |                                                                        | unknown   |                                                               |
| `0x12a` |               |         |                                                                        | unknown   |                                                               |
| `0x12b` |          2546 | `0x0fc` | Scheduled-transaction sidecar                                          | probable  | [record index](record-index.md#type-table)                    |
| `0x12f` |               |         |                                                                        | unknown   |                                                               |
| `0x134` |           211 |         | Account-scoped index for `0x13c`                                       | confirmed |                                                               |
| `0x135` |           360 | `0x134` | `0x134` sidecar                                                        | probable  | [record index](record-index.md#type-table)                    |
| `0x13c` |           961 |         | Canonical financial (FI/downloaded) transaction                        | confirmed | [transactions](transactions.md#fitids-0x086)                  |
| `0x142` |               |         |                                                                        | unknown   |                                                               |
| `0x143` |               |         |                                                                        | unknown   |                                                               |
| `0x144` |           256 |         | Budget header                                                          | confirmed | [budgets](budgets.md)                                         |
| `0x146` |            84 |         | Category groups                                                        | probable  | [budgets](budgets.md#category-group-0x146)                    |
| `0x147` |               |         |                                                                        | unknown   |                                                               |
| `0x148` |               |         |                                                                        | unknown   |                                                               |
| `0x14a` |               |         |                                                                        | unknown   |                                                               |
| `0x14b` | 512 (minimum) |         | Budget-year and category/month data                                    | confirmed | [budgets](budgets.md)                                         |
| `0x14c` |               |         |                                                                        | unknown   |                                                               |
| `0x14d` |          1536 |         | Attachment metadata                                                    | confirmed | [transaction-annotations](transaction-annotations.md)         |
| `0x14e` |               |         | Per-transaction attachment list                                        | confirmed | [transaction-annotations](transaction-annotations.md)         |
| `0x14f` |               |         | Attachment list for two other transaction kinds (unverified)           | probable  | [transaction-annotations](transaction-annotations.md)         |
| `0x150` |               |         | Attachment list for two other transaction kinds (unverified)           | probable  | [transaction-annotations](transaction-annotations.md)         |
| `0x154` |               |         |                                                                        | unknown   |                                                               |
| `0x156` |               |         |                                                                        | unknown   |                                                               |
| `0x158` |               |         |                                                                        | unknown   |                                                               |
| `0x15f` |               |         |                                                                        | unknown   |                                                               |
| `0x160` |               |         |                                                                        | unknown   |                                                               |
| `0x162` |               |         |                                                                        | unknown   |                                                               |
| `0x164` |               |         |                                                                        | unknown   |                                                               |
| `0x166` |               |         |                                                                        | unknown   |                                                               |
| `0x169` |               |         |                                                                        | unknown   |                                                               |
| `0x16b` |               |         |                                                                        | unknown   |                                                               |
| `0x16c` |               |         |                                                                        | unknown   |                                                               |
| `0x16d` |               |         |                                                                        | unknown   |                                                               |
| `0x16e` |               |         |                                                                        | unknown   |                                                               |
| `0x170` |               |         |                                                                        | unknown   |                                                               |
| `0x172` |               |         |                                                                        | unknown   |                                                               |
| `0x175` |               |         |                                                                        | unknown   |                                                               |
| `0x177` |               |         |                                                                        | unknown   |                                                               |
| `0x178` |               |         |                                                                        | unknown   |                                                               |
| `0x179` |               |         |                                                                        | unknown   |                                                               |
| `0x17d` |               |         |                                                                        | unknown   |                                                               |
| `0x181` |               |         |                                                                        | unknown   |                                                               |
| `0x187` | | | Per-institution history rows; BID at `+0x34` (unverified) | unknown | |
