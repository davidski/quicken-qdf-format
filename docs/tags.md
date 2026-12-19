# Tags

Tag entries are 135-byte records of type `0x07f`.

|  Offset |    Width | Meaning                                                 |
| ------: | -------: | ------------------------------------------------------- |
| `+0x00` |        4 | Tag handle                                              |
| `+0x04` | variable | Null-terminated tag name                                |
| `+0x41` | variable | Optional null-terminated description; empty when absent |
| `+0x83` |        1 | Bit `0x01`: hidden in the Tag List when set             |

Type `0x07f` holds only tags. Category groups are type `0x146`
([budgets](budgets.md#category-group-0x146)).

The description is stored inline in the record. For record storage, see
[record index](record-index.md). For the type listing, see
[directory](directory.md).
