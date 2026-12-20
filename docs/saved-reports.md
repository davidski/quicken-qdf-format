# Saved reports

Saved (memorized) report definitions are type `0x120`. Integers are
little-endian, and fields marked "word" are `u16`.

## Record

Variable length. The 466-byte (`0x1d2`) item size is a minimum, and `+0x14` holds
the full size.

### Storage

- Each report is stored whole in one [record slot](record-index.md#slots),
  with no continuation link, even at about 1.9 KB in files seen.
- The slot body is the full `+0x14` size, trailing zeros included. The index
  entry length equals `+0x14`.
- The type's [index leaves](record-index.md#index-leaves-kind-8) use 12-byte
  entries, so there are no sequence versions. No other record type is keyed to
  `0x120`. The filters are inline.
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

|  Offset | Meaning                     |
| ------: | --------------------------- |
| `+0x00` | Report ID                   |
| `+0x04` | Next catalog handle at save |
| `+0x10` | Component count *N*         |
| `+0x14` | Full record size            |
| `+0x3C` | Next record ID at save time |

`+0x3C` is the record ID Quicken would have assigned next when the report was
saved. Accounts with an ID at or above it were created later. Viewed as saved,
an account selection never includes them. `+0x04` is the same mark for the
account and category catalog: categories with a handle at or above it were
created after the report was saved.

`+0x1C` is the report group the report is listed under. It is 2 on most
reports, 3 on investing reports and 7 on net worth and balance reports
(likely).

### Component

Component *i* starts at `0x78 + i × 0x15A`.

|   Offset | Meaning                                              |
| -------: | ---------------------------------------------------- |
|  `+0x00` | Report name, NUL-terminated                          |
|  `+0x42` | Header setting / organization code                   |
|  `+0x46` | Report type (numeric)                                |
|  `+0x4E` | Option word                                          |
|  `+0x52` | Date-range code (below)                              |
|  `+0x56` | Interval / heading-column code                       |
|  `+0x5A` | Custom start month/day word                          |
|  `+0x5C` | Custom start year word                               |
|  `+0x5E` | Custom end month/day word                            |
|  `+0x60` | Custom end year word                                 |
|  `+0x96` | Advanced-tab transfers code                          |
|  `+0x9A` | Advanced-tab subcategories code                      |
|  `+0x9E` | Cents (no rounding) checkbox (most types; see below) |
|  `+0xAE` | Budget columns (2 = per month)                       |
|  `+0xB6` | Selected budget ID (budget reports)                  |
| `+0x112` | Filter block size                                    |

Report type `9` (`0x09`) identifies Investment Transactions, report type
`11` (`0x0b`) identifies Capital Gains, report type `22` (`0x16`) identifies
Investment Performance and report type `40` identifies Investment Activity
(unverified). An Investment Performance definition uses the 409-byte filter
block with an account group and empty category and tag groups.

Date-range codes:

|     Code | Range                            |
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

`+0x9E`: 1 = checked, 0 = unchecked on most report types. Transaction reports
invert it: 0 = checked.

The end of the settings block depends on the report type. A `u16` mask word is
followed by words at a `u32` stride, starting at a type-dependent offset. The
meaning of the mask and the words is unknown.

| Report type               | Mask at | Words            |
| ------------------------- | ------- | ---------------- |
| 4 Transactions            | `+0xB6` | from `+0xBA`     |
| 9 Investment Transactions | `+0xA6` | 14, from `+0xA8` |
| 11 Capital Gains          | `+0x9E` | 11, from `+0xA0` |

So `+0x9E` is not the Cents checkbox on Capital Gains or Investment
Transactions reports, and `+0xB6` is the selected budget ID only on budget
reports.

`+0x96` and `+0x9A` values depend on the report type. For example, on
cash-flow table reports, transfers (`+0x96`) 1 = Exclude internal, and
subcategories (`+0x9A`) 5 = Hide all.

### Filter block

Size is 153 bytes (`0x99`) plus twice the sum of the 16 group capacities. The
last byte is a zero pad.

|  Offset | Meaning                                                                    |
| ------: | -------------------------------------------------------------------------- |
| `+0x0C` | Exclude mask: bit *g* set = group *g* lists excluded entries               |
| `+0x10` | Set mask: bit *g* set = group *g* has been set                             |
| `+0x24` | 16 group capacities, `i16`, always a multiple of 64                        |
| `+0x44` | 16 group used-slot counts, `i16`: highest used slot plus one               |
| `+0x98` | Group entity arrays in group order, `u16` entries, 2 × capacity bytes each |

A group with no entries has capacity 0. Within a group's used slots, `0xffff`
marks a removed entry and 0 is a real value (cleared status 0 = not cleared,
investment action 0 = none). Slots beyond the used count hold 0. The used count
is the highest filled slot plus one, not the number of selected entities,
since removed entries can sit below it.

Group numbers:

| Group | Contents                           | Group | Contents            |
| ----: | ---------------------------------- | ----: | ------------------- |
|     0 | Account handles                    |     8 | Security types      |
|     1 | Category handles (`0x080` catalog) |     9 | Security groups     |
|     2 | Securities                         |    10 | Category groups     |
|     3 | Tags                               |    11 | Security assets     |
|     4 | Cleared status                     |    12 | Payees              |
|     5 | Deposit or payment                 |    13 | Businesses          |
|     6 | Tag sub-classes                    |    14 | Unused              |
|     7 | Investment actions                 |    15 | Unused              |

Groups 0, 1 and 3 are seen in files. Group 4 holds status values and group 7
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

- Bit 4 of `+0x0C` clear with group 4 holding `0` means only rows that are not
  cleared. Bit 4 set with no list means all statuses.
- Bit 7 of `+0x0C` clear with group 7 holding `0` means only rows with no
  investment action.
- Bits 13 and 14 clear in `+0x10` mean the Businesses group and the unused
  group 14 were never set.
- Reports upgraded from before Quicken 13 have bit 15 set in both words.

A report whose filter has a category group selection has group 10 filled. That
array makes the block longer than a block with only accounts and categories.

## Open questions

See [open questions](open-questions.md#saved-reports).
