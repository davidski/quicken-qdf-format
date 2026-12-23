# Saved reports

Saved (memorized) report definitions are type `0x120`. Integers are
little-endian, and fields marked "word" are `u16`.

## Record

The record length varies. The 466-byte (`0x1d2`) item size is a minimum, and
`+0x14` holds the full size.

### Storage

- Each report is stored whole in one [record slot](record-index.md#slots),
  with no continuation link, even at about 1.9 KB in files seen.
- The slot body is the full `+0x14` size, trailing zeros included. The index
  entry length equals `+0x14`.
- The type's [index leaves](record-index.md#index-leaves-kind-8) use 12-byte
  entries, so there are no sequence versions. No other record type is keyed to
  `0x120`. The filters are stored inline.
- Reports are listed in ascending report ID (`+0x00`). IDs are sparse. A
  report that is deleted and saved again gets a new ID, and the old ID is not
  reused.

```text
saved report
|-- report header, 120 bytes (0x78)
|-- N × component, 346 bytes (0x15A) each
`-- N filter blocks
```

### Header

The header is 120 bytes (`0x78`). Its fields are:

|  Offset | Meaning                                                |
| ------: | ------------------------------------------------------ |
| `+0x00` | Report ID                                              |
| `+0x04` | Next catalog handle at save                            |
| `+0x08` | Next tag handle at save                                |
| `+0x0C` | Next security key at save (likely)                     |
| `+0x10` | Component count *N*                                    |
| `+0x14` | Full record size                                       |
| `+0x1C` | Report group (below)                                   |
| `+0x20` | Window rectangle: left, top, right, bottom (4 × `u32`) |
| `+0x3C` | Next account record ID at save time                    |

`+0x3C` is the record ID that Quicken would have assigned next when the report
was saved. Accounts with an ID at or above it were created later. Viewed as
saved, an account selection never includes them. `+0x04` holds the same kind of
mark for the account and category catalog: categories with a handle at or above
it were created after the report was saved. `+0x08` and `+0x0C` hold the same
marks for tags and securities.

When the report is opened, items at or above these marks are listed as new
items in the saved-report alert. Categories carrying certain flags at `+0x2AB`
of their record are skipped. Accounts of kind 7 are skipped. Securities are
checked only on report types 1, 2, 4, 9, 10, 11, 12, 22, 30, 31, 38 and 40.
When `+0x3C` is 0, Quicken resets the marks to the current values and rewrites
the record instead of alerting.

`+0x1C` is the report group the report is listed under. It is 2 on most
reports, 3 on investing reports and 7 on net worth and balance reports
(likely).

### Component

Component *i* starts at `0x78 + i × 0x15A`. Each component has these fields:

|   Offset | Meaning                                                                                                                                   |
| -------: | ----------------------------------------------------------------------------------------------------------------------------------------- |
|  `+0x00` | Report name, NUL-terminated                                                                                                               |
|  `+0x42` | Header setting / organization code                                                                                                        |
|  `+0x46` | Report type (numeric)                                                                                                                     |
|  `+0x4E` | Option word                                                                                                                               |
|  `+0x52` | Date-range code (below)                                                                                                                   |
|  `+0x56` | Interval / heading-column code                                                                                                            |
|  `+0x5A` | Custom start month/day word                                                                                                               |
|  `+0x5C` | Custom start year word                                                                                                                    |
|  `+0x5E` | Custom end month/day word                                                                                                                 |
|  `+0x60` | Custom end year word                                                                                                                      |
|  `+0x96` | Depends on type: interval of a custom range on types 1 and 2, transfers on type 7                                                         |
|  `+0x9A` | Depends on type: sort on type 4, interval of a custom range on type 29                                                                    |
|  `+0x62` | Second date range, same layout (comparison reports)                                                                                       |
|  `+0x76` | Option flags (`u32`). Bit 0: Cents (no rounding). Alert bits: `0x8000` categories, `0x10000` tags, `0x20000` securities, `0x40000` payees |
|  `+0x7E` | Five item IDs (`u32` each, to `+0x91`); `0xFFFFFFFF` = none                                                                               |
|  `+0x92` | Start of the per-type settings block (below)                                                                                              |
|  `+0x9E` | Per-type setting, not the Cents checkbox                                                                                                  |
|  `+0xAE` | Budget columns (2 = per month)                                                                                                            |
|  `+0xB2` | Advanced-tab transfers on types 4, 13, 14 and 29 (below)                                                                                  |
|  `+0xB6` | Selected budget ID (budget reports)                                                                                                       |
| `+0x112` | Filter block size                                                                                                                         |
| `+0x116` | Saved expand/collapse state ID (0 or `0xFFFFFFFF` = none)                                                                                 |

Report types (`+0x46`) are listed below. A name in parentheses is an
alternative title for the same type.

| Value | Name                                         |  Value | Name                                              |
| ----: | -------------------------------------------- | -----: | ------------------------------------------------- |
|     1 | Net Worth                                    |     28 | Project/Job by Project                            |
|     2 | Account Balances                             |     29 | Income and Expense by Category                    |
|     3 | Balance Sheet                                |     30 | Investment Asset Allocation                       |
|     4 | Transaction                                  |     31 | Portfolio Value and Cost Basis                    |
|     5 | Tax Summary                                  |     32 | Spending by Category                              |
|     6 | Tax Schedule                                 | 34, 35 | VAT Detail, VAT Summary                           |
|     7 | Itemized Categories                          |     36 | Schedule A-Itemized Deduction                     |
|     8 | Missing Checks                               |     37 | Schedule B-Interest and Dividends                 |
|     9 | Investment Transactions                      |     38 | Schedule D-Capital Gains and Losses               |
|    10 | Portfolio Value                              |     39 | GST/PST                                           |
|    11 | Capital Gains                                |     40 | Investing Activity                                |
|    12 | Investment Income                            |     42 | Spending by Payee                                 |
|    13 | Cash Flow                                    |     43 | Income and Expense by Payee                       |
|    14 | Summary (menu: Banking Summary)              |     44 | Income and Expense Comparison by Payee            |
|    15 | Profit and Loss Statement                    |     45 | Current Spending vs. Average Spending by Payee    |
|    16 | Project/Job by Business Tag                  |     46 | Current Spending vs. Average Spending by Category |
|    17 | Payroll                                      |     47 | Itemized Payees                                   |
|    18 | Accounts Receivable (Uncleared transactions) |     52 | Schedule E                                        |
|    19 | Accounts Payable (Unprinted checks)          |     53 | Cash Flow (business)                              |
|    20 | Current Budget                               |     54 | Cash Flow Comparison (business)                   |
|    21 | Historical Budget                            |     55 | Itemized Tags                                     |
|    22 | Investment Performance                       |     56 | Maturity Dates for Bonds and CDs                  |
|    23 | Cash Flow Comparison                         |     57 | Maximum Account Balances (FBAR)                   |
|    24 | Income and Expense Comparison by Category    |     58 | Investment Partnership Report                     |
|    25 | Profit and Loss Comparison                   |     59 | Income by Security                                |
|    26 | Tax Schedule (for export to TurboTax)        |     62 | Tax Loss Harvesting Report                        |
|    27 | Schedule C                                   |        |                                                   |

Valid types are 1 to 63. Types 33, 41, 48 to 51, 60, 61 and 63 have no known
name. An Investment Performance definition uses the 409-byte filter block with
an account group and empty category and tag groups.

Date-range codes (`+0x52`) are:

|    Value | Range                            |
| -------: | -------------------------------- |
|        2 | Year to date                     |
|        3 | Last month                       |
|       23 | Last 12 months                   |
| `0xffff` | Custom; dates at `+0x5A`–`+0x60` |

With code `0xffff`, bit `0x0004` of the option word `+0x4E` marks Custom to
date. The range then ends today, and the stored end date is stale (one
confirmed report).

Interval code 18 is Month on some report types and Year on others
(unverified). Organization code 2 is Cash-flow basis on cash-flow reports, and
code 10 is Sort by Account/Date on itemized-category reports.

The Cents (no rounding) checkbox is bit 0 of `+0x76` on every report type.

The per-type settings block starts at `+0x92`, and its layout depends on the
report type. It ends in a `u16` column-visibility mask followed by one `u32`
column width per column, in character units. A clear mask bit hides that
column. For example, `0xDFFF` over 14 columns shows 13.

The column mask is at these offsets:

| Report type               | Mask at | Words            |
| ------------------------- | ------- | ---------------- |
| 4 Transactions            | `+0xB6` | from `+0xBA`     |
| 9 Investment Transactions | `+0xA6` | 14, from `+0xA8` |
| 11 Capital Gains          | `+0x9E` | 11, from `+0xA0` |

So `+0xB6` is the selected budget ID only on budget reports.

Transfers (`+0xB2`) on types 4, 13, 14 and 29:

| Value | Transfers              |
| ----: | ---------------------- |
|     0 | Include all            |
|     1 | Exclude all            |
|     2 | Exclude self-transfers |
|     3 | Exclude internal       |

Types 7 and 32 store transfers elsewhere.

On a custom date range, the interval word `+0x56` is `0xFFFF`, and the
interval is in the settings block: `+0x96` on types 1 and 2, `+0x9A` on
type 29. Codes: 1 = None, 5 = Month, 6 = Quarter, 8 = Year.

On type 4, `+0x9A` is the sort: 3 = Date/Account, 2 = Account/Date.

On types 13, 14 and 29, `+0x92` holds subcategories: 2 = Show all,
6 = Hide all.

The account list's direction depends on the report type, not on the
selection. Types 9, 14 and 29 store the selected accounts. Types 2, 4 and 47
store the unselected ones, even when one account is selected. Category
selections are always stored as exclusions.

### Filter block

The block is 153 bytes (`0x99`) plus twice the sum of the 16 group capacities.
The last byte is a zero pad. Its fields are:

|  Offset | Meaning                                                                    |
| ------: | -------------------------------------------------------------------------- |
| `+0x0C` | Exclude mask: bit *g* set = group *g* lists excluded entries               |
| `+0x10` | Set mask: bit *g* set = group *g* has been set                             |
| `+0x24` | 16 group capacities, `i16`, always a multiple of 64                        |
| `+0x44` | 16 group used-slot counts, `i16`: highest used slot plus one               |
| `+0x98` | Group entity arrays in group order, `u16` entries, 2 × capacity bytes each |

A group with no entries has capacity 0. Within a group's used slots, `0xffff`
marks a removed entry, and 0 is a real value (cleared status 0 = not cleared,
investment action 0 = none). Slots beyond the used count hold 0. The used count
is the highest filled slot plus one, not the number of selected entities,
because removed entries can sit below it.

Groups are numbered as follows:

| Value | Contents                           | Value | Contents            |
| ----: | ---------------------------------- | ----: | ------------------- |
|     0 | Account handles                    |     8 | Security types      |
|     1 | Category handles (`0x080` catalog) |     9 | Security groups     |
|     2 | Securities                         |    10 | Category groups     |
|     3 | Tags                               |    11 | Security assets     |
|     4 | Cleared status                     |    12 | Payees              |
|     5 | Deposit or payment                 |    13 | Businesses          |
|     6 | Tag sub-classes                    |    14 | Unused              |
|     7 | Investment actions                 |    15 | Unused              |

Groups 0, 1 and 3 are seen in files. Group 4 holds status values, and group 7
holds investment action codes. Group 10 holds category group IDs. The
remaining groups are not seen.

The mask bit works the same way for every group: bit 0 for accounts, bit 1 for
categories, bit 3 for tags, and so on.

- Clear: the group lists the selected entries.
- Set: the group lists the excluded entries, and every other entry is selected.

Every observed populated category group has bit 1 set. A category created after
the report was saved is in neither kind of list, so it is selected under an
exclusion list and not selected under an inclusion list.

Status checks are stored in the masks:

- Group 4 lists the ticked statuses: 0 = Not cleared, 1 = Newly cleared,
  2 = Reconciled. With no list, all three are ticked.
- Bit 7 of `+0x0C` clear with group 7 holding `0` means only rows with no
  investment action.
- Bits 13 and 14 clear in `+0x10` mean the Businesses group and the unused
  group 14 were never set.
- Reports upgraded from before Quicken 13 have bit 15 set in both words.

A report whose filter has a category group selection has group 10 filled. That
array makes the block longer than a block with only accounts and categories.

## Folders (`0x11c`)

Each `0x11c` record is one saved-report folder, 332 bytes. Its fields are:

| Offset | Type    | Field                                                  |
| -----: | ------- | ------------------------------------------------------ |
|   `+0` | u32     | Record ID                                              |
|   `+8` | char[]  | Folder name, NUL-terminated                            |
|  `+52` | u32     | Flag, meaning unknown                                  |
|  `+56` | u32     | Number of reports in the folder                        |
| `+212` | u32[30] | Saved-report record IDs (`0x120`), the first `+56` set |

A new folder holding two new reports adds one `0x11c` record listing exactly
those two `0x120` IDs.

## Open questions

See [open questions](open-questions.md#saved-reports).
