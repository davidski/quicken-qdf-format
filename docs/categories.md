# Categories

Category names and metadata are stored in the type `0x080` catalog, whose
item size is 850 bytes. Text references point to the type `0x000` string pool.

| Record  |   Offset |           Width | Meaning                                                                                                                                                           |
| ------- | -------: | --------------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0x080` |  `+0x00` |             u32 | Catalog handle                                                                                                                                                    |
| `0x080` |  `+0x04` |  u8, low nibble | Category type on records with ID `0x1000` or higher: 0 income, 1 expense. A sub-category holds its top-level category's type. See [category type](#category-type) |
| `0x080` |  `+0x05` |        variable | Null-terminated display name                                                                                                                                      |
| `0x080` | `+0x2A9` |  u8, low nibble | 0 top-level income, 1 top-level expense, 2 sub-category. The 2 matches a colon in the name                                                                        |
| `0x080` | `+0x2A9` | u8, mask `0x20` | Tax-related (probable). Set on every category that has a tax line, and on some without one                                                                        |
| `0x080` | `+0x2A9` | u8, mask `0x40` | Unknown                                                                                                                                                           |
| `0x080` | `+0x2AA` |              u8 | Depth: 0 top level, 1 for `A:B`, 2 for `A:B:C`. Equals the number of colons in the name                                                                           |
| `0x080` | `+0x2AB` | u8, mask `0x01` | Groups the category with investment categories in the Category List. Set only on Quicken's internal categories. See [internal categories](#internal-categories)   |
| `0x080` | `+0x2AB` | u8, mask `0x02` | Marks a category that Quicken created (probable). Always set together with `0x01`. See [internal categories](#internal-categories)                                |
| `0x080` | `+0x2AB` | u8, mask `0x80` | Hidden in the Category List when set. Built-in categories can also be hidden                                                                                      |
| `0x080` | `+0x2AD` |             u16 | Tax-line reference (`value >> 4`). `0x0000` and `0xFFFF` mean none                                                                                                |
| `0x080` | `+0x2B0` |             u32 | Description string ID. Resolve through the string pool                                                                                                            |
| `0x080` | `+0x32A` |             u16 | Group key                                                                                                                                                         |

A sub-category stores no parent ID. Its parent is the category named by the
text before the last colon in the display name. In files seen, every
sub-category has an existing parent.

The group key is the `+0x00` ID of a type `0x146` category group record.
Zero means no group. The layout and the group names used by budgets are in
[budgets](budgets.md#category-group-0x146). Category groups are not type
`0x07f` records. That type is the [tag catalog](tags.md).

## Category type

The type at `+0x04` (its catalog family) is 0 for income and 1 for expense.
Quicken's default income categories, such as Salary and Interest Inc, hold 0,
and the expense defaults hold 1. On a top-level category it always equals the
low nibble of `+0x2A9`. A sub-category repeats its top-level category's type at
`+0x04`, while its `+0x2A9` low nibble is 2. So `+0x04` alone gives the type of
every category.

Value 2 is also valid but has not been seen. Other values are invalid. One
file seen had a single record with type 3 and a generated name of the form
`ACCT_<n>`. It is left over from an incomplete operation, not a real category.

Example (invented): a category `Travel:Ferry` has `+0x04` = 1 (expense, from
`Travel`), `+0x2A9` = `0x02` and `+0x2AA` = 1. A tax-related top-level income
category has `+0x04` = 0 and `+0x2A9` = `0x20`.

## New sub-categories

A new sub-category copies `+0x04` and the group key from its parent. Its
`+0x2A9` is 2 (`0x22` with a tax line), its `+0x2AA` is its depth, and it gets a
description string. When a category gets its first sub-categories, its `+0x2AC`
becomes 2 and Quicken adds a hidden placeholder sub-category named `ZZZZZ` after
them, with `+0x2AC` 4 and the parent's description. Every category with
sub-categories in the files seen has one. Bytes `+0x336` to `+0x33A` vary, and
are zero on some new categories (meaning unknown).

## Internal categories

The catalog also holds the categories that Quicken uses for investment income,
gains and charges, such as `_DivInc`, `_IntInc`, `_RlzdGain`, `_UnrlzdGain`,
`_LT CapGnDst`, `_ST CapGnDst` and `_IntExp`. They are ordinary `0x080`
category records with IDs at or above `0x1000`. Investment register rows refer
to them at `+0x4E` (see
[investment row fields by action](transactions.md#investment-row-fields-by-action)).

Quicken creates all 17 with a file's first investment account, in this
order: `_IntInc`, `_DivInc`, `_UnrlzdGain`, `_RlzdGain`, `_IntExp`,
`_LT CapGnDst`, `_ST CapGnDst`, `_Accrued Int`, `_Accrued Int TaxFree`,
`_IntIncTaxFree`, `_DivIncTaxFree`, `_MT CapGnDst`, `_EmpStkOptInc`,
`_EmpStkOptIncSpouse`, `_QualDivInc`, `_ESPP Self Income` and
`_ESPP Spouse Income`. `_IntExp` and the two `_Accrued Int` categories are
expense categories, and the rest are income.

Quicken creates them hidden (`+0x2AB` mask `0x80`) with bits `0x01` and `0x02`
of `+0x2AB` set.

Quicken also has internal categories for retirement-plan paycheck lines and
withdrawals: `_401Contrib`, `_401EmployerContrib`, `_401ContribSpouse`,
`_401EmployerContribSpouse`, `_401Withdrawal`, `_401WithdrawalPenalty`,
`_401WithdrawalSpouse`, `_401WithdrawalPenaltySpouse`, `_401FedWithheld`,
`_401FedWithheldSpouse`, `_401StateWithheld` and `_401StateWithheldSpouse`.
They have the same two bits. When Quicken creates each of them is not
documented.

Quicken sets bits `0x01` and `0x02` together, and only on internal categories
that it creates. If an internal category already exists by name without them,
Quicken adds both bits to it. The bits mean:

- `0x01`: the Category List groups the category with investment categories,
  apart from business, personal and rental income and expense.
- `0x02`: the category is Quicken's own. When Quicken copies a category into a
  new record, the copy keeps `0x01` but loses `0x02` and the hidden bit. The
  meaning of `0x02` is **probable**: no visible effect of it is known.

Internal category names start with `_`, but the prefix is not a reliable test.
A file can also hold categories whose names start with `_` and that have
neither bit, such as older names (`_Int Income NT`, `_Long CapGnDst`) and
user-created ones. Some of those are visible. Test the bits, not the name.

## Tax-line labels

The category record stores only the numeric tax-line reference, not its
label. The label text comes from `TAX.SCD`, a plain-text file in the Quicken
program installation directory (not the data directory).

- Encoding: ASCII or Windows-1252, with CRLF line endings.
- Entry lines match `^\s*(\d+)\s+\S{3}\s+(.+?)\s*$`: a decimal reference, a
  three-character code, then the label.
- The first entry for a reference is the one to use. Other lines, such as
  `End`, are not entries.
- The first letter of the code is the entry's level: `S` section, `P` part, `L`
  line. A label such as `Section:Part:Line` is built from the entries above it.
- The second letter is a flag (`Y` or not). The third is one of `N`, `A`, `C`
  or `P`. The meaning of the second and third letters is unknown.
- A line whose reference is 0 or 1 has no code.

Example (invented lines):

```text
101  LNN Sample income line
101  LNN Sample repeated line
End
```

A category with `0x080` `+0x2AD` value `0x0650` has reference `0x065` (101).
Its label is `Sample income line`, the first entry for 101.

## Open questions

See [open questions](open-questions.md#categories).
