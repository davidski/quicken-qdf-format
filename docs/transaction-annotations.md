# Transaction notes, flags and attachments

A register transaction's note, flag and attachments are records that share
the transaction ref: the `u32` at `+0` of its `0x0f7` register record.

```text
0x0f7 register record (ID = txn ref)
 |-- 0x113 note and flag        ID = txn ref
 `-- 0x14e attachment list      ID = txn ref
       `-- entry attachment ID --> 0x14d attachment metadata
                                     `-- stored path --> Attach/Txn/<%08X ref>/<name>
```

A `0x113` or `0x14e` record's `+0x00` holds the transaction ref; match on
that field. A `0x14d` record's `+0x00` holds the attachment ID and its
`+0x008` the transaction ref.

Integers are little-endian. Text is Windows-1252, NUL-terminated.

**Date:** 4 bytes: day `u8`, month `u8`, year − 1900 `u16`.

Follow-up alerts set in the notes-and-flags dialog are stored outside the
`.QDF` file.

## Note and flag (`0x113`)

One variable-length record per transaction whose note or flag was ever saved.
Length is `0x55` + note length.

| Offset  | Size    | Field                                                  |
| ------- | ------- | ------------------------------------------------------ |
| `+0x00` | 4       | Transaction ref                                        |
| `+0x04` | 4       | Has note: 1 when the note is non-empty                 |
| `+0x08` | 4       | Flagged: nonzero when flagged                          |
| `+0x0c` | 4       | Flag colour (below); 0 when not flagged                |
| `+0x10` | 4       | Note length in bytes, at most 2,000                    |
| `+0x14` | 0x40    | Unknown; zero in all observed records                  |
| `+0x54` | len + 1 | Note text, NUL-terminated                              |

Read `+0x0c` only when `+0x08` is nonzero: unflagged records also store 0,
which is Red.

### Flag colour

| Value | Colour | Status     |
| ----: | ------ | ---------- |
|     0 | Red    | unverified |
|     1 | Yellow | unverified |
|     2 | Green  | observed   |
|     3 | Blue   | unverified |
|     4 | White  | unverified |

## Attachment list (`0x14e`)

One record per transaction with attachments, in `0x80`-byte slots. Types
`0x14f` and `0x150` hold the same list for two other transaction kinds
(unverified).

| Offset      | Size | Field                        |
| ----------- | ---- | ---------------------------- |
| `+0x00`     | 4    | Transaction ref              |
| `+0x04`     | 4    | Attachment count *n*         |
| `+0x80 × i` | 0x80 | Entry *i*, for *i* = 1..*n*  |

Entry:

| Offset  | Size | Field                                    |
| ------- | ---- | ---------------------------------------- |
| `+0x00` | 4    | Attachment ID (the `0x14d` record ID)    |
| `+0x04` | 4    | Attachment date                          |
| `+0x08` | 4    | Unknown; observed 1                      |

## Attachment metadata (`0x14d`)

Fixed size `0x600`.

| Offset   | Size  | Field                                                                                          |
| -------- | ----- | ---------------------------------------------------------------------------------------------- |
| `+0x000` | 4     | Attachment ID                                                                                  |
| `+0x004` | 4     | Item type; 1 = transaction (`Txn` folder)                                                      |
| `+0x008` | 4     | Parent ref (the transaction ref)                                                               |
| `+0x00c` | 4     | Attach type (below)                                                                            |
| `+0x010` | 4     | Description string ID ([string pool](strings.md)); 0 = none                                    |
| `+0x014` | 0x105 | Stored path, e.g. `...\Attach\Txn\0000001A\receipt03152025_1.pdf`                              |
| `+0x119` | 0x401 | Cloud location; empty for local files                                                          |
| `+0x51a` | 4     | File extension string ID, e.g. `pdf`                                                           |
| `+0x522` | 4     | Flags: bit 0 = encrypted (the attachment stream is encrypted); bits 1–2 = location (0 = local) |
| `+0x526` | 4     | Attachment date                                                                                |
| `+0x52a` | 4     | Second date; equal to `+0x526` when observed; role unverified                                  |
| `+0x53b` | 0x64  | Original file name, e.g. `Receipt.pdf`                                                         |

There is no MIME type field; only the extension string.

Attach type, also the stored file-name prefix:

| Value | Prefix    | Meaning      |
| ----: | --------- | ------------ |
|     1 | `Stmnt`   | Statement    |
|     2 | `Check`   | Check        |
|     3 | `receipt` | Receipt      |
|     4 | `Invce`   | Invoice      |
|     5 | `Cnfrm`   | Confirmation |
|     6 | `Wrnty`   | Warranty     |
|     7 | `Other`   | Other        |

## Attachment streams

Attachment bytes are inside the data file, one CFB stream per attachment
under the `Attach` storage. The stored path's leading `...\` is the container
root:

```text
Attach/Txn/<%08X ref>/<prefix><MMDDYYYY>_<n>.<ext>
Attach/Txn/0000001A/receipt03152025_1.pdf
```

The folder is the parent transaction ref as eight upper-case hex digits
(ref 26 is `0000001A`). `<MMDDYYYY>` is the attachment date and `<n>` counts
from 1. The decrypted content is the original file, uncompressed. Images are
unverified.

## Open questions

- Flag colours other than Green.
- `0x14e` entry `+0x08`, `0x14d` `+0x52a`, and the `0x14f`/`0x150` variants.
- Cloud-only attachments (location ≠ 0).
