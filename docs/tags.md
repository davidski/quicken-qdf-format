# Tags

Each tag is a 135-byte record of type `0x07f`. Type `0x07f` holds only tags.
Category groups are type `0x146` ([budgets](budgets.md#category-group-0x146)).

Each tag record has these fields:

|  Offset |    Width | Meaning                                                 |
| ------: | -------: | ------------------------------------------------------- |
| `+0x00` |        4 | Tag handle                                              |
| `+0x04` | variable | Null-terminated tag name                                |
| `+0x41` | variable | Optional null-terminated description; empty when absent |
| `+0x83` |        1 | Bit `0x01`: hidden in the Tag List when set             |

Register rows and split lines refer to a tag by its handle
([register row](transactions.md#register-row-0x0f7) `+0x52`, split line `+0x04`).
For record storage, see [record index](record-index.md). For the type listing,
see [directory](directory.md).
