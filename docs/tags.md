# Tags

Tag entries are 135-byte records of type `0x07f`.

| Offset | Width | Meaning |
| -----: | ----: | ------- |
| `+0x00` | 4 | Tag handle |
| `+0x04` | variable | Null-terminated tag name |
| `+0x41` | variable | Optional null-terminated description; empty when absent |
| `+0x83` | 1 | Bit `0x01`: hidden in the Tag List when set |

The description is stored inline in the record. See [record index](record-index.md)
for record storage and [directory](directory.md) for the type listing.
