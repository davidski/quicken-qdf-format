# Container

A `.QDF` data file is a Microsoft Compound File Binary (CFB) version 4
container with 4,096-byte sectors and 64-byte mini-sectors.

## Streams

| CFB path    | Type    | Contents                                                                                       |
| ----------- | ------- | ---------------------------------------------------------------------------------------------- |
| `.QDF`      | stream  | Paged datastore. [Directory](directory.md) lists its record types                              |
| `.IDX`      | stream  | Register index and register display order. See [below](#register-index-idx)                    |
| `.QEL`      | stream  | Online-services and downloaded-transaction data                                                |
| `.QPH`      | stream  | Security price history. See [securities](securities.md#price-history-qph)                      |
| `.QTX`      | stream  | Tax Planner data                                                                               |
| `Attach`    | storage | Attachment files. See [transaction annotations](transaction-annotations.md#attachment-streams) |
| `KMS`       | storage | AWS KMS-related key-management section                                                         |
| `KMS/KRBDP` | stream  | AWS KMS metadata, including the Quicken Cloud user ID. See [sign-in](sign-in.md)               |
| `KMS/KUN`   | stream  | Quicken ID sign-in email. See [sign-in](sign-in.md)                                            |

A file may omit streams. `Attach` is empty when there are no attachments.
[Sign-in](sign-in.md) describes the `KMS` streams only as far as it needs
them. [`.QEL`](#online-store-qel) is described below, except for its page-level
layout and the field order within an entry. [`.QTX`](#tax-planner-qtx) is also
described below, and it is not paged. None of the other streams is a
4,112-byte paged datastore. Their lengths are not multiples of that page size.

## Paged datastore (`.QDF`)

The `.QDF` stream is not another CFB container. It is a sequence of 4,112-byte
(`0x1010`) pages. Page count varies by file.

| Page   | File header    | Page prefix    | Payload         | Payload length |
| ------ | -------------- | -------------- | --------------- | -------------: |
| 0      | `0x000..0x260` | `0x260..0x280` | `0x280..0x1010` |          3,472 |
| Others | none           | `0x000..0x020` | `0x020..0x1010` |          4,080 |

The ranges in this table are byte offsets from the start of each page, and the
end offset is excluded. The page header starts at the beginning of the payload.
Record field offsets are relative to the start of the record body.

### Page header

Every payload starts with:

|  Offset | Width | Meaning                                           |
| ------: | ----: | ------------------------------------------------- |
| `+0x00` |     4 | Physical page index, equal to the page's position |
| `+0x04` |     2 | Page kind                                         |
| `+0x06` |     2 | Flags                                             |
| `+0x10` |   n/a | Kind-specific content                             |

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
| 11   | Rows, 136 bytes each. Unused capacity is zero-filled                                                                                |

List entries name rows by their position in the row table, counting from 1.
Rows are kept in register-reference order, but references have gaps, so a
row's number and its reference usually differ.

A list header is eight `u32`:

| Field | Meaning                                                           |
| ----: | ----------------------------------------------------------------- |
|     0 | Payload bytes per entry, 4                                        |
|     1 | Entry size, 5                                                     |
|     2 | Live entry count                                                  |
|     3 | Capacity                                                          |
|     4 | Maximum capacity, `0x7FFFFFFF`                                    |
|     5 | Growth step, 8                                                    |
|     6 | Unused slots at the end of the table                              |
|     7 | Head of the chain of freed slots inside the used range (0 = none) |

In a freshly built index the unused slots equal the capacity minus the row
count. For example, an index of 7 rows at capacity 8 has 1 unused slot. The
row header's sixth `u32` is the same count for rows, its seventh is the head of
the freed-row chain, and its last, 481, is the number of 136-byte rows in
64 KiB. Quicken does not check the unused-slot counts when it loads a trusted
index.

With capacity *n*, the stream is `288 + 161 × n` bytes.
The sections are packed in order: each list's header followed by its entries,
then the row header and the rows. A table with every row slot used is valid.

To raise the capacity, lay out the sections again at the new size, keep every
list entry and row, and update the capacity fields. Quicken adds the growth
step (8) to the current capacity, so the capacity need not be a multiple of 8.
For example, it grows 8 to 16 and 23 to 31. File validation lays the table out
again at a size of its own. Any capacity at or above the row count is valid.

Below capacity 24, the stream is shorter than 4,096 bytes and is stored in the
compound file's mini stream. From capacity 24, it is a regular stream. Moving
it there takes three steps:

- Write it to newly allocated sectors and point its directory entry at them.
- Free its mini sectors in the miniFAT.
- Reduce the root entry's mini-stream size to the end of the last mini sector
  still in use.

This move is a rule of the compound-file container, not of `.IDX` itself.

Writers rewriting `.IDX` may leave each row's `+0x54` pointer as zero.

A row is the five key blobs of the `0x0f7` register record followed by 14
cached record pointers. Every field before `+0x50` is a copy of register-record
bytes: key 0 at `+0x00` (4 bytes), key 1 at `+0x04` (16 bytes, the record's
first 16 bytes), key 2 at `+0x14` (20 bytes, the record's `+0x10` to `+0x23`),
key 3 at `+0x28` (20 bytes: the security reference at `+0x85`, then the
record's first 16 bytes) and key 4 at `+0x3C` (20 bytes: the payee ID at
`+0x63`, then the record's `+0x06` to `+0x15`). Row `+0x4A` to `+0x4F` therefore
copy record `+0x10` to `+0x15`, the start of the row's cloud sync ID. They are
zero only because that ID is zero on rows never synced.

Each row has these fields:

| Row offset                | Type        | Field                                                                          |
| ------------------------- | ----------- | ------------------------------------------------------------------------------ |
| `+0x00`, `+0x04`, `+0x2C` | u32         | Register reference                                                             |
| `+0x08`, `+0x30`          | u16         | Account catalog handle (as `0x0f7 +0x04`)                                      |
| `+0x0A`, `+0x32`, `+0x40` | u8, u8, u16 | Register date: day, month, year − 1900                                         |
| `+0x0E`, `+0x36`, `+0x44` | i32         | Register sort key (`0x0f7 +0x0A`)                                              |
| `+0x28`                   | u32         | Security reference (`0x0f7 +0x85`), 0 for non-investment rows                  |
| `+0x3C`                   | u32         | Payee [string](strings.md) ID (`0x0f7 +0x63`). Changes with the row's payee    |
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
| 1    | Account (the `u16` handle at `0x0f7` `+0x04`, unsigned), date, sort key, register reference: the register display order                                                                                                |
| 2    | Bytes `+0x10` to `+0x23` of the register record (the cloud sync ID), compared as an unsigned byte string, ascending. Equal keys are not ordered further, so ties depend on insertion history. All-zero keys come first |
| 3    | Security reference (row `+0x28`, unsigned), then account, date, sort key, register reference. Rows with no security (0) come first, in register order                                                                  |
| 4    | Payee string ID, then date. Equal keys are not ordered further, so the order of ties varies                                                                                                                            |

Lists 2 and 4 are not unique, and equal keys have no defined order. Quicken's
own files differ in the order of ties, and Quicken accepts any order. A reader
must not rely on it, and a writer may store ties in any order.

### Cache digest

`.IDX` is a cache of the `0x0f7` rows. It is used only when it matches a
digest stored in the database: a [`0x0fa`](record-index.md#index-digest-0x0fa-56-bytes)
record whose `+0x04` is `0x0f7` and whose `+0x08` holds the MD5 of the `.IDX`
sections. The sections are hashed at their table sizes, with unused capacity
included, in this order: list header *n* then list entries *n* for *n* = 0 to
4, then the row header and the rows. For the usual contiguous layout this is
the MD5 of everything after the 96-byte pair table.

Quicken writes the digest record whenever it saves the index and removes it
while it checks the cache as the file opens. When the digest is missing, zero
or does not match, the index is rebuilt from the `0x0f7` rows and the stored
`.IDX` is ignored. When it matches, the stream is used as stored, with no
further checks. A writer that changes register rows must therefore either
write a correct `.IDX` with a matching digest, or make sure no matching digest
remains, for example by zeroing it. Both choices are valid. A file with a
matching digest computed by a writer opens with its `.IDX` used as written. A
file with a zero digest opens with `.IDX` rebuilt from the register rows.

When the cache is used, the date copies and lists 1 and 3 must agree with the
`0x0f7` rows, and each `+0x50` pointer must resolve to its row's slot. See
[register dates](transactions.md#register-dates) for the other fields that
carry a register date.

## Online store (`.QEL`)

`.QEL` is plaintext and is a paged store of its own, unrelated to the
datastore. It holds online-services state, such as institution and branding
lists, bill-payment records, online security details and data-sync tokens.
Downloaded bank transactions are stored in the datastore, not here.

- **Pages.** 1,024 bytes. The stream length is a multiple of 1,024, never of
  4,112.
- **Page 0.** A 558-byte header followed by zero padding. The first 16 `u32`
  words hold the characters `VALIDAT1`, one per word, at words 1, 4, 5, 6, 8,
  10, 12 and 14. Word 15 is `0xFFFFFFFF`. Words 0, 3, 7, 9, 11 and 13, and the
  words at `+0x40` to `+0x48`, vary with the store's size and are not
  documented.
- **Version banner.** At `+0x5C`, a 100-byte NUL-terminated ASCII field. A new
  store reads `QEL 1.22  Created on YYYYMMDD HH:MM:SS` (two spaces before
  `Created`). After Validate and Repair rebuilds the store, it reads
  `QEL 1.22 Rebuilt (OK) on YYYYMMDD HH:MM:SS`. `(DL)` in place of `(OK)`
  probably marks a rebuild that lost data (unverified).
- **Records.** Each record has a 16-bit type, a 32-bit key, a description of at
  most 148 characters and a body of at most 3,072 bytes. The key text starts
  with `*` for type 0, with one byte (the type minus `0x43`) for types 900 to
  962, and otherwise with `@` and the type as four uppercase hex digits. The
  description follows.
- **Entries.** Each entry starts with a length byte that does not count
  itself, then index byte `0x31` and a key string that begins with `0x80`. It
  ends with `ff ff`. Field order after the key and the page-level layout are
  not documented.

Validate and Repair checks and rebuilds the store. A file written by an older
Quicken kept a separate index for the store. A current file has no such stream.

### Data-sync tokens (type `0x40F`)

Type `0x40F` records hold online data-sync tokens. The description is one of
two forms:

- Account scope: the account reference, right-aligned in 10 digits, a space and
  a code.
- Institution and user scope: the [BID](accounts.md#financial-institution-id-bid),
  the user ID (at most 64 characters), a space and a code.

The code is the sync request tag minus 7 for tags 201, 422, 480, 540, 560, 570
and 615, and the tag itself otherwise. Institution and user scope is used for
tags 170, 480, 540 and 560, which give codes 170, 473, 533 and 553.

## Tax Planner (`.QTX`)

`.QTX` holds Tax Planner scenarios. It is plaintext and is not a paged
datastore. It is a flat little-endian dump with no per-record headers:

| Offset  | Size                 | Content                                              |
| ------- | -------------------- | ---------------------------------------------------- |
| `0x00`  | 4                    | Version stamp                                        |
| `0x04`  | 3 × *cells* × 4      | Cell arrays for scenarios 0, 1 and 2                 |
| next    | 6 × *rate struct*    | Tax-rate structs: year A then year B, per scenario   |

The last two hex digits of the stamp change with the layout. The meaning of the
leading digits is not documented.

| Stamp        | Cells per scenario | Rate struct | Stream length |
| ------------ | -----------------: | ----------: | ------------: |
| `0x20252602` |                291 |   760 bytes |         8,056 |
| `0x20242502` |                291 |   692 bytes |         7,648 |
| `0x20242501` |                283 |   656 bytes |         7,336 |

Quicken for Windows 27.1 writes `0x20252602`. Quicken also reads `0x20242502`
but replaces that layout's rate structs with its defaults. Any other stamp
probably makes Quicken discard the stream and start from defaults
(unverified).

**Cells.** One `u32` per Tax Planner cell, in a fixed table order. Cell names
have forms such as `F1040_FilingStatus`, `SchedC_…`, `SLTax_SelfNextPay`,
`W4Allow_SelfNextPay` and `TaxPmt_EstTaxApril`. A date cell uses the usual
4-byte date: day `u8`, month `u8`, year − 1900 `u16`. The 8 cells added after
the 283-cell layout are the estimated-tax payments and their paid flags (cells
283 to 290). The three scenarios are probably Base, Alt 1 and Alt 2. The
scaling of other cell values is not documented.

**Rate struct.** The table shows the 656-byte layout. Later layouts add fields.

| Offset   | Type               | Content                                                           |
| -------- | ------------------ | ----------------------------------------------------------------- |
| `+0x000` | `u32`              | Bracket count (7)                                                 |
| `+0x004` | `u32[7]`           | Marginal rates as percent × 100                                   |
| `+0x024` | 5 × `u32[7]`       | Bracket limits in cents (six limits, then 0), per filing status   |
| `+0x138` | `u32`, `u32[2]`    | Count, then the two alternative minimum tax rates (percent × 100) |
| `+0x174` | `f64[…]`, `u32[…]` | Rate factors (4-byte aligned), then dollar limits in cents        |

Year A and year B hold two consecutive tax years of federal tables. The filing
status order is probably single, married filing jointly, married filing
separately, head of household and qualifying widow(er) (unverified). When
Tax Planner has never been used, every cell is zero except the next-pay dates,
and the structs hold the default tables.

## QPH price history

The `.QPH` price-history layout is in [securities](securities.md#price-history-qph).

## Files beside the data file

Quicken writes log files next to the data file. They are not part of the
CFB container, and a reader of the data file does not need them. Their names
come from the data file's base name (`Example` for `Example.QDF`):

| File                    | Contents                                                             |
| ----------------------- | -------------------------------------------------------------------- |
| `<base>OFXLOG.DAT`      | Log of OFX sessions (One Step Update, Direct Connect)                |
| `<base>OFXOLD.DAT`      | The previous OFX log, after rotation                                 |
| `<base>_SyncLog.dat`    | Log of Quicken cloud sync requests and responses                     |
| `<base>_SyncLog<n>.dat` | Rotated sync logs, starting at `1`. Sync logs rotate at about 50 MiB |

The OFX and sync logs are encrypted by Quicken and can hold account numbers, balances
and transactions. Quicken recreates them when they are deleted.

## Open questions

See [open questions](open-questions.md#container).
