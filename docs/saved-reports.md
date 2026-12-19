# Saved reports

Saved (memorized) report definitions are type `0x120`. Integers are
little-endian, and fields marked "word" are `u16`.

## Record

Variable length. The 466-byte (`0x1d2`) item size is a minimum, and `+0x14` holds
the full size.

### Storage

- Each report is stored whole in one [record slot](record-index.md#slots),
  with no continuation link, even at about 1.9 KB.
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

Report type `9` (`0x09`) identifies Investment Transactions and report type
`11` (`0x0b`) identifies Capital Gains.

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
followed by `u32`-stride words, starting at a type-dependent offset. The mask
and the words are of unknown meaning.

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

Size is 153 bytes plus twice the sum of the 16 group capacities. Some blocks
carry an extra trailer of unknown content.

|           Offset | Meaning                            |
| ---------------: | ---------------------------------- |
| `+0x0C`, `+0x10` | Filter flag words (below)          |
|          `+0x18` | 16 group capacities                |
|          `+0x38` | 16 group used-slot counts (below)  |
|          `+0x98` | Group entity arrays, `u16` entries |

Empty entity slots hold `0` or `0xffff`.

The `u16` word at `+0x38 + 2 × group` is the highest filled slot of that group
plus one. It is not the number of selected entities, since empty slots can sit
below it.

| Group | Contents                           |
| ----: | ---------------------------------- |
|     6 | Account handles                    |
|     7 | Category handles (`0x080` catalog) |
|     9 | Tags (unverified)                  |

Other groups are unknown.

Bit 0 of `+0x0C` sets the account group's direction:

- Clear: the group lists the selected accounts.
- Set: the group lists the unselected accounts, and every other account is
  selected.

Bit 1 is set on every observed populated category group, which
then lists the unselected categories. A clear bit 1 has not been observed. The
remaining bits of `+0x0C` and `+0x10` carry the status filter.

## Open questions

See [open questions](open-questions.md#saved-reports).
