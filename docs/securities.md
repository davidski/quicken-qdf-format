# Securities

A security is one `0x0f2` record. Investment register rows refer to it by
its security reference, and the `.QPH` stream holds its price history.
Integers are little-endian. Layouts observed with build 27.1.69.53.

```text
0x0f2 security (+0x00 security reference)
  ├─ 0x0f3 associated record          (+0 = security reference)
  ├─ 0x0f7 +0x85 investment rows      see transactions
  └─ .QPH series, by ticker or handle  see price history below
```

## Security (`0x0f2`)

Item size 390 bytes.

|   Offset | Width | Meaning                                                                                                                                                                |
| -------: | ----: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|  `+0x00` |     4 | Security reference                                                                                                                                                     |
|  `+0x04` |   n/a | Full name, Windows-1252, NUL-terminated                                                                                                                                |
|  `+0x91` |   n/a | Ticker symbol, Windows-1252, NUL-terminated; empty when none                                                                                                           |
|  `+0xB2` |     1 | Bit 6: Watch                                                                                                                                                           |
|  `+0xB3` |     1 | Investment-type index, 1-based, into the [investment-type table](#investment-type-table); not the type code                                                            |
|  `+0xB4` |     1 | Bit 4: Hide. Bit 5: uses average cost (probable; see [investment lots](investment-lots.md#average-cost)). Bit 7: Download Quotes                                       |
|  `+0xC0` |     2 | Asset-class code; `0xFFFF` = mixture (see [asset-class mix](#asset-class-mix)). Labels depend on the country profile                                                   |
|  `+0xD0` |     4 | Bond maturity date; 0 = none                                                                                                                                           |
|  `+0xD4` |     4 | [String](strings.md) ID of fallback identifier text for the CUSIP; see [associated record](#associated-record-0x0f3)                                                   |
| `+0x109` |     2 | Underlying security reference for employee stock options and ESPP securities; 0 = none (see [investment lots](investment-lots.md#underlying-security-and-espp-splits)) |
| `+0x13A` |     4 | Bond call date; 0 = none                                                                                                                                               |
| `+0x16E` |    22 | Asset-class mix: one `u8` percentage per asset-class code 0–21                                                                                                         |

Other bytes are unknown. A security need not have a ticker. No coupon rate
or face value is stored.

### Asset-class mix

When `+0xC0` is `0xFFFF`, the security is a mixture: byte `+0x16E + code` is
the percentage held in that asset class. Observed codes include:

| Code | Asset class      |
| ---: | ---------------- |
|    1 | Domestic Bonds   |
|    2 | Large Cap Stocks |
|   10 | Cash             |

For example (invented), a fund that is 30% Domestic Bonds, 60% Large Cap
Stocks and 10% Cash stores 30 at `+0x16F`, 60 at `+0x170` and 10 at `+0x178`.

Securities with a single class often carry a mix too, summing to 100. Use the
mix only when `+0xC0` is `0xFFFF`.

## Investment-type table

A security's type is stored indirectly. `0x0f2` `+0xB3` = n selects entry n
of a table in the file header (type `0x001`, see
[record index](record-index.md#file-header-0x001)). An index of 0, an index
above 32 and an unused entry all mean no type.

The table starts at header `+0x36` and holds 32 entries of 6 bytes:

|  Offset | Width | Meaning                                                          |
| ------: | ----: | ---------------------------------------------------------------- |
| `+0x00` |     4 | Type name, [string-pool](strings.md) reference; 0 = unused entry |
| `+0x04` |     1 | Flags; bit 0 set on every used entry; otherwise unknown          |
| `+0x05` |     1 | Type code                                                        |

Type codes: 1 Other, 2 Bond, 3 CD, 4 Employee stock option, 5 Market index,
6 Mutual fund, 7 Stock, 8 ESPP, 9 US savings bond, 10 Option, 11 Crypto,
12 Investment partnership, 13 RSU. The index is not the code. A typical
US-English table looks like this:

| Index | Name            | Code |
| ----: | --------------- | ---: |
|     1 | Bond            |    2 |
|     2 | CD              |    3 |
|     3 | Emp. Stock Opt. |    4 |
|     4 | Market Index    |    5 |
|     5 | Mutual Fund     |    6 |
|     6 | Stock           |    7 |
|     7 | Other           |    1 |
|     8 | ESPP            |    8 |
|     9 | US Savings Bond |    9 |
|    10 | Option          |   10 |
|    11 | Crypto          |   11 |
|    12 | Inv Partnership |   12 |
|    13 | RSU             |   13 |

The display name is the string-pool text, so it can differ by locale or after
a rename. Rules that depend on the type, such as ESPP splits, use the code.

The same 6-byte layout appears to continue at header `+0xF6` with the
investment-goal list, with names such as Growth and Income and code 0
(unverified).

## Associated record (`0x0f3`)

This record type is associated with `0x0f2` and keyed by the security
reference. Not every security has one. It holds the security ID used for each
financial institution (BID, see
[accounts](accounts.md#financial-institution-id-bid)).

| Offset  | Width | Meaning                                         |
| ------- | ----: | ----------------------------------------------- |
| `+0x00` |     4 | Security reference                              |
| `+0x04` |     2 | Entry count                                     |
| `+0x22` |    24 | First entry; entry `i` starts at `+0x22 + 24*i` |

Within entry `i`, the `u32` at `+0x26 + 24*i` is a string-pool reference to the
security ID, and the `u32` at `+0x2A + 24*i` is the BID. Other entry bytes are
unknown. The base size is 278 bytes, which holds 10 entries, and the record grows
by 24 bytes per additional entry.

An entry is the ID the security had in `0x0f2` `+0xD4` when it was first used
for that BID. It is not updated when `+0xD4` later changes, so entries can
differ from the current ID. BID 0 entries cover use with no institution. IDs
that begin `QEXP-` are placeholders, not real identifiers.

## Holdings and prices

No holdings table is documented. A holding can be computed by summing the
signed shares of a security's register rows (`0x0f7` `+0x89`, see
[transactions](transactions.md#shares-share64)) per account, applying stock
splits in date order. An ESPP security also takes the stock splits of its
underlying security in the same account. ESPP is type code 8 (see the
[investment-type table](#investment-type-table) and
[investment lots](investment-lots.md#underlying-security-and-espp-splits)).

Each investment row stores its own transaction price in the
[companion body](transactions.md#companion-body-0x0f8) at `+0xB8`. Quotes
come from `.QPH`.

## Price history (`.QPH`)

`.QPH` is a set of linked lists. Read it by following offsets, not by
position. All offsets are from the start of the stream, and integers are
little-endian.

### Prefix

|  Offset | Width | Meaning                                          |
| ------: | ----: | ------------------------------------------------ |
| `+0x00` |     4 | Always `4`; reject other values. Meaning unknown |
| `+0x04` |     4 | Offset of the first series record; 0 = none      |
| `+0x08` |    28 | Unknown                                          |

### Series record (51 bytes)

|  Offset | Width | Meaning                                             |
| ------: | ----: | --------------------------------------------------- |
| `+0x00` |     4 | Offset of the next series record; 0 ends the list   |
| `+0x04` |     4 | Kind: `1` ticker series, `2` security-handle series |
| `+0x08` |    39 | Kind 1: ticker, Windows-1252, NUL-padded            |
| `+0x2D` |     2 | Kind 2: security reference (`0x0f2` `+0x00`)        |
| `+0x2F` |     4 | Offset of the series' first quote row; 0 = none     |

### Quote row (54 bytes)

Rows form a chain per series. Rows need not be contiguous or in stream order.

|  Offset | Width | Meaning                                                                                                 |
| ------: | ----: | ------------------------------------------------------------------------------------------------------- |
| `+0x00` |     4 | Offset of the next row; 0 ends the chain                                                                |
| `+0x04` |     3 | Date: day, month, year − 1900                                                                           |
| `+0x08` |     4 | Unknown; observed 0, 10, 40, 50, 60 (10 on prices from transactions, 60 on downloaded quotes)           |
| `+0x0C` |     4 | Row kind: `0` quote, `1` split, `999` end of list                                                       |
| `+0x10` |     2 | Presence mask: `1` close, `2` high, `4` low, `8` volume                                                 |
| `+0x12` |     8 | Close, encoded                                                                                          |
| `+0x1A` |     8 | High, encoded; 0 = empty                                                                                |
| `+0x22` |     8 | Low, encoded; 0 = empty                                                                                 |
| `+0x2A` |     4 | Volume, signed                                                                                          |
| `+0x2E` |     4 | Volume multiplier, signed, usually 1                                                                    |
| `+0x32` |     4 | Source code: 2 on prices from transactions (4 when dated after the day entered), 1 on downloaded quotes |

A field whose mask bit is clear is 0. Volume is the volume at `+0x2A` times
the multiplier at `+0x2E`.

A split row is not a quote. It holds the ratio as two share64 values, new
shares at `+0x10` and old shares at `+0x18`. Its bytes from `+0x20` on are
undefined. Example (invented): a 3-for-2 split stores 3 at `+0x10` and 2 at
`+0x18`.

Encoded prices are 64-bit little-endian. The low `u32` is the whole part. The
high `u32` is `0x80000000` plus the fraction in units of 1e-8. Example: 123.45
stores low `123` and high `0x80000000 + 45000000`. Zero means empty.

A row belongs to the series whose chain contains it. A kind-1 series
names its securities by ticker (`0x0f2` `+0x91`), and one ticker can name
several securities. A kind-2 series names one security by its security
reference. Ignore kind-2 series whose handle is not a security reference.

A security's full quote history combines both series: the quote rows of
each kind-1 series for its ticker, and of the kind-2 series for its
reference. When both have a quote for the same security and date, the
ticker series wins.

Within one series a date can have several rows. A workable precedence for
picking one is, in order (unverified as Quicken's own rule):

1. Mask `1`.
2. Mask `3`.
3. Mask `7` or `15`.
4. Mask `9`.
5. Any other mask.

On ties, keep the first row in chain order.

Some prefix and row bytes are unknown.

### Prices written by transactions

Saving an investment row adds a quote row to the ticker series of its
security, dated as the row. The price depends on the row's action:

- `Bought`, `BoughtX`, `Sold`, `SoldX` and the reinvestments: the row's price.
- `Added`: the cost per share.
- `Removed`: the basis per share.

Such rows have `+0x08` = 10, mask 1 (close only) and `+0x32` = 2. A security
with no series gets a new kind-1 series, put first in the series list. A new
row goes first in its series' chain. A second price on the same date
overwrites that row's close. A `StkSplit` row adds a split row in the same
way.

## Open questions

See [open questions](open-questions.md#securities).
