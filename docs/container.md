# Container

A `.QDF` data file is a Microsoft Compound File Binary (CFB) version 4
container with 4,096-byte sectors and 64-byte mini-sectors.

## Streams

| CFB path    | Type    | Contents                                                                                       |
| ----------- | ------- | ---------------------------------------------------------------------------------------------- |
| `.QDF`      | stream  | Paged datastore; all record types in [directory](directory.md)                                 |
| `.IDX`      | stream  | Index; appears rebuildable (unverified)                                                        |
| `.QEL`      | stream  | Online-services and downloaded-transaction data                                                |
| `.QPH`      | stream  | Security price history; see [below](#qph-price-history)                                        |
| `.QTX`      | stream  | Tax Planner data                                                                               |
| `Attach`    | storage | Attachment files; see [transaction annotations](transaction-annotations.md#attachment-streams) |
| `KMS`       | storage | AWS KMS-related key-management section                                                         |
| `KMS/KRBDP` | stream  | AWS KMS metadata                                                                               |
| `KMS/KUN`   | stream  | AWS KMS metadata; field meaning unknown                                                        |

A file may omit streams; `Attach` is empty when there are no attachments.
The `KMS` streams are not described further. The internal
layouts of `.IDX`, `.QEL` and `.QTX` are not documented. None of them is a
paged datastore: their lengths are not multiples of the page size.

## Paged datastore (`.QDF`)

The `.QDF` stream is not another CFB container. It is a sequence of 4,112-byte
(`0x1010`) pages. Page count varies by file.

| Page   | File header | Page prefix | Payload     | Payload length |
| ------ | ----------- | ----------- | ----------- | -------------: |
| 0      | `0..608`    | `608..640`  | `640..4112` |          3,472 |
| Others | none        | `0..32`     | `32..4112`  |          4,080 |

Offsets are end-exclusive. Record layouts in this reference are offsets into
the payload.

### Page header

Every payload starts with:

| Offset | Width | Meaning                                         |
| -----: | ----: | ----------------------------------------------- |
|   `+0` |     4 | Physical page index; equals the page's position |
|   `+4` |     2 | Page kind                                       |
|   `+6` |     2 | Flags                                           |
|  `+16` |   n/a | Kind-specific content                           |

Page 0's payload also holds the page size (`0x1010`) at `+20` and the page
count at `+24`.

Page kinds and slot layout are in [record index](record-index.md).

### `.IDX` pointers

`.IDX` rows (136 bytes, unverified) hold a pointer at row `+80` (unverified) to the
`0x0f7` register slot of one transaction. The pointer uses the
[record pointer](record-index.md#record-pointers) form.

## QPH price history

`.QPH` is a set of linked lists. Read it by following offsets, not by
position. All offsets are from the start of the stream; integers are
little-endian.

### Prefix

| Offset | Size | Meaning                                     |
| -----: | ---: | ------------------------------------------- |
| `0x00` |    4 | Always `4`; reject other values. Meaning unknown |
| `0x04` |    4 | Offset of the first series record; 0 = none |
| `0x08` |   28 | Unknown                                     |

### Series record (51 bytes)

| Offset | Size | Meaning                                             |
| -----: | ---: | --------------------------------------------------- |
| `0x00` |    4 | Offset of the next series record; 0 ends the list   |
| `0x04` |    4 | Kind: `1` ticker series, `2` security-handle series |
| `0x08` |   39 | Kind 1: ticker, Windows-1252, NUL-padded            |
| `0x2d` |    2 | Kind 2: security handle (unverified)                |
| `0x2f` |    4 | Offset of the series' first quote row; 0 = none     |

### Quote row (54 bytes)

Rows form a chain per series. Rows need not be contiguous or in stream order.

| Offset | Size | Meaning                                                                             |
| -----: | ---: | ----------------------------------------------------------------------------------- |
| `0x00` |    4 | Offset of the next row; 0 ends the chain                                            |
| `0x04` |    3 | Date: day, month, year − 1900                                                       |
| `0x08` |    4 | Record type; observed 0, 10, 40, 50, 60; meaning unknown                            |
| `0x10` |    2 | Mode: `1` manual/transaction, `3` manual, `7`/`15` downloaded, `9` close and volume |
| `0x12` |    8 | Close, encoded                                                                      |
| `0x1a` |    8 | High, encoded; 0 = empty                                                            |
| `0x22` |    8 | Low, encoded; 0 = empty                                                             |
| `0x2a` |    4 | Volume, signed                                                                      |
| `0x2e` |    4 | Multiplier, usually 1 (unverified)                                                  |
| `0x32` |    4 | Source code, usually 1 (unverified)                                                 |

Encoded prices are 64-bit little-endian. The low `u32` is the whole part. The
high `u32` is `0x80000000` plus the fraction in units of 1e-8. Example: 123.45
stores low `123` and high `0x80000000 + 45000000`. Zero means empty.

A row belongs to the series whose chain contains it. The series ticker
(kind 1) or handle (kind 2) names the security. One ticker can name several
securities.

A date can have several rows. A workable precedence for picking one is mode
`1`, then `3`, then `7` or `15`, then `9`, then any other, keeping the first
row in chain order on ties (unverified as Quicken's own rule).

Some prefix and row bytes are unknown.
