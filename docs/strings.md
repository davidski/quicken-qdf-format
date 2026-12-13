# String pool

Payee, category, memo and other text fields in records hold `u32` string IDs.
The text lives in records of type `0x000`, the string pool.

## Records

Strings are type-`0x000` records: slots tagged `0x8000`, indexed by an
ordinary leaf chain with 12-byte entries (see [record index](record-index.md)). The leaf
record ID is the string ID. Each string fits in one slot.

| Offset | Width | Meaning                                                                           |
| -----: | ----: | --------------------------------------------------------------------------------- |
|   `+0` |     4 | String ID; equals the leaf record ID                                              |
|   `+4` |     4 | Unknown; hash-like, not a standard checksum. Values repeat across different texts |
|   `+8` |     2 | Count, never zero; probably a reference count (unverified)                        |
|  `+10` |   n/a | Text, NUL-terminated                                                              |

- **Encoding:** Windows-1252. The five unassigned bytes map to the same code
  point.
- **IDs** are dense from 1.
- **Interned:** no two IDs hold the same text.
- **Category marker:** a leading `=` is part of the stored text.
- Texts may contain CR, LF or tab.

A tag-`0x8000` slot can also appear on a kind-6 page. No leaf points at it and
it does not follow this layout; it is not part of the pool.

## Sentinel `0xFFFFFFFF`

Record fields use `0xFFFFFFFF` as a string ID. No pool record has that ID.
Quicken shows the text of ID 2047 (`0xFFFFFFFF & 0x7FF`) for it; whether that
is masking or a coincidence is unverified. Treat the ID as "no string".

## Open questions

- The `+4` field.
- Whether `+8` is a reference count.
