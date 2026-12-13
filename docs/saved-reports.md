# Saved reports

Saved (memorized) report definitions are type `0x120`. Integers are
little-endian; fields marked "word" are `u16`.

## Record

Variable length. The 466-byte (`0x1d2`) item size is a minimum; `+0x14` holds
the full size.

```text
saved report
|-- 0x78-byte report header
|-- N × 0x15a-byte components
`-- N filter blocks
```

### Header

| Offset | Meaning                       |
| -----: | ----------------------------- |
| `0x00` | Report ID                     |
| `0x10` | Component count *N*           |
| `0x14` | Full record size              |

### Component

Component *i* starts at `0x78 + i × 0x15a`.

|   Offset | Meaning                            |
| -------: | ---------------------------------- |
|  `+0x00` | Report name, NUL-terminated        |
|  `+0x42` | Header setting / organization code |
|  `+0x46` | Report type (numeric)              |
|  `+0x4a` | Option word                        |
|  `+0x52` | Date-range code (below)            |
|  `+0x56` | Interval / heading-column code     |
|  `+0x5a` | Custom start month/day word        |
|  `+0x5c` | Custom start year word             |
|  `+0x5e` | Custom end month/day word          |
|  `+0x60` | Custom end year word               |
|  `+0x96` | Advanced-tab transfers code        |
|  `+0x9a` | Advanced-tab subcategories code    |
|  `+0x9e` | Cents (no rounding) checkbox       |
| `+0x112` | Filter block size                  |

Date-range codes:

|     Code | Range                            |
| -------: | -------------------------------- |
|        2 | Year to date                     |
|        3 | Last month                       |
|       23 | Last 12 months                   |
| `0xffff` | Custom; dates at `+0x5a`–`+0x60` |

Interval code 18 is Month on some report types and Year on others
(unverified). Organization code 2 is Cash-flow basis on cash-flow reports;
code 10 is Sort by Account/Date on itemized-category reports.

`+0x9e`: 1 = checked, 0 = unchecked on most report types. Transaction reports
invert it: 0 = checked.

`+0x96` and `+0x9a` values depend on the report type. One example: on
cash-flow table reports, transfers 1 = Exclude internal and subcategories
5 = Hide all.

### Filter block

Size is 153 bytes plus twice the sum of the 16 group capacities. Some blocks
carry an extra trailer of unknown content.

|           Offset | Meaning                            |
| ---------------: | ---------------------------------- |
| `+0x0c`, `+0x10` | Status-filter words                |
|          `+0x18` | 16 group capacities                |
|          `+0x98` | Group entity arrays, `u16` entries |

Empty entity slots hold `0` or `0xffff`.

| Group | Contents                           |
| ----: | ---------------------------------- |
|     6 | Account handles                    |
|     7 | Category handles (`0x080` catalog) |
|     9 | Tags (unverified)                  |

Other groups are unknown. How a populated category group is applied
(include selected, exclude selected, include all) depends on the report type.

## Open questions

- Most component words and the filter trailer.
- Report type number to name mapping.
- Width of each group capacity entry.
