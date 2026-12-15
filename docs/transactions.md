# Transactions

Each register transaction is one `0x0f7` record. Associated records keyed by
its register reference carry the rest: split lines (`0x0b3`), a companion
body (`0x0f8`), investment lot assignments (`0x0f9`) and notes and flags
(`0x113`). Integers are little-endian; amounts are signed 64-bit cents.
Layouts observed with build 27.1.69.53.

```text
0x0f7 register row (+0x00 register ref)
  ├─ 0x0b3 split lines        (+0 = register ref)
  ├─ 0x0f8 companion body     (+0 = register ref)
  ├─ 0x0f9 lot assignments    (+0 = register ref)    see investment lots
  ├─ 0x113 note and flag      (record ID = register ref)
  ├─ +0x04 ──► 0x080 account
  ├─ +0x4E ──► 0x080 category or transfer account
  ├─ +0x52 ──► 0x07f tag
  ├─ +0x63 ──► 0x000 string pool (payee)
  └─ +0x85 ──► 0x0f2 security (investment rows)
```

## Register row (`0x0f7`)

Item size 211 bytes.

|  Offset | Width | Meaning                                                                       |
| ------: | ----: | ----------------------------------------------------------------------------- |
| `+0x00` |     4 | Register reference                                                            |
| `+0x04` |     2 | Account handle (`0x080` `+0x00`)                                              |
| `+0x06` |     1 | Day                                                                           |
| `+0x07` |     1 | Month                                                                         |
| `+0x08` |     2 | Year − 1900                                                                   |
| `+0x0A` |     4 | Numeric check number plus 1000; see [check numbers](#check-numbers)           |
| `+0x24` |     8 | Amount, signed cents; on investment rows the carried cost basis; see [investment amounts](#investment-amounts) |
| `+0x2C` |    13 | Text check number, Windows-1252, NUL-terminated                               |
| `+0x4E` |     4 | Category handle, or account handle for a transfer                             |
| `+0x52` |     4 | Tag handle (`0x07f` `+0x00`)                                                  |
| `+0x56` |     4 | Register reference of the other side of a transfer; see [transfers](#transfers) |
| `+0x5F` |     4 | Flags; see [flags](#flags)                                                    |
| `+0x63` |     4 | Payee string ID: the payee as displayed, after renaming                       |
| `+0x85` |     4 | Security reference (`0x0f2` `+0x00`); investment rows only                    |
| `+0x89` |     8 | Shares, signed share64; investment rows only                                  |
| `+0x91` |     1 | Investment action code (below); 0 on rows that are not investment rows        |
| `+0x93` |     8 | Investment amount, signed cents; see [investment amounts](#investment-amounts) |
| `+0xAB` |     8 | Commission or fee, cents; 0 on rows that are not trades                       |

Other bytes are unknown. The memo is not at a known offset.

A handle at `+0x4E` that matches an account in the `0x080` catalog is a
transfer; otherwise it is a category. Resolve both through
[accounts](accounts.md) and [categories](categories.md).

### Flags

`+0x5F` is a `u32` bit field.

| Bits | Meaning                                                                    |
| ---: | -------------------------------------------------------------------------- |
|  2–3 | Cleared status: `0` uncleared, `1` cleared, `2` reconciled                 |
|   15 | Paycheck deposit ([paychecks](paychecks.md#register-link-0x0f8-336))       |
|   16 | Has lot assignments in `0x0f9` ([investment lots](investment-lots.md))     |
|   25 | Shares transferred out; see [share transfers](#share-transfers)            |

Other bits are unknown.

### Check numbers

A check number is stored in one of two places:

- **Text** at `+0x2C`, for values such as `ATM` or `EFT`. Use it when it is
  non-empty and printable.
- **Number** at `+0x0A` as `n + 1000`. Values below 1000 mean no number.
  Investment rows use this field for something else; ignore it there.

### Transfers

`+0x56` holds the register reference of the matching row in the other
account. `0`, `0xFFFFFFFF` or the row's own reference mean the row has no
such link. For investment rows this is the cash-transfer link (BoughtX,
SoldX, XIn, XOut, ContribX, WithdrwX): `Added`, `Removed` and most other
rows with no cash transfer carry their own reference. The account handle
at `+0x4E` of such a row similarly equals the row's own account. The other side usually points back, but not always; do not
assume the link is symmetric.

### Investment amounts

On most rows `+0x24` and `+0x93` hold the same amount. On the rows a
[share transfer](#share-transfers) writes they differ: `+0x24` is the cost
basis carried with the shares, and `+0x93` is their market value on the
transfer date. The same carried basis is in the companion body at `+302`.
Example (invented): 10 shares moved with a basis of 500.00 and a market value
of 800.00 have `+0x24` = 50000 and `+0x93` = ±80000.

### Share transfers

A transfer of shares between accounts is written as two independent
investment rows: a `Removed` row in the source account and `Added` rows in the
destination. Neither side stores the register reference of the other. `+0x56`
of these rows is the row's own reference, so it gives no link, and no other
record type pairs them.

- **Flag.** Bit 25 of the `+0x5F` flags (mask `0x02000000`) is set on the
  `Removed` row of a transfer out. It is set only on `Removed` rows and is
  clear on a `Removed` row that is a disposal. Capital gains reports leave out
  `Removed` rows with the bit set and report other `Removed` rows as
  disposals with no gain or loss.
- **Lots.** The destination gets one `Added` row per source lot, each with
  that lot's [acquired date](#companion-body-0x0f8) and cost basis. Their
  share counts add up to the shares removed. The source's `0x0f9` entries name
  the `Removed` row as the closing transaction
  ([investment lots](investment-lots.md#lot-assignments-0x0f9)).
- **Memo.** The memo text usually names the other account, but it is free text
  and can be edited.

Example (invented): moving 30 shares of one security that were bought in
three lots of 10 writes one `Removed` row (−30, bit 25 set) in the source
account and three `Added` rows (10 each) in the destination, each with its
own acquired date and basis.

### Investment actions

| Code | Action | Code | Action | Code | Action |
| ---: | --- | ---: | --- | ---: | --- |
| `0x01` | Bought | `0x0E` | ReinvSh | `0x17` | XOut |
| `0x02` | BoughtX | `0x10` | RtrnCap | `0x19` | ReinvInt |
| `0x03` | CGLong | `0x11` | Sold | `0x1B` | IntIncX |
| `0x05` | CGShort | `0x12` | SoldX | `0x22` | Grant |
| `0x07` | Div | `0x13` | Added | `0x23` | Vest |
| `0x09` | IntInc | `0x14` | Removed | `0x24` | Exercise |
| `0x0C` | ReinvDiv | `0x15` | StkSplit | `0x27` | ShtSell |
| `0x0D` | ReinvLg | `0x16` | XIn | `0x2C` | ContribX |
| | | | | `0x2D` | WithdrwX |

Codes not listed were not observed.

### Shares (share64)

Shares use the share64 encoding also used by [investment lots](investment-lots.md):

- Bit 63 is always set.
- Bits 62–32 hold the fraction in units of 10⁻⁸.
- Bits 30–0 hold the whole part.
- Bit 31 is the sign: set means negative.

Example (invented): `-2.5` shares is high word `0x80000000 + 50000000`, low
word `0x80000002`.

Shares are negative when they leave the account. The price per share is not
stored in the register row.

## Split lines (`0x0b3`)

Item size 778 bytes. A split transaction has one `0x0b3` record holding up to
10 lines. A transaction that is not split has no `0x0b3` record.

| Offset          | Width | Meaning                                    |
| --------------- | ----: | ------------------------------------------ |
| `+0`            |     4 | Register reference (`0x0f7` `+0x00`)       |
| `+4`            |     2 | Sequence number; `0` is the first record   |
| `+6`            |     2 | Line count in this record, 1 to 10         |
| `+8 + 77 × i`   |    77 | Line *i*                                   |

Each line:

| Offset | Width | Meaning                                                  |
| -----: | ----: | -------------------------------------------------------- |
|   `+0` |     4 | Category handle, or account handle for a transfer; 0 = none |
|   `+4` |     4 | Tag handle                                               |
|   `+8` |     4 | Memo string ID                                           |
|  `+12` |     8 | Amount, signed cents                                     |

The rest of the line is unknown. The lines sum to the register amount. The
same 77-byte line shape appears in [paychecks](paychecks.md) and
[loans](loans.md).

A transaction can have more than 10 lines. Sequence numbers 1 and higher
probably continue the list, as they do for `0x0f9` (unverified).

Invented example, a 120.00 payment split two ways:

| Line | `+0` target     | `+12` amount |
| ---: | --------------- | -----------: |
|    0 | Groceries       |      −80.00  |
|    1 | Household       |      −40.00  |

## Companion body (`0x0f8`)

Item size 360 bytes, one per `0x0f7` record. `+0` is the register reference.
`+336` is a link field described in [paychecks](paychecks.md#register-link-0x0f8-336).

Four signed 64-bit amounts in cents follow. They restate the `0x0f7` amount
(`+0x24`), split by role. Which ones are set depends on the
[investment action](#investment-actions):

| Offset | Size | Field                                                                                                              |
| ------ | ---: | ------------------------------------------------------------------------------------------------------------------ |
| `+302` |    8 | Investment amount                                                                                                  |
| `+310` |    8 | Minus the amount, on actions that move shares (Bought, BoughtX, Sold, SoldX, Added, Removed, ReinvDiv, ReinvInt, ReinvLg, ReinvSh) |
| `+318` |    8 | The amount, on banking rows and on reinvestment, dividend and interest actions                                     |
| `+326` |    8 | The amount, on transfer-type actions (BoughtX, Added, Removed, XIn, XOut, ContribX, WithdrwX)                      |

On many older rows the fields are all zero. On the rows a
[share transfer](#share-transfers) writes, `+302` holds the carried cost
basis, as `0x0f7` `+0x24` does.

Another field in the body is the acquired date:

| Offset | Size | Field                                                                                             |
| ------ | ---: | ------------------------------------------------------------------------------------------------- |
| `+224` |    4 | Date acquired (cost basis date), [date](data-types.md); 0 = not set                               |

On an `Added` row, `+224` is the date the shares were acquired. It can be
earlier or later than the row's own date. A lot's acquired date is `+224`
when it is non-zero and the row date otherwise. On other actions the field has
other uses and is not an acquired date; some rows hold values that are not
valid dates. Read it only on `Added` rows.
 On a ReinvDiv row, for example,
`+310` is minus the amount and `+318` is the amount. The rest of the record is
unknown.

## FITIDs (`0x086`)

Item size 961 bytes. `+0` is a register reference and `+0x81` is the
financial institution's transaction ID (FITID), NUL-terminated.

`+0x3ac` is a `u32` holding the BID of the institution the downloaded row came
from; 0 = none (see [accounts](accounts.md#financial-institution-id-bid)). The
canonical downloaded transaction (`0x13c`, also 961 bytes) has the same field
at the same offset. An account's rows can switch BID over time when the
institution changes.

## Open questions

See [open questions](open-questions.md#transactions).
