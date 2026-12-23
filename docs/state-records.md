# Cache and view-state records

This page describes record types that hold derived values or saved screen
layout:

- [Tax Planner cache (`0x067`)](#tax-planner-cache-0x067)
- [Window layout (`0x0e9`)](#window-layout-0x0e9)
- [Register column layout (`0x147`)](#register-column-layout-0x147)
- [Per-account record (`0x16e`)](#per-account-record-0x16e)
- [Toolbar buttons (`0x0a0`)](#toolbar-buttons-0x0a0)
- [Address Book views (`0x05a`)](#address-book-views-0x05a)
- [Address Book groups (`0x05b`)](#address-book-groups-0x05b)
- [Emergency Records Organizer (`0x069`)](#emergency-records-organizer-0x069)
- [Named filters (`0x116`)](#named-filters-0x116)

Roles are **probable** unless stated. Offsets are from the start of the record.

## Account handle bytes

Several records below store an account as a `u16` handle, the same value as
`0x0a3` `+0x04` (see [accounts](accounts.md#joining-the-records)). The low byte
is the account's ordinal within its type, and the high byte is the account
type. The account types seen are:

| Value | Account                                                                                                 |
| ----: | ------------------------------------------------------------------------------------------------------- |
|     0 | Bank                                                                                                    |
|     1 | Cash                                                                                                    |
|     2 | Asset                                                                                                   |
|     3 | Credit card                                                                                             |
|     4 | Liability                                                                                               |
|     5 | Investment                                                                                              |
|     7 | Internal: the [broken transfer account and bill presentment placeholder](accounts.md#internal-accounts) |

These are not the catalog family numbers in
[accounts](accounts.md#account-families-and-subtypes).

Example (invented): the second investment account has handle `0x0501`, stored as
the bytes `01 05`.

## Tax Planner cache (`0x067`)

A typed key-value store keyed by tax year, period and code. Quicken rewrites
this type on every save. The records are 26, 30 or 34 bytes, depending on the
value type. These records are in the `.QDF` stream. Whether the scenarios in the
[`.QTX`](container.md#tax-planner-qtx) stream use the same values is not
established.

Each record has these fields:

| Offset  | Width | Field                                                                                                                           |
| ------- | ----: | ------------------------------------------------------------------------------------------------------------------------------- |
| `+0x00` |     4 | Record key                                                                                                                      |
| `+0x04` |     2 | Tax year, or 0 for settings that apply to every year                                                                            |
| `+0x06` |     2 | Period or kind. Values seen: 0, 1, 2, 4, 6                                                                                      |
| `+0x08` |     4 | Code                                                                                                                            |
| `+0x0C` |     2 | Zero                                                                                                                            |
| `+0x0E` |     7 | Write time, local: `u8` day, `u8` month, `u16` year, `u8` second, `u8` minute, `u8` hour                                        |
| `+0x15` |     1 | Zero                                                                                                                            |
| `+0x16` |     2 | Unknown. Values seen: 0, 2, 4                                                                                                   |
| `+0x18` |     2 | Value type: 2 = `i32`, 3 = `u32` or flag, 4 = `i64`, 5 = `f32`                                                                  |
| `+0x1A` |   4–8 | Value, as wide as the value type. Records of code 50 have no value and are 26 bytes, probably marking that a group was computed |

Example (invented): a record for tax year 2026, period 1, code 251 and value
type 2 with value 1234 is 30 bytes.

### Codes

Amounts are in cents (probable). These codes have a meaning that fits the Tax
Planner's investment income lines:

| Value | Meaning (probable)                                         |
| ----: | ---------------------------------------------------------- |
|   251 | Interest                                                   |
|   252 | Dividends, including short-term capital-gain distributions |
|   351 | Short-term realized gain                                   |
|   354 | Long-term realized gain                                    |

Codes 358, 360 and 361 are zero in every file seen and are probably other gain
lines. Codes 200, 1200 (`f32`, for example 0.075), 1201 and 1202 look like
planner settings. Codes 50, 60, 61 and 104 are general. The period and the
year select the group a code belongs to. Their exact meaning is not known.

### Rewrites

- On every save, the write time at `+0x0E` changes. The records for year 0,
  period 1, codes 60 and 61 are deleted and re-added under new keys.
- When an amount changes, Quicken writes a new record and does not rewrite the
  old one in place.
- Validating the file, or importing a QIF file, adds groups for the current
  tax year: code 50, then 351, 354, 358, 360 and 361 for periods 4 and 6.
  Validation also adds period 1.

A writer that adds investment income rows without updating this type leaves
the cache stale. Quicken opens such files, so it recomputes the cache or
tolerates it. Don't use this type as a source of income totals.

## Window layout (`0x0e9`)

One record with key 1. It lists the windows or tabs Quicken reopens, for
example Home and one register per open account.

- `+0x08` is a `u32` entry count.
- The record is a 48-byte (`0x30`) header followed by 147 bytes for each entry.
  Sizes such as 489, 636, 783, 930, 1,077 and 1,224 bytes follow from this.
- Each entry carries a title, such as `Home` or an account name, and probably
  the account handle of a register window.
- The first `u32` of the entries (`+0x30`) takes the values 1 and 2 and probably
  identifies the active window.

Opening a register adds an entry, and closing it removes one. Validating the
file closes the windows, so the record shrinks. The rest of the entry layout is
not documented.

## Register column layout (`0x147`)

One 2,048-byte record per account, keyed by the account's `0x0a3` key. It
appears when the account's register is first displayed.

- The body holds 32-byte column entries starting at `+0x20`. The column ID is
  the first field of each entry (`+0x20`, `+0x40`, and so on), and the column
  width is at `+0x26`, `+0x46`, and so on.
- Records of different accounts match except `+0xE0` and `+0x104`.

## Per-account record (`0x16e`)

One 2,048-byte record per account created through Quicken, with its own key
sequence. It holds the account's online-services state. It is not keyed by the
`0x0a3` key, and internal accounts have none. Quicken finds the record by the
[account handle](#account-handle-bytes) at `+0x04`. A new account's record is
zero apart from the key and the handle. A writer that creates an account adds
one of these records. Status: **confirmed**.

|  Offset | Width | Meaning                                                                            |
| ------: | ----: | ---------------------------------------------------------------------------------- |
| `+0x00` |     4 | Record ID                                                                          |
| `+0x04` |     2 | Account handle: ordinal at `+0x04`, account type at `+0x05`                        |
| `+0x06` |    20 | Cloud sync ID (QSID) of an investment account                                      |
| `+0x1A` |     1 | 1 when downloaded transactions need a duplicate check                              |
| `+0x1B` |     8 | Last refresh time, Unix seconds or Unix milliseconds (both seen)                   |
| `+0x23` |     4 | Investment data quality code                                                       |
| `+0x27` |     8 | Previous login ID                                                                  |
| `+0x2F` |     8 | Correlation ID, 0 in files seen                                                    |
| `+0x37` |     4 | Aggregator type, 0 or 1 in files seen                                              |
| `+0x3B` |     4 | String ID of the account name at the financial institution, 0 in files seen        |
| `+0x3F` |   n/a | Zero                                                                               |

## Toolbar buttons (`0x0a0`)

One 39-byte record per button on the main toolbar. Status: **confirmed**.
Each record has these fields:

|  Offset | Width | Meaning                                                                  |
| ------: | ----: | ------------------------------------------------------------------------ |
| `+0x00` |     4 | Record ID                                                                |
| `+0x04` |     2 | Position on the toolbar, from 0 (probable)                               |
| `+0x06` |     2 | Command ID. 0, `0x5FF` and `0x600` are skipped. `0x5DD` is a user button |
| `+0x08` |     4 | Macro record ID of a user button, else 0                                 |
| `+0x0C` |    26 | Label, NUL-terminated                                                    |
| `+0x26` |     1 | Unknown                                                                  |

A new file holds four default buttons.

## Address Book views (`0x05a`)

One 30-byte record per Address Book column view. Status: **confirmed**.
Each record has these fields:

|  Offset | Width | Meaning                                                    |
| ------: | ----: | ---------------------------------------------------------- |
| `+0x00` |     4 | Record ID                                                  |
| `+0x04` |     4 | View name, a [string pool](strings.md) ID                  |
| `+0x08` |     1 | 2 in files seen                                            |
| `+0x09` |     1 | Field count, at most 12                                    |
| `+0x0A` |    12 | One-byte Address Book field codes, the first `+0x09` used  |
| `+0x16` |     8 | Not written. Bytes past the count can repeat another view  |

Quicken creates six default views the first time the Address Book is used:
Payee, Contact, Secondary, Personal, Miscellaneous and Phones. The labels of
the field codes are not stored in the file.

## Address Book groups (`0x05b`)

One record per Address Book group, 14 bytes plus 4 per member. The item size,
18, is one member long. Status: **confirmed**. Each record has these fields:

|  Offset | Width | Meaning                                         |
| ------: | ----: | ----------------------------------------------- |
| `+0x00` |     4 | Record ID                                       |
| `+0x04` |     4 | Group name, a [string pool](strings.md) ID      |
| `+0x08` |     4 | Zero                                            |
| `+0x0C` |     2 | Member count *n*                                |
| `+0x0E` |    4n | Member IDs (probable)                           |

A new file holds four default groups: Family, Friends, Work and Christmas list.

## Emergency Records Organizer (`0x069`)

Each record holds one entry saved in the Emergency Records Organizer. The item
size, 38 bytes, is the base: records are longer and grow with the number of
fields. Status: **confirmed**.

- `+0x04` is the four-character topic code of the form the entry belongs to.
  Examples: `$QBA` bank accounts, `$QCA` credit accounts, `$QAA` asset
  accounts, `$QLA` liability accounts, `RQIA` investment accounts, `ISAL`
  salary.
- `+0x0C` is the field count, and 22-byte controls start at `+0x14`.
- Each control is named by eight characters: a four-character field code and a
  four-character control type. Control types are `LEDT` (one-line text), `MEDT`
  (multi-line text), `RCMB` (list) and `BUTA` (button). For example, `QACT`
  is the Quicken account field of the account topics, and `GROS` the gross
  amount of `ISAL`.
- On the account topics, the `QACT` field names a Quicken account.

The organizer's fields can hold account numbers, PINs and contact details.

## Named filters (`0x116`)

A named saved filter store. Each record holds a version 5
[filter block](saved-reports.md#filter-block), the same block that a saved
report keeps inline, and a NUL-padded name at `+0x64`. The name says what owns
the filter. Account selections are stored as in the filter block: the used-slot
count at `+0x44`, and the list of [account handles](#account-handle-bytes) at
`+0x98`.

Owners seen:

- **Home tiles:** the nine records named `Dashboard_Tile1` to `Dashboard_Tile9`
  in a new file hold each tile's account selection. The count and the list
  change as accounts are created. Handles are listed in section order:
  banking, credit card, asset, loan, investing. A new account's handle is
  inserted after the last handle of its own section or an earlier one, not
  appended. `Dashboard_Tile9` lists banking and credit card accounts only. A
  tile set to all accounts covers only the accounts in its list.
- **Summary snapshot panels:** a panel keeps its account or category filter in
  a record named `<prefix>_<snapshot key in hex>`, for example `QWSNAP_B`. The
  panels belong to investment account summaries. Their other fields are not
  documented.

## Open questions

See [open questions](open-questions.md#cache-and-view-state-records).
