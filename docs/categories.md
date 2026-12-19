# Categories

Category names and metadata are stored in the type `0x080` catalog. The
catalog item size is 850 bytes. Multibyte values are little-endian, and text
references point to the type `0x000` string pool.

| Record  |   Offset |           Width | Meaning                                                                                                                  |
| ------- | -------: | --------------: | ------------------------------------------------------------------------------------------------------------------------ |
| `0x080` |  `+0x00` |             u32 | Catalog handle                                                                                                           |
| `0x080` |  `+0x04` |  u8, low nibble | Category type on records with ID `0x1000` or higher: 0, 1 or 2 are valid. Which of 0 and 1 is income is unverified       |
| `0x080` |  `+0x05` |        variable | Null-terminated display name                                                                                             |
| `0x080` | `+0x2A9` |  u8, low nibble | Sub-category marker: 2 for a sub-category, matching a colon in the name. Top-level values are 0 (income) and 1 (expense) |
| `0x080` | `+0x2AB` | u8, mask `0x80` | Hidden in the Category List when set; built-in categories can also be hidden                                             |
| `0x080` | `+0x2AD` |             u16 | Tax-line reference (`value >> 4`); `0x0000` and `0xFFFF` mean none                                                       |
| `0x080` | `+0x2B0` |             u32 | Description string ID; resolve through the string pool                                                                   |
| `0x080` | `+0x32A` |             u16 | Group key                                                                                                                |

A sub-category stores no parent ID. Its parent is the category named by the
text before the last colon in the display name. In files seen, every
sub-category has an existing parent.

The group key is the `+0x00` ID of a type `0x146` category group record.
Zero means no group. The layout and the group names used by budgets are in
[budgets](budgets.md#category-group-0x146). Category groups are not type
`0x07f` records. That type is the [tag catalog](tags.md).

These layouts were observed in Quicken Classic for Windows 27.1.69.53. Other
builds may differ.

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
  line. A label such as `Section:Part:Line` is built from the entries above
  it. The second letter is a flag (`Y` or not). The third is one of `N`, `A`,
  `C` or `P`. The meaning of the second and third letters is unknown. A line
  whose reference is 0 or 1 has no code.

Example (invented lines):

```text
101  LNN Sample income line
101  LNN Sample repeated line
End
```

A category with `0x080` `+0x2AD` value `0x0650` has reference `0x065` (101). Its label
is `Sample income line`, the first entry for 101.

## Open questions

See [open questions](open-questions.md#categories).
