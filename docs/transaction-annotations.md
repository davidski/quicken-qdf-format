# Transaction notes, flags and attachments

A register transaction's note, flag and attachments are stored in separate
records that share the transaction ref, the `u32` at `+0x00` of its `0x0f7`
register record.

```text
0x0f7 register record (ID = txn ref)
 |-- 0x113 note and flag        ID = txn ref
 `-- 0x14e attachment list      ID = txn ref
       `-- entry attachment ID --> 0x14d attachment metadata
                                     `-- stored path --> Attach/Txn/<%08X ref>/<name>
```

To find a transaction's records, match its ref against `+0x00` of the `0x113`
and `0x14e` records. In a `0x14d` record, `+0x00` holds the attachment ID and
`+0x008` holds the transaction ref.

Integers are little-endian. Text is Windows-1252, NUL-terminated. A date is
4 bytes: day `u8`, month `u8`, year − 1900 `u16` (see
[data types](data-types.md)).

Follow-up alerts set in the notes-and-flags dialog are stored outside the
`.QDF` file.

## Status

- **Note and flag:** confirmed on a file in which one transaction has a
  37-byte note and a Green flag. Its `0x113` record is 122 bytes (`0x55` + 37),
  with the fields as in the table below and `+0x14` to `+0x53` zero.
- **Empty records:** a `0x113` record can exist with no note and no flag. It is
  85 bytes, all zero apart from the transaction ref. A file can hold
  many such records and no other `0x113` record.
- **Attachments:** the `0x14e`, `0x14d` and stream layouts are confirmed on a
  file with one PDF attached to one transaction.
- **Unverified:** flag colors other than Green, several attachments on one
  transaction, image attachments, and the `0x14f` and `0x150` variants.

## Note and flag (`0x113`)

One variable-length record per transaction whose note or flag was ever saved.
Length is 85 (`0x55`) bytes plus the note length.

| Offset  | Size    | Field                                  |
| ------- | ------- | -------------------------------------- |
| `+0x00` | 4       | Transaction ref                        |
| `+0x04` | 4       | Has note: 1 when the note is non-empty |
| `+0x08` | 4       | Flagged: nonzero when flagged          |
| `+0x0C` | 4       | Flag color (below). 0 when not flagged |
| `+0x10` | 4       | Note length in bytes, at most 2,000    |
| `+0x14` | 64      | Unknown. Zero in all observed records  |
| `+0x54` | len + 1 | Note text, NUL-terminated              |

Read `+0x0C` only when `+0x08` is nonzero. Unflagged records also store 0,
which is Red.

### Flag color

The `+0x0C` field holds one of these colors:

| Value | Color  | Status     |
| ----: | ------ | ---------- |
|     0 | Red    | unverified |
|     1 | Yellow | unverified |
|     2 | Green  | observed   |
|     3 | Blue   | unverified |
|     4 | White  | unverified |

## Attachment list (`0x14e`)

One record per transaction with attachments, in 128-byte (`0x80`) slots. Types
`0x14f` and `0x150` hold the same list for two other transaction kinds
(unverified).

| Offset      | Size | Field                        |
| ----------- | ---- | ---------------------------- |
| `+0x00`     | 4    | Transaction ref              |
| `+0x04`     | 4    | Attachment count *n*         |
| `+0x80 × i` | 128  | Entry *i*, for *i* = 1..*n*  |

Each entry has these fields:

| Offset  | Size | Field                                                                                            |
| ------- | ---- | ------------------------------------------------------------------------------------------------ |
| `+0x00` | 4    | Attachment ID (the `0x14d` record ID)                                                            |
| `+0x04` | 4    | Date added (the `0x14d` `+0x52A` date)                                                           |
| `+0x08` | 4    | Flags, a copy of the `0x14d` `+0x522` flags: bit 0 = encrypted, bits 1–2 = location. Observed: 1 |

## Attachment metadata (`0x14d`)

Fixed size 1,536 bytes (`0x600`).

| Offset   | Size  | Field                                                                                          |
| -------- | ----- | ---------------------------------------------------------------------------------------------- |
| `+0x000` | 4     | Attachment ID                                                                                  |
| `+0x004` | 4     | Item type. 1 = transaction (`Txn` folder)                                                      |
| `+0x008` | 4     | Parent ref (the transaction ref)                                                               |
| `+0x00C` | 4     | Attach type (below)                                                                            |
| `+0x010` | 4     | Description string ID ([string pool](strings.md)). 0 = none                                    |
| `+0x014` | 261   | Stored path, e.g. `...\Attach\Txn\0000001A\receipt03152025_1.pdf`                              |
| `+0x119` | 1,025 | Cloud location. Empty for local files                                                          |
| `+0x51A` | 4     | File extension string ID, e.g. `pdf`                                                           |
| `+0x522` | 4     | Flags: bit 0 = encrypted (the attachment stream is encrypted), bits 1–2 = location (0 = local) |
| `+0x526` | 4     | Attachment date (the date used in the stored file name)                                        |
| `+0x52A` | 4     | Date added, the day the record was created. Copied to the `0x14e` entry at `+0x04`             |
| `+0x53B` | 100   | Original file name, e.g. `Receipt.pdf`                                                         |

There is no MIME type field, only the extension string.

Each attach type value also selects the stored file-name prefix:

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

Attachment bytes are inside the data file, one stream per attachment under
the `Attach` storage of the CFB container (see [container](container.md)). The
stored path's leading `...\` is the container root, so the stream path is:

```text
Attach/Txn/<%08X ref>/<prefix><MMDDYYYY>_<n>.<ext>
Attach/Txn/0000001A/receipt03152025_1.pdf
```

The folder is the parent transaction ref as eight upper-case hex digits
(ref 26 is `0000001A`). `<MMDDYYYY>` is the attachment date and `<n>` counts
from 1. The stream content is the original file, uncompressed. This is
unverified for images.

## Open questions

See [open questions](open-questions.md#transaction-notes-flags-and-attachments).
