# String pool

Payee, category, memo and other text fields in records hold `u32` string IDs.
The text lives in records of type `0x000`, the string pool.

## Records

Strings are type-`0x000` records in slots tagged `0x8000`. An ordinary leaf
chain with 12-byte entries indexes them (see [record index](record-index.md)).
The leaf record ID is the string ID. Each string fits in one slot.

|  Offset | Width | Meaning                                                                                             |
| ------: | ----: | --------------------------------------------------------------------------------------------------- |
| `+0x00` |     4 | String ID; equals the leaf record ID                                                                |
| `+0x04` |     4 | Text hash; see [below](#hash)                                                                       |
| `+0x08` |     2 | Usage count, never zero; see [below](#usage-count). An unreferenced string can keep a count of 1    |
| `+0x0A` |   n/a | Text, NUL-terminated                                                                                |

- **Encoding:** Windows-1252. The five unassigned bytes map to the same code
  point.
- **IDs:** dense from 1.
- **Interned:** no two IDs hold the same text. A field that changes to a new
  text points at a new string record, and the old record may remain with no
  references.
- **Category marker:** a leading `=` is part of the stored text.
- **Control characters:** text may contain CR, LF or tab.
- **Usage count:** see [below](#usage-count).

A tag-`0x8000` slot can also appear on a kind-6 page. No leaf points at it and
it does not follow this layout. It is not part of the pool.

## Hash

`+0x04` is the XOR of the text's full 4-byte words, with the remaining 1–3 bytes
XORed into bytes 1–3 (not 0–2). No seed is involved, so it depends on the
text only.

```text
hash = 00 00 00 00
for each full word w:     hash ^= w
for tail byte i (0..2):   hash[1 + i] ^= tail[i]
```

Examples: `Bond` → `42 6f 6e 64`, and `CD` → `00 43 44 00`.

## Usage count

Each register row adds one to its payee and memo strings, so a transfer pair
adds two. Deleting a row removes one. Memorized transactions add uses too.

The count is an interning count, not an exact reference count:

- Adding text that already exists raises the count of the existing string and
  reuses its ID. New text starts at 1.
- Removing a use lowers the count but never writes 0. The count stops at 1,
  so an unreferenced string keeps 1.
- Re-adding identical text raises the count with no new reference.
- Validate and Repair recounts references in the register rows, split lines,
  accounts, securities, and scheduled and memorized transactions. It only
  raises a count. It never lowers one.
- Some record types reference strings but are not recounted. Counts are
  therefore often higher than the recount, and never lower.

A reader should treat the count as at least the number of known references.

## Sentinel `0xFFFFFFFF`

Record fields can hold `0xFFFFFFFF` as a string ID, but no pool record has that
ID. It reads as the text `N/A`. This is a fixed text and not a lookup into the
pool. The same text is also stored under pool ID 2047, which is a coincidence.
Treat the ID as "no string".

Two other IDs are special. ID 0 reads as empty text. Any ID with no pool
record reads as empty text. A valid file has no pool record keyed 0 or
`0xFFFFFFFF`. Text over 512 characters cannot be stored, and a field that
tried to hold it carries `0xFFFFFFFF`.

## Open questions

See [open questions](open-questions.md#string-pool).
