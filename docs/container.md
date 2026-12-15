# Container

A `.QDF` data file is a Microsoft Compound File Binary (CFB) version 4
container with 4,096-byte sectors and 64-byte mini-sectors.

## Streams

| CFB path    | Type    | Contents                                                                                       |
| ----------- | ------- | ---------------------------------------------------------------------------------------------- |
| `.QDF`      | stream  | Paged datastore; all record types in [directory](directory.md)                                 |
| `.IDX`      | stream  | Index; appears rebuildable (unverified)                                                        |
| `.QEL`      | stream  | Online-services and downloaded-transaction data                                                |
| `.QPH`      | stream  | Security price history; see [securities](securities.md#price-history-qph)                                        |
| `.QTX`      | stream  | Tax Planner data                                                                               |
| `Attach`    | storage | Attachment files; see [transaction annotations](transaction-annotations.md#attachment-streams) |
| `KMS`       | storage | AWS KMS-related key-management section                                                         |
| `KMS/KRBDP` | stream  | AWS KMS metadata; carries the Quicken Cloud user ID, see [sign-in](sign-in.md)                 |
| `KMS/KUN`   | stream  | Quicken ID sign-in email; see [sign-in](sign-in.md)                                            |

A file may omit streams; `Attach` is empty when there are no attachments.
The `KMS` streams are described only as far as [sign-in](sign-in.md) needs. The internal
layouts of `.IDX`, `.QEL` and `.QTX` are not documented. None of them is a
paged datastore: their lengths are not multiples of the page size.

## Paged datastore (`.QDF`)

The `.QDF` stream is not another CFB container. It is a sequence of 4,112-byte
(`0x1010`) pages. Page count varies by file.

| Page   | File header | Page prefix | Payload     | Payload length |
| ------ | ----------- | ----------- | ----------- | -------------: |
| 0      | `0..608`    | `608..640`  | `640..4112` |          3,472 |
| Others | none        | `0..32`     | `32..4112`  |          4,080 |

The ranges in this table are relative to the start of each page and exclude
the end offset. Page headers start at the beginning of the payload. Record
fields are relative to the start of the record body.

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

The `.QPH` price-history layout is in [securities](securities.md#price-history-qph).

## Open questions

See [open questions](open-questions.md#container).
