# Container

A `.QDF` data file is a Microsoft Compound File Binary (CFB) version 4
container with 4,096-byte sectors and 64-byte mini-sectors.

## Streams

| CFB path    | Type    | Contents                                                                                       |
| ----------- | ------- | ---------------------------------------------------------------------------------------------- |
| `.QDF`      | stream  | Paged datastore; all record types in [directory](directory.md)                                 |
| `.IDX`      | stream  | Register index and register display order; see [below](#register-index-idx)                    |
| `.QEL`      | stream  | Online-services and downloaded-transaction data                                                |
| `.QPH`      | stream  | Security price history; see [securities](securities.md#price-history-qph)                      |
| `.QTX`      | stream  | Tax Planner data                                                                               |
| `Attach`    | storage | Attachment files; see [transaction annotations](transaction-annotations.md#attachment-streams) |
| `KMS`       | storage | AWS KMS-related key-management section                                                         |
| `KMS/KRBDP` | stream  | AWS KMS metadata; carries the Quicken Cloud user ID, see [sign-in](sign-in.md)                 |
| `KMS/KUN`   | stream  | Quicken ID sign-in email; see [sign-in](sign-in.md)                                            |

A file may omit streams. `Attach` is empty when there are no attachments.
The `KMS` streams are described only as far as [sign-in](sign-in.md) needs.
The internal layout of `.QTX` is not documented, and `.QEL` is described
only [in outline](#online-store-qel). None of the other streams is a 4,112-byte
paged datastore: their lengths are not multiples of that page size.

## Paged datastore (`.QDF`)

The `.QDF` stream is not another CFB container. It is a sequence of 4,112-byte
(`0x1010`) pages. Page count varies by file.

| Page   | File header    | Page prefix    | Payload         | Payload length |
| ------ | -------------- | -------------- | --------------- | -------------: |
| 0      | `0x000..0x260` | `0x260..0x280` | `0x280..0x1010` |          3,472 |
| Others | none           | `0x000..0x020` | `0x020..0x1010` |          4,080 |

The ranges in this table are byte offsets relative to the start of each page.
They exclude the end offset. Page headers start at the beginning of the payload. Record
fields are relative to the start of the record body.

### Page header

Every payload starts with:

|  Offset | Width | Meaning                                         |
| ------: | ----: | ----------------------------------------------- |
| `+0x00` |     4 | Physical page index; equals the page's position |
| `+0x04` |     2 | Page kind                                       |
| `+0x06` |     2 | Flags                                           |
| `+0x10` |   n/a | Kind-specific content                           |

Page 0's payload also holds the page size (`0x1010`) at `+0x14` and the page
count at `+0x18`.

Page kinds and slot layout are in [record index](record-index.md).

## Register index (`.IDX`)

`.IDX` is plaintext. It holds one row per register transaction and five
ordered lists of those rows. The register's display order comes from this
stream, not from the order of slots in `.QDF`.

The stream starts with 12 `(u32 offset, u32 size)` pairs:

| Pair | Section                                                                                                                             |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------- |
| 0–4  | List headers, 32 bytes each                                                                                                         |
| 5–9  | Entries of lists 0–4, 5 bytes each: `u8` live flag (1), `u32` 1-based row number in the row table (not a register reference)        |
| 10   | Row header, 32 bytes: `u32` 0, 136, 136, capacity, 8, unused rows at the end of the table, the head of the freed-row chain (0), 481 |
| 11   | Rows, 136 bytes each; unused capacity is zero-filled                                                                                |

List entries name rows by their position in the row table, counting from 1.
Rows are kept in register-reference order, but references have gaps, so a
row's number and its reference usually differ.

A list header is eight `u32`:

|  Field | Meaning                                                                    |
| -----: | -------------------------------------------------------------------------- |
|      0 | Payload bytes per entry, 4                                                 |
|      1 | Entry size, 5                                                              |
|      2 | Live entry count                                                           |
|      3 | Capacity                                                                   |
|      4 | Maximum capacity, `0x7FFFFFFF`                                             |
|      5 | Growth step, 8                                                             |
|      6 | Unused slots at the end of the table                                       |
|      7 | Head of the chain of freed slots inside the used range; 0 = none           |

In a freshly built index the unused slots equal the capacity minus the row
count, so a 7-row file at capacity 8 holds 1. The row header's sixth `u32` is
the same count for rows, its seventh is the head of the freed-row chain, and
its last, 481, is the number of 136-byte rows in 64 KiB. Quicken does not check
the two counters when it loads a trusted index.

With capacity *n*, the stream is `288 + 161 × n` bytes.
The sections are packed in order: each list's header followed by its entries,
then the row header and the rows. A table with every row slot used is valid.

Capacity can be raised by re-laying the sections at the new size, with every
list and row kept and the capacity fields updated.

Below capacity 24, the stream is shorter than 4,096 bytes and is stored in the
compound file's mini stream. From capacity 24, it is a regular stream. Moving
it there means:

- writing it to newly allocated sectors, with its directory entry pointing at
  them,
- freeing its mini sectors in the miniFAT,
- reducing the root entry's mini-stream size to the end of the last mini
  sector still in use.

Writers rewriting `.IDX` may leave each row's `+0x54` pointer as zero.

A row is the five key blobs of the `0x0f7` register record followed by 14
cached record pointers. Every field before `+0x50` is a copy of register-record
bytes: key 0 at `+0x00` (4 bytes), key 1 at `+0x04` (16 bytes, the record's
first 16 bytes), key 2 at `+0x14` (20 bytes, the record's `+0x10` to `+0x23`),
key 3 at `+0x28` (20 bytes) and key 4 at `+0x3C` (20 bytes).

Each row has these fields:

| Row offset                | Type        | Field                                                                          |
| ------------------------- | ----------- | ------------------------------------------------------------------------------ |
| `+0x00`, `+0x04`, `+0x2C` | u32         | Register reference                                                             |
| `+0x08`, `+0x30`          | u16         | Account catalog handle (as `0x0f7 +0x04`)                                      |
| `+0x0A`, `+0x32`, `+0x40` | u8, u8, u16 | Register date: day, month, year − 1900                                         |
| `+0x0E`, `+0x36`, `+0x44` | i32         | Register sort key (`0x0f7 +0x0A`)                                              |
| `+0x28`                   | u32         | Security reference (`0x0f7 +0x85`); 0 for non-investment rows                  |
| `+0x3C`                   | u32         | Payee [string](strings.md) ID (`0x0f7 +0x63`); changes with the row's payee    |
| `+0x50`                   | u32         | [Record pointer](record-index.md#record-pointers) to the `0x0f7` register slot |
| `+0x54`                   | u32         | Record pointer to the companion slot, or 0                                     |
| `+0x60`                   | u32         | Record pointer to the split-line (`0x0b3`) slot on split rows, or 0            |
| `+0x68`                   | u32         | Record pointer to the `0x128` slot on split rows, or 0                         |

The 14 record pointers run from `+0x50` to `+0x87`, one per type of the
register family: `0x0f7`, `0x0f8`, `0x0b1`, `0x0b2`, `0x0b3`, `0x0b4`, `0x128`,
`0x0b5`, `0x0b6`, `0x0f9`, `0x113`, `0x123`, `0x127`, `0x14e`. A nonzero pointer
resolves to a slot tagged with its type whose body begins with the row's own
reference. Most are 0 in a rewritten index.

Each list is ordered by these keys:

| List | Order                                                                                                                                                                                                                  |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0    | Register reference                                                                                                                                                                                                     |
| 1    | Account, date, sort key, register reference: the register display order                                                                                                                                                |
| 3    | Security reference (row `+0x28`, unsigned), then account, date, sort key, register reference. Rows with no security (0) come first, in register order                                                                  |
| 2    | Bytes `+0x10` to `+0x23` of the register record (the cloud sync ID), compared as an unsigned byte string, ascending. Equal keys are not ordered further, so ties depend on insertion history. All-zero keys come first |
| 4    | Payee string ID, then date; equal keys are not ordered further, so the order of ties varies                                                                                                                            |

### Cache digest

`.IDX` is a cache of the `0x0f7` rows. It is used only when it matches a
digest stored in the database: a [`0x0fa`](record-index.md#index-digest-0x0fa-56-bytes)
record whose `+0x04` is `0x0f7` and whose `+0x08` holds the MD5 of the `.IDX`
sections. The sections are hashed at their table sizes, with unused capacity
included, in this order: list header *n* then list entries *n* for *n* = 0 to
4, then the row header and the rows. For the usual contiguous layout this is
the MD5 of everything after the 96-byte pair table.

The digest record is removed once it has been checked. When the digest is
missing or does not match, the index is rebuilt from the `0x0f7` rows and the
stored `.IDX` is ignored. When it matches, the stream is used as stored, with
no further checks. A writer that changes register rows must therefore either
write a correct `.IDX` with a matching digest, or make sure no matching digest
remains, for example by zeroing it.

When the cache is used, the date copies and lists 1 and 3 must agree with the
`0x0f7` rows, and each `+0x50` pointer must resolve to its row's slot. See
[register dates](transactions.md#register-dates) for the other fields that
carry a register date.

## Online store (`.QEL`)

`.QEL` is plaintext and is a paged store of its own, unrelated to the
datastore.

- **Pages.** 1,024 bytes. The stream length is a multiple of 1,024, never of
  4,112.
- **Page 0.** The first 64 bytes are 16 `u32` words. Eight of them (words 1, 4,
  5, 6, 8, 10, 12 and 14) each hold one ASCII character, and in that order they
  spell `VALIDAT1`. Word 15 is `0xFFFFFFFF`. Words 0, 3, 7, 9, 11 and 13 vary
  with the file's size and are probably counts or page pointers (unverified).
- **Version banner.** At `+0x60`, NUL-terminated ASCII, for example `1.22
  Rebuilt (OK) on 20250101 12:00:00`. The date is that of the last Validate and
  Repair. A store that was never rebuilt probably reads `Created on` and a date
  instead of the status text (unverified).
- **Data pages.** They begin with link words (such as `01000000 ffffffff`),
  which suggests linked or tree pages. Records carry tag bytes such as `fa 31
  xx`. The saved institution login pairs (`040F` + BID + login) live here, see
  [sign-in](sign-in.md).
- **Records.** A record is keyed by a type (a 16-bit value) and a 32-bit key.

The page and record layouts are not documented. Validate and Repair checks and
rebuilds the store. A file written by an older Quicken kept a separate index for
it, and a current file has no such stream.

## QPH price history

The `.QPH` price-history layout is in [securities](securities.md#price-history-qph).

## Files beside the data file

Quicken writes log files next to the data file. They are not part of the
CFB container, and a reader of the data file does not need them. Their names
come from the data file's base name (`Example` for `Example.QDF`):

| File                    | Contents                                                                 |
| ----------------------- | ------------------------------------------------------------------------ |
| `<base>OFXLOG.DAT`      | Log of OFX sessions (One Step Update, Direct Connect)                    |
| `<base>OFXOLD.DAT`      | The previous OFX log, after rotation                                     |
| `<base>_SyncLog.dat`    | Log of Quicken cloud sync requests and responses                         |
| `<base>_SyncLog<n>.dat` | Rotated sync logs, starting at `1`. The sync log rotates at about 50 MiB |

Both logs are encrypted by Quicken and can hold account numbers, balances
and transactions. Quicken recreates them when they are deleted.

## Open questions

See [open questions](open-questions.md#container).
