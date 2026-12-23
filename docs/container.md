# Container

A `.QDF` data file is a Microsoft Compound File Binary (CFB) version 4
container with 4,096-byte sectors and 64-byte mini-sectors.

## Streams

The CFB container holds these streams and storages:

| CFB path    | Type    | Contents                                                                                       |
| ----------- | ------- | ---------------------------------------------------------------------------------------------- |
| `.QDF`      | stream  | Paged datastore. [Directory](directory.md) lists its record types                              |
| `.IDX`      | stream  | Register index and register display order. See [below](#register-index-idx)                    |
| `.QEL`      | stream  | Online-services data, including the IDs of downloaded investment transactions                  |
| `.QPH`      | stream  | Security price history. See [securities](securities.md#price-history-qph)                      |
| `.QTX`      | stream  | Tax Planner data                                                                               |
| `Attach`    | storage | Attachment files. See [transaction annotations](transaction-annotations.md#attachment-streams) |
| `KMS`       | storage | AWS KMS-related key-management section                                                         |
| `KMS/KRBDP` | stream  | AWS KMS metadata, including the Quicken Cloud user ID. See [sign-in](sign-in.md)               |
| `KMS/KUN`   | stream  | Quicken ID sign-in email. See [sign-in](sign-in.md)                                            |

A file may omit streams. `Attach` is empty when the file has no attachments.
[Sign-in](sign-in.md) describes the `KMS` streams only as far as this page
needs them. [`.QEL`](#online-store-qel) and [`.QTX`](#tax-planner-qtx) are
described below. `.QEL` is described except for its page-level layout and the
field order within an entry, and `.QTX` is not paged. Apart from `.QDF`,
none of these streams is a 4,112-byte paged datastore, and their lengths are
not multiples of that page size.

## Paged datastore (`.QDF`)

The `.QDF` stream is not another CFB container. It is a sequence of 4,112-byte
(`0x1010`) pages. The page count varies by file.

Page 0 starts with a file header and has a shorter payload than the other
pages:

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

In a freshly built index, the unused slots equal the capacity minus the row
count. For example, an index of 7 rows at capacity 8 has 1 unused slot. The
row header's sixth `u32` gives the same count for rows. Its seventh `u32` is
the head of the freed-row chain. Its last `u32`, 481, is the number of 136-byte
rows that fit in 64 KiB. Quicken does not check the unused-slot counts when it
loads a trusted index.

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

A row holds the five key blobs copied from the `0x0f7` register record,
followed by 14 cached record pointers. Every field before `+0x50` is a copy of
register-record bytes: key 0 at `+0x00` (4 bytes), key 1 at `+0x04` (16 bytes,
the record's first 16 bytes), key 2 at `+0x14` (20 bytes, the record's `+0x10`
to `+0x23`), key 3 at `+0x28` (20 bytes: the security reference at `+0x85`,
then the record's first 16 bytes) and key 4 at `+0x3C` (20 bytes: the payee ID
at `+0x63`, then the record's `+0x06` to `+0x15`). Row `+0x4A` to `+0x4F`
therefore copy record `+0x10` to `+0x15`, the start of the row's cloud sync ID.
They are zero only because that ID is zero on rows that were never synced.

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
own files differ in how they order ties, and Quicken accepts any order. Readers
must not rely on tie order, and writers may store ties in any order.

### Cache digest

`.IDX` is a cache of the `0x0f7` rows. It is used only when it matches a
digest stored in the datastore: a [`0x0fa`](record-index.md#index-digest-0x0fa-56-bytes)
record whose `+0x04` is `0x0f7` and whose `+0x08` holds the MD5 of the `.IDX`
sections. The sections are hashed at their table sizes, with unused capacity
included, in this order: list header *n* then list entries *n* for *n* = 0 to
4, then the row header and the rows. For the usual contiguous layout, this is
the MD5 of everything after the 96-byte pair table.

Quicken writes the digest record whenever it saves the index, and it removes
the record while it checks the cache as the file opens. When the digest is
missing, zero or does not match, Quicken rebuilds the index from the `0x0f7`
rows and ignores the stored `.IDX`. When it matches, Quicken uses the stream as
stored, with no further checks.

A writer that changes register rows has two valid choices. It can write a
correct `.IDX` with a matching digest. Or it can make sure no matching digest
remains, for example by zeroing the digest. A file with a matching digest
opens with its `.IDX` used as written. A file with a zero digest opens with the
`.IDX` rebuilt from the register rows.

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

Type `0x40F` records hold online data-sync tokens. The description takes one of
two forms:

- Account scope: the account reference, right-aligned in 10 digits, a space and
  a code.
- Institution and user scope: the [BID](accounts.md#financial-institution-id-bid),
  the user ID (at most 64 characters), a space and a code.

The code is the sync request tag minus 7 for tags 201, 422, 480, 540, 560, 570
and 615, and the tag itself otherwise. Institution and user scope is used for
tags 170, 480, 540 and 560, which give codes 170, 473, 533 and 553.

## Tax Planner (`.QTX`)

`.QTX` holds the Tax Planner scenarios. Older Quicken versions kept the same
bytes in a separate `<name>.QTX` file beside the data file. The stream is not
paged. It is a flat, little-endian layout with no per-record headers.

Statements in this section are confirmed unless they are marked **probable**
(supported by strong evidence but not directly checked) or **unknown** (not
established). The tables with a Confidence column give the confidence of each
row.

### Layout

The stream has three parts, in this order:

| Offset | Size            | Content                                                              |
| ------ | --------------- | -------------------------------------------------------------------- |
| `0x00` | 4               | Magic and version stamp                                              |
| `0x04` | 3 × *cells* × 4 | Cell arrays for cases 0, 1 and 2, in that order                      |
| next   | 6 × *rate size* | Tax-rate structs: case 0 year A and year B, then case 1, then case 2 |

The stream length is exactly 4 + 3 × *cells* × 4 + 6 × *rate size* bytes.

Three layouts are known. The stamp at `+0x00` identifies each one:

| Value        | Cells per case | Rate struct         | Stream length | Found in               | Read by Quicken                             | Confidence |
| ------------ | -------------: | ------------------- | ------------: | ---------------------- | ------------------------------------------- | ---------- |
| `0x20252602` |            291 | 760 bytes (`0x2F8`) |         8,056 | Current writer         | Accepted, stored rates kept                 | Confirmed  |
| `0x20242502` |            291 | 692 bytes (`0x2B4`) |         7,648 | Not seen               | Accepted, stored rates replaced by defaults | Confirmed  |
| `0x20242501` |            283 | 656 bytes (`0x290`) |         7,336 | Older files in use     | Rejected, stream discarded                  | Confirmed  |

Quicken writes `0x20252602` and reads the stream as follows:

1. It rejects any stamp other than `0x20252602` and `0x20242502` and loads none
   of the stored cells or rates. This is why Quicken discards the older
   stream in files from real use. After a rejection, Tax Planner probably starts
   with empty scenarios and the built-in rates. This has not been confirmed on
   a real file.
2. For `0x20252602`, it reads three 291-cell arrays and six 760-byte rate
   structs, and keeps the stored rates.
3. For `0x20242502`, it reads three 291-cell arrays and six 692-byte rate
   structs. After a successful read, it replaces the year A and year B rates of
   all three cases with the built-in defaults, so the stored rates are dropped.
4. If the read in step 2 fails, it reads the stream again as in step 3, from
   offset 4, and copies the built-in default rates whether or not that read
   succeeds. If that read also fails, it retries with the 283-cell layout:
   three arrays of 283 cells (1,132 bytes each) and six 692-byte rate structs.
   A failed retry is an error. Only an accepted stamp reaches these retries.
   A `0x20242501` stream never does, because step 1 rejects it.

**Version stamp.** The stamp is a plain `u32`, not a date, but it reads as
hexadecimal digits: `2024 25 01` in the files from real use, `2025 26 02` in
the current writer and `2024 25 02` in the older revision that the reader still
accepts. The last two digits step with the layout (01 has 283 cells, 02 has
291), so they are probably a format revision. The leading digits and the middle
`25` or `26` look like a year pair. The writer stamps `2025 26`, but the
built-in tables are the 2024 and 2025 federal tables, so the pair is not simply
the two table years. Its meaning is unknown.

**Writing.** Quicken opens the stream read-write, creates it when it is missing,
and writes the whole layout in one pass without truncating the stream first. A
new file doesn't need a `.QTX` stream: files without Tax Planner data have none.

### Where the stream appears

- Files from real use carried a 7,336-byte `0x20242501` stream. Opening a file
  and running Validate and Repair doesn't rewrite it.
- Opening Tax Planner rewrites the stream in the current layout. One file
  seen held the 8,056-byte `0x20252602` stream after Tax Planner was used.
- Synthetic test files have no `.QTX` stream.
- The stream occupies two 4,096-byte sectors, so it is above the mini-stream
  cutoff.
- Quicken's upgrade message says that all data now lives in one `.QDF`, instead
  of the `.QEL`, `.QPH` and `.QTX` files of earlier versions.

### Scenario cell arrays

Each case holds one `u32` per cell, in the fixed order of Tax Planner's cell
table. The stream stores no cell names or IDs, so a cell's position is its only
key.

- Cases 0, 1 and 2 are the saved scenarios, probably named Base, Alt 1 and
  Alt 2. Cases 3, 4 and 5 (a working copy and temporary copies used by the
  interface) exist only while Quicken runs and are never saved.
- The current layout has 291 cells. The 283-cell layout has the same first 283
  positions and no cells 283 to 290. Whether the older build used the same
  order is unknown. Only the next-pay cells support it.
- Cells 283 to 290 are probably the estimated-tax payments for April, June,
  September and January, followed by four paid flags for the same months.
- The cell table names 257 positions. Positions 212 to 235 and 272 to 281 have
  no name (34 spare positions). Whether they are always zero is unknown.
- The names probably group by these prefixes: `F1040`, `SchedB` to `SchedF`,
  `AMT`, `Exempt`, `Deduct`, `OthInc`, `Adjust`, `TaxCalc` (calculated tax),
  `TaxPmt` (payments and estimated tax), `SLTax` (state and local tax
  withholding), `W4Allow` (W-4 allowance planning) and `Rates`.
- Next-pay dates are at positions 139, 140, 162 and 163. Each is the usual
  4-byte date: day `u8`, month `u8`, year − 1900 as `u16`. In the files from
  real use, all four hold the same date in every case.
- Dollar cells probably hold cents. Input keeps at most two decimal places, and
  amounts are capped at 19,999,999 dollars. Display divides by 100 and rounds
  to whole dollars. Which cells hold dollars, and how percent cells are scaled,
  is unknown.
- A new file has every cell at zero except position 109,
  `SchedC_UnspecifiedExp`, which starts at 1.
- The interface has 61 line labels, such as `Wages` and
  `Federal Withholdings-Self`. Which cell each label shows is unknown.

### Tax-rate structs

Each case holds two rate structs, year A then year B. Within one file, the
three year A structs are identical, and so are the three year B structs. The
built-in defaults hold the published 2024 federal tables in year A and the 2025
tables in year B, and their values match those tables. The field identities in
the table below rest on that match, so most are probable. A stream rewritten by
Tax Planner can hold later tables. One file seen holds the 2025 tables in year A
and the 2026 tables in year B. Where its values differ from the table below in
more than the tax year, the table says so.

- Each struct is a flat run of `u32` and `f64` fields with no padding, so
  doubles are 4-byte aligned.
- Dollar amounts are whole cents in a `u32`. Rates stored as `u32` are
  percent × 100.
- The struct grew from `0x290` to `0x2B4` to `0x2F8` bytes across the three
  layouts. The older files from real use have `0x290`-byte structs, which end
  at `+0x28F`, so they lack the standard-deduction table at `+0x290`.
- The layouts agree up to `+0x27B`. From `+0x27C` the `0x290` struct holds
  different fields from the `0x2F8` struct, so the newer layout does not only
  add fields at the end.

Offsets in the table below are from the start of the struct. On the rows listed
by filing status, the values match the published tables, and only the order of
filing statuses is probable.

| Offset                                 | Type         | Content (year A 2024, year B 2025)                                                                                                                                                                                                                                                                                    | Confidence       |
| -------------------------------------- | ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- |
| `+0x000`                               | `u32`        | Number of tax brackets (7)                                                                                                                                                                                                                                                                                            | Confirmed        |
| `+0x004`                               | `u32[7]`     | Marginal rates as percent × 100: 1000, 1200, 2200, 2400, 3200, 3500, 3700                                                                                                                                                                                                                                             | Confirmed        |
| `+0x020`                               | `u32`        | Zero in both years                                                                                                                                                                                                                                                                                                    | Probable         |
| `+0x024`                               | 5 × `u32[7]` | Bracket upper limits in cents: six limits and a zero terminator per row. Rows in order single, married filing jointly, married filing separately, head of household and qualifying widow(er), 28 bytes apart. The single row starts at 1,160,000 (2024) and 1,192,500 (2025). The widow(er) row repeats the joint row | Probable         |
| `+0x0B0`                               | 0x88 bytes   | Zero in both years. Which field reads it is unknown                                                                                                                                                                                                                                                                   | Unknown          |
| `+0x138`                               | `u32`        | Count of AMT rates: 2                                                                                                                                                                                                                                                                                                 | Confirmed        |
| `+0x13C`, `+0x140`                     | `u32`, `u32` | Alternative-minimum-tax rates as percent × 100: 2600 and 2800                                                                                                                                                                                                                                                         | Confirmed        |
| `+0x144`                               | `u32`        | Zero in both years                                                                                                                                                                                                                                                                                                    | Unknown          |
| `+0x148`                               | `u32`        | AMT rate breakpoint in cents: 23,260,000 (2024) and 23,910,000 (2025)                                                                                                                                                                                                                                                 | Probable         |
| `+0x14C` to `+0x15C`                   | 5 × `u32`    | AMT exemptions in cents, in the order single, joint, separate, head of household, widow(er). 2024: 8,570,000, 13,330,000, 6,665,000, 8,570,000, 13,330,000. 2025: 8,810,000, 13,700,000, 6,850,000, 8,810,000, 13,700,000                                                                                             | Probable         |
| `+0x160` to `+0x170`                   | 5 × `u32`    | AMT phase-out thresholds in cents, in the same order. 2024: 60,935,000, 121,870,000, 60,935,000, 60,935,000, 121,870,000. 2025: 62,635,000, 125,270,000, 62,635,000, 62,635,000, 125,270,000                                                                                                                          | Probable         |
| `+0x174`                               | `f64`        | 0.25, the unrecaptured section 1250 gain rate                                                                                                                                                                                                                                                                         | Probable         |
| `+0x17C`, `+0x184`                     | `f64`, `f64` | 0.15 and 0.20, the long-term capital gain rates                                                                                                                                                                                                                                                                       | Probable         |
| `+0x18C`                               | `f64`        | 0.15, a second 15 percent rate. Which tax uses it is not established                                                                                                                                                                                                                                                  | Unknown          |
| `+0x194` to `+0x1AB`                   | zero         | Zero in both years                                                                                                                                                                                                                                                                                                    | Unknown          |
| `+0x1AC`                               | `f64`        | 0.124, the Social Security tax rate                                                                                                                                                                                                                                                                                   | Probable         |
| `+0x1B4`                               | `f64`        | 0.029, the Medicare tax rate                                                                                                                                                                                                                                                                                          | Probable         |
| `+0x1BC`                               | `f64`        | 0.075, the medical-expense floor                                                                                                                                                                                                                                                                                      | Probable         |
| `+0x1C4`, `+0x1CC`, `+0x1DC`, `+0x1E4` | `f64`        | 0.8, 0.03, 0.025 and 0.025. Identities not established                                                                                                                                                                                                                                                                | Unknown          |
| `+0x1D4`                               | `f64`        | 0.02, the 2 percent floor on miscellaneous itemized deductions                                                                                                                                                                                                                                                        | Probable         |
| `+0x1EC`                               | `f64`        | 0.9235, the self-employment factor                                                                                                                                                                                                                                                                                    | Probable         |
| `+0x1F4` to `+0x1FC`                   | `u32`        | Zero, zero and 4. Year B of the 2025 and 2026 tables holds 2 at `+0x1FC`                                                                                                                                                                                                                                              | Unknown          |
| `+0x200`                               | `u32`        | 250,000 in both years (2,500 dollars). Identity not established                                                                                                                                                                                                                                                       | Unknown          |
| `+0x204`                               | `f64`        | 1.03 (1.0 in the 2025 and 2026 tables). Identity not established                                                                                                                                                                                                                                                      | Unknown          |
| `+0x20C`, `+0x210`                     | `i32`        | −300,000 and −150,000 in both years. Identities not established                                                                                                                                                                                                                                                       | Unknown          |
| `+0x214` to `+0x228`                   | `u32` values | Dollar thresholds that differ by year. 130,000 and 135,000, then 45,000, then 75,280,000 and 77,610,000, then 5,730,000 and 5,905,000, then 40,000, then 16,860,000 and 17,610,000                                                                                                                                    | Unknown          |
| `+0x22C`                               | `f64`        | 0.009, the additional Medicare tax rate                                                                                                                                                                                                                                                                               | Probable         |
| `+0x234` to `+0x244`                   | 5 × `u32`    | 20,000,000, 25,000,000, 12,500,000, 20,000,000 and 20,000,000, the same in both years. Identities not established                                                                                                                                                                                                     | Unknown          |
| `+0x248`                               | `f64`        | 0.038, the net investment income tax rate                                                                                                                                                                                                                                                                             | Probable         |
| `+0x250` to `+0x260`                   | 5 × `u32`    | 20,000,000, 25,000,000, 12,500,000, 20,000,000 and 25,000,000, the same in both years. Identities not established                                                                                                                                                                                                     | Unknown          |
| `+0x264`, `+0x26C`, `+0x274`           | `f64`        | 0.6, 0.02 and 0.005. Identities not established                                                                                                                                                                                                                                                                       | Unknown          |
| `+0x27C` to `+0x28F`                   | mixed        | Differs by layout. In the `0x290` struct: a `u32` (2,920,000 in year A, 3,000,000 in year B), a zero `u32`, an `f64` 0.025 at `+0x284` and a `u32` 300 at `+0x28C`. In the `0x2F8` struct: five `u32`, 100,000, 200,000, 100,000, 100,000 and 100,000. Identities not established                                     | Unknown          |
| `+0x290` to `+0x2A0`                   | 5 × `u32`    | Standard deduction in cents, in the order single, joint, separate, head of household, widow(er). 2024: 1,460,000, 2,920,000, 1,460,000, 2,190,000, 2,920,000. 2025: 1,575,000, 3,150,000, 1,575,000, 2,362,500, 3,150,000                                                                                             | Probable         |
| `+0x2A4` to `+0x2B8`                   | mixed        | Zero, an `f64` 0.025 at `+0x2A8`, 300 at `+0x2B0`, then 1,000,000 at `+0x2B4` (4,000,000 in year B) and 1,000,000 at `+0x2B8`. Identities not established                                                                                                                                                             | Unknown          |
| `+0x2BC` to `+0x2F7`                   | mixed        | Zero in year A. Year B holds an `f64` 0.6 at `+0x2C0` and dollar amounts, including 6,000 and 12,000, then 75,000 and 150,000. Those are published 2025 senior-deduction figures, so the identities are a guess                                                                                                       | Unknown          |

Apart from the `+0x2BC` block, the two years differ only in values, not in
layout. Year B holds values from `+0x2BC` to `+0x2F7` where year A has zeros,
so that block differs in kind.

### What the files from real use contain

Counts only, no values. These describe the older files, before Tax Planner was
used.

- Stamp `0x20242501`.
- Cases 0, 1 and 2: 283 cells each, 279 zero and 4 nonzero (the next-pay
  dates).
- Rate structs: six, in the pattern A, B, A, B, A, B, with seven brackets each.
- 4 + 3 × 1,132 + 6 × 656 = 7,336 bytes. About 68% of the bytes are zero.
- No user scenario data. Tax Planner does not appear to have been used in these
  files.

## Price history (`.QPH`)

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

The OFX and sync logs are encrypted by Quicken and can hold account numbers,
balances and transactions. Quicken recreates them when they are deleted.

## Open questions

See [open questions](open-questions.md#container).
