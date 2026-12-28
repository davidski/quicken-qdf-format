# Investment lots

Quicken stores explicit sell-to-lot matches when a sale uses specific
identification. It does not store a separate table of open lots, remaining
shares, or per-lot cost basis. These values come from the acquisition
transactions and are calculated as needed.

## Lot assignments (`0x0f9`)

Type `0x0f9` is a 248-byte associated record of an acquisition transaction
in `0x0f7`. Its key is the acquisition register reference and a sequence
number. A `0x0f7` acquisition record has lot assignments when the `u32` at
`+0x5F` has bit `0x10000` set. The `0x0f9` record has this layout:

| Offset  | Width         | Meaning                                            |
| ------- | ------------- | -------------------------------------------------- |
| `+0x00` | `u32`         | Acquisition register reference (`0x0f7` reference) |
| `+0x04` | `u16`         | Sequence number. `0` is the first record           |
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

The share values use the [share64](data-types.md#share64) encoding. Lot
entries were only seen with positive values. The two share fields differ when
a stock split occurs between acquisition and close.

Example (invented): 10 shares bought before a 2-for-1 split and then all sold
store 10 at `+0x08` and 20 at `+0x10`.

A `RtrnCap` row lowers the cost basis of the open lots it applies to, shared in
proportion to their shares, with any rounding remainder on the last lot. A later
sale's basis (`+0x24` of the `Sold` row) uses the reduced amounts.

Example (invented): 25.00 returned on one lot of 10 shares that cost 500.00,
then a sale of 4 of them, stores a basis of 190.00.

An `Added` row's acquired date is not its register date (see
[companion body](transactions.md#companion-body-0x0f8)). A
[share transfer](transactions.md#share-transfers) carries each source lot's
acquired date and cost basis to the destination row for that lot.

## Underlying security and ESPP splits

`0x0f2` `+0x109` (`u16`) is the security reference of an underlying security.
It is set on employee stock option and employee stock purchase plan (ESPP)
securities (type codes 4 and 8, from the
[investment-type table](securities.md#investment-type-table)) and is 0 on all
others. Securities that share a ticker are not linked unless this field says
so.

An ESPP security's lots and share balance follow the `StkSplit` rows of its
underlying security in the same account, even though those rows name the
underlying, not the ESPP security. No other action on the underlying affects
the ESPP security. Example (invented): an account buys 50 ESPP shares, then a
2-for-1 split is recorded on the underlying stock. The ESPP lot becomes 100
shares, and its `0x0f9` entry closes with 50 in lot terms and 100 in close terms.

## Employee stock option grants

Open options are not the sum of the share deltas on an option security. They
are counted per grant.

**Grant link.** `0x0f7` `+0xB3` (`u32`) is the register reference (`+0x00`) of
the row's `Grant` row (action `0x22`), and 0 on rows with no grant, including
the `Grant` row itself. A `Vest`, `Exercise`, `Expire` or `ExercisX` row names
its grant there.

**Per-grant count.** Replaying the account's rows in register order, each
grant holds an open-option count, a split factor (1 at the start) and its
price. Each row acts on the grant it links to:

| Action                       | Effect on the grant                                                                                    |
| ---------------------------- | ------------------------------------------------------------------------------------------------------ |
| `Grant` (`0x22`)             | Starts the grant. Its shares are 0                                                                     |
| `Vest` (`0x23`)              | Adds its shares times the grant's split factor                                                         |
| `Exercise`, `ExercisX`       | Subtracts its shares                                                                                   |
| `Expire` (`0x25`)            | Ignores its shares and sets the whole grant to 0 from the row's date                                   |
| `Reprice` (`0x2B`)           | Replaces the grant's price                                                                             |
| `StkSplit` of the underlying | Scales the open options of grants dated before the split (shares times the ratio, price divided by it) |

An `Expire` closes only its own grant. Other grants on the same security are
untouched. A `StkSplit` row names the underlying security (`0x0f2` `+0x109`),
not the option security, and applies to the option securities that name it.
Splits recorded in other accounts do not apply.

**Expire rows.** An `Expire` row is stored with 0 shares. Quicken writes it
when the grant is created, dated the grant's expiration date, so it exists
before the grant vests or is exercised. Its quantity comes only from the
replay above.

Example (invented): a grant of 60 options on 2023-01-01 vests in full on
2023-06-01; 10 are exercised on 2024-01-02; the underlying splits 2-for-1 on
2024-06-01; the grant expires on 2026-01-01. Summing shares gives 50 options
from 2026-01-01. The replay gives 60 after the vest, 50 after the exercise,
100 after the split and 0 from 2026-01-01. A second grant on the same
security with no `Expire` row keeps its options.

## Average cost

Bit 5 of the byte at `+0xB4` of a `0x0f2` [security](securities.md) record
is set when the security uses average cost (the Use Average Cost option of
the security). The setting is per security. A closing transaction stores the
basis of the method in force when it was entered.

Example (invented): a fund is bought as 10 shares at 20.00, then 10 at 30.00,
and 5 shares are sold with no lots chosen. With the bit clear, the sale's stored
basis is 100.00 (first in, first out). With the bit set, it is 125.00
(5 × the average 25.00), and no `0x0f9` entries are stored.

Stored `0x0f9` entries describe explicit lot choices only. Other closing
transactions have no stored lot assignment, so these associated records do not
represent how their lots are treated.

When a closing transaction is deleted, its entries leave every `0x0f9` list
that named it, and the remaining entries keep their order. An acquisition with
no entries left has no `0x0f9` record, and bit `0x10000` of its `+0x5F` is
clear. Deleting a transaction changes no other `0x0f7` or `0x0f8` record of
the account: later closing transactions store nothing derived from it.

## First in, first out

A closing transaction with no `0x0f9` entries, on a security without average
cost, takes shares first in, first out: by acquisition date, then register
order within a date. It skips shares that stored `0x0f9` entries assign to
any closing transaction, including one dated later than itself. A reader can
therefore set aside every stored assignment before it matches these
transactions.

Example (invented): an account buys 10 shares at 10.00 and then 100 at 20.00
on the same day. A sale of 10 shares on 2/23 is assigned all 10 from the
first lot. A sale of 5 shares on 2/10 with no lots chosen then takes its 5
from the second lot, leaving the first lot whole for the 2/23 sale.
