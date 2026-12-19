# String pool

Payee, category, memo and other text fields in records hold `u32` string IDs.
The text itself lives in the string pool, which is made of records of type
`0x000`.

## Records

Each string is a type-`0x000` record in a slot tagged `0x8000`. An ordinary
leaf chain with 12-byte entries indexes the slots (see
[record index](record-index.md)). The leaf record ID is the string ID. Each
string fits in one slot.

|  Offset | Width | Meaning                                                                                                |
| ------: | ----: | ------------------------------------------------------------------------------------------------------ |
| `+0x00` |     4 | String ID; equals the leaf record ID                                                                   |
| `+0x04` |     4 | Text hash; see [hash](#hash)                                                                           |
| `+0x08` |     2 | Usage count, never zero; see [usage count](#usage-count). An unreferenced string can keep a count of 1 |
| `+0x0A` |   n/a | Text, NUL-terminated                                                                                   |

- **Encoding:** Windows-1252. The five bytes the code page leaves unassigned
  (`0x81`, `0x8D`, `0x8F`, `0x90` and `0x9D`) map to the Unicode code points
  with the same values.
- **IDs:** dense from 1.
- **Interned:** no two IDs hold the same text. When a field changes to a new
  text, it points at a new string record. The old record may remain with no
  references.
- **Category marker:** a leading `=` is part of the stored text.
- **Control characters:** text may contain CR, LF or tab.

A tag-`0x8000` slot can also appear on a kind-6 page. No leaf points at it,
and it does not follow this layout. It is not part of the pool.

## Hash

The hash at `+0x04` is the XOR of the text's full 4-byte words. The remaining
1–3 bytes are XORed into bytes 1–3 of the result, not bytes 0–2. No seed is
involved, so the hash depends on the text only.

```text
hash = 00 00 00 00
for each full word w:     hash ^= w
for tail byte i (0..2):   hash[1 + i] ^= tail[i]
```

Examples: `Bond` → `42 6f 6e 64`, and `CD` → `00 43 44 00`.

## Usage count

Each register row adds one to the count of its payee string and of its memo
string. A transfer pair is two rows, so it adds two. Deleting a row removes
one. Memorized transactions add uses too.

A split-line memo (line `+0x08`) also counts. Quicken adds more than one per
new line: a QIF import of one line leaves its memo at 2, and typing one line
leaves it at 3, because the memorized copy adds uses too. A writer should add
at least 1 for each split-line memo it writes, so the count never falls below
a recount.

The count is an interning count, not an exact reference count:

- Adding text that already exists raises the count of the existing string and
  reuses its ID. New text starts at 1.
- Removing a use lowers the count but never writes 0. The count stops at 1,
  so an unreferenced string keeps 1.
- Re-adding identical text raises the count with no new reference.
- Validate and Repair recounts references in the register rows, split lines,
  accounts, securities, and scheduled and memorized transactions. It only
  raises a count. It never lowers one.
- Some record types reference strings but are not recounted. The stored count
  is therefore often higher than a recount, and never lower.

Treat the count as at least the number of known references.

## Sentinel `0xFFFFFFFF`

Record fields can hold `0xFFFFFFFF` as a string ID, but no pool record has that
ID. It reads as the text `N/A`, which is a fixed text and not a lookup into the
pool. Some files also store `N/A` under an ordinary pool ID, which is a
coincidence. Treat `0xFFFFFFFF` as "no string".

Two other cases read as empty text: ID 0, and any ID with no pool record. A
valid file has no pool record keyed 0 or `0xFFFFFFFF`.

Text over 512 characters cannot be stored. A field that tried to hold such
text carries `0xFFFFFFFF`.

## Open questions

See [open questions](open-questions.md#string-pool).
