# Categories

Category names and metadata are stored in the type `0x080` catalog. The
catalog item size is 850 bytes. Multibyte values are little-endian, and text
references point to the type `0x000` string pool.

| Record  |   Offset |           Width | Meaning                                                                      |
| ------- | -------: | --------------: | ---------------------------------------------------------------------------- |
| `0x080` |  `+0x00` |             u32 | Catalog handle                                                               |
| `0x080` |  `+0x05` |        variable | Null-terminated display name                                                 |
| `0x080` | `+0x2AB` | u8, mask `0x80` | Hidden in the Category List when set; built-in categories can also be hidden |
| `0x080` | `+0x2AD` |             u16 | Tax-line reference (`value >> 4`); `0x0000` and `0xFFFF` mean none           |
| `0x080` | `+0x2B0` |             u32 | Description string ID; resolve through the string pool                       |
| `0x080` | `+0x32A` |             u16 | Group key                                                                    |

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
- The meaning of the three-character code is unknown.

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
