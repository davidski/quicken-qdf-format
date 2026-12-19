# Investment lots

Quicken stores explicit sell-to-lot matches when a sale uses specific
identification. It does not store a separate table of open lots, remaining
shares, or per-lot cost basis. Those are based on the acquisition transactions
and are calculated as needed.

## Lot assignments (`0x0f9`)

Type `0x0f9` is a 248-byte associated record of the acquisition transaction in `0x0f7`.
Its key is the acquisition register reference and a sequence number. A
`0x0f7` acquisition record has lot assignments when the `u32` at `+0x5F` has bit
`0x10000` set.

| Offset  | Width         | Meaning                                            |
| ------- | ------------- | -------------------------------------------------- |
| `+0x00` | `u32`         | Acquisition register reference (`0x0f7` reference) |
| `+0x04` | `u16`         | Sequence number; `0` is the first record           |
| `+0x06` | `u16`         | Number of entries, from 0 to 10                    |
| `+0x08` | 10 × 24 bytes | Lot-close entries                                  |

Sequence numbers `1` and higher continue the acquisition's list when it has
more than 10 closes. Each entry has this layout:

| Entry offset | Width   | Meaning                                                         |
| ------------ | ------- | --------------------------------------------------------------- |
| `+0x00`      | 4 bytes | Closing date: day `u8`, month `u8`, year `u16` relative to 1900 |
| `+0x04`      | `u32`   | Closing register reference (`Sold`, `SoldX`, or `Removed`)      |
| `+0x08`      | `u64`   | Shares closed, in the acquisition lot's terms                   |
| `+0x10`      | `u64`   | The same shares in the closing transaction's terms              |

An `Added` row's acquired date is not its register date (see
[companion body](transactions.md#companion-body-0x0f8)). A
[share transfer](transactions.md#share-transfers) carries each source lot's
acquired date and cost basis to the destination row for that lot.

The share values use the [share64](data-types.md#share64) encoding. Lot
entries were only seen with positive values. The two share fields
differ when a stock split occurs between acquisition and close. Example
(invented): 10 shares bought before a 2-for-1 split and then all sold store 10
at `+0x08` and 20 at `+0x10`.

A `RtrnCap` row lowers the cost basis of the open lots it applies to, shared in
proportion to their shares, with any rounding remainder on the last lot. A later
sale's basis (`+0x24` of the `Sold` row) uses the reduced amounts. Example
(invented): 25.00 returned on one lot of 10 shares that cost 500.00, then a sale
of 4 of them, stores a basis of 190.00.

## Security metadata (`0x0f2`)

The 390-byte security record stores the symbol at `+0x91`, Watch as bit `0x40`
of byte `+0xB2`, a raw investment-type index at `+0xB3`, Hide as bit `0x10` of
byte `+0xB4`, Download Quotes as bit `0x80` of byte `+0xB4`, average cost as
bit `0x20` of byte `+0xB4`, an asset-class code as a u16 at `+0xC0`, and a
fallback string-pool reference for the CUSIP ID at `+0xD4`. The security
ID used for each financial institution is in the associated `0x0f3` record
([securities](securities.md#associated-record-0x0f3)). The type byte is a 1-based
index into the [investment-type table](securities.md#investment-type-table) in
the file header, not a type code or label. Asset-class
labels depend on the country profile. The `+0xD4` reference supplies fallback
identifier text.

## Underlying security and ESPP splits

`0x0f2` `+0x109` (u16) is the security reference of an underlying security.
It is set on employee stock option and ESPP securities (type codes 4 and 8,
from the [investment-type table](securities.md#investment-type-table)) and is
0 on all others.
Securities that share a ticker are not linked unless this field says so.

An ESPP security's lots and share balance follow the `StkSplit` rows of its
underlying security in the same account, even though those rows name the
underlying, not the ESPP security. No other action on the underlying affects
the ESPP security. Example (invented): an account buys 50 ESPP shares, then a
2-for-1 split is recorded on the underlying stock. The ESPP lot becomes 100
shares, and its `0x0f9` entry closes with 50 in lot terms and 100 in close terms.

Whether option securities follow underlying splits the same way is unconfirmed.

## Average cost

Byte `0xB4`, bit 5 of a `0x0f2` [security](securities.md) record appears to indicate that the
security uses average cost. This interpretation is probable, not confirmed.
The setting is per security.

Stored `0x0f9` entries describe explicit lot choices. Other closing
transactions have no persisted lot assignment. Their lot treatment is not
represented by these associated records.
