# Categories

Category names and metadata are stored in the type `0x080` catalog. The
catalog item size is 850 bytes. Multibyte values are little-endian; text
references point to the type `0x000` string pool.

| Record | Offset | Width | Meaning |
|---|---:|---:|---|
| `0x080` | `+0x00` | u32 | Catalog handle |
| `0x080` | `+0x05` | variable | Null-terminated display name |
| `0x080` | `+0x2AD` | u16 | Tax reference in the upper 12 bits (`value >> 4`); lower four bits are not identified |
| `0x080` | `+0x2B0` | u32 | Description string ID; resolve through the string pool |
| `0x080` | `+0x32A` | u16 | Group key |

The group key references a type `0x07F` record by its `u32` key at `+0`. Type
`0x07F` records are 135 bytes. Referenced records have a null-terminated name
at `+4` (up to 60 bytes) and may have a second null-terminated text field at
`+65` (up to 70 bytes). The meaning of the second field is unverified.

The tax reference is a code, not the line-item label. Its mapping to the
displayed tax-line text is not documented here.

These layouts were observed in Quicken for Windows 27.1.69.53. Other builds
may differ.
