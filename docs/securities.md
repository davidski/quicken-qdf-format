# Securities

A security is one `0x0f2` record. Investment register rows refer to it by
its security reference, and the `.QPH` stream holds its price history.

```text
0x0f2 security (+0x00 security reference)
  ├─ 0x0f3 associated record          (+0 = security reference)
  ├─ 0x0f7 +0x85 investment rows      see transactions
  └─ .QPH series, by ticker or handle  see price history below
```

## Security (`0x0f2`)

Item size 390 bytes. The record has these fields:

|   Offset | Width | Meaning                                                                                                                                                                                                      |
| -------: | ----: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|  `+0x00` |     4 | Security reference                                                                                                                                                                                           |
|  `+0x04` |   n/a | Full name, Windows-1252, NUL-terminated                                                                                                                                                                      |
|  `+0x91` |   n/a | Ticker symbol, Windows-1252, NUL-terminated, empty when none                                                                                                                                                 |
|  `+0xB2` |     1 | Bit 6: Watch                                                                                                                                                                                                 |
|  `+0xB3` |     1 | Investment-type index, 1-based, into the [investment-type table](#investment-type-table). It is not the type code                                                                                            |
|  `+0xB4` |     1 | Bit 4: Hide. Bit 5: uses average cost (see [investment lots](investment-lots.md#average-cost)). Bit 7: Download Quotes. Separately, bit 2 of the `u8` at `+0xB7` means the security needs full price history |
|  `+0xC0` |     2 | Asset-class code. `0xFFFF` = mixture (see [asset-class mix](#asset-class-mix)). Labels depend on the country profile                                                                                         |
|  `+0xD0` |     4 | Bond maturity date, 0 = none                                                                                                                                                                                 |
|  `+0xD4` |     4 | [String](strings.md) ID of the security's identifier, shown in Quicken as its CUSIP ID. 0 = none. See [security identifier](#security-identifier)                                                            |
|  `+0xF4` |    12 | Older asset-class mix: one `u8` percentage per class 0–11 (the same codes as `+0x16E`). Present only on older securities. See [asset-class mix](#asset-class-mix)                                            |
| `+0x100` |     4 | Date of the last price update (day, month, year − 1900, 0)                                                                                                                                                   |
| `+0x109` |     2 | Underlying security reference for employee stock options and ESPP securities, 0 = none (see [investment lots](investment-lots.md#underlying-security-and-espp-splits))                                       |
| `+0x10E` |     4 | Bond type, `i32`: 0 Corporate, 1 Fannie Mae, 2 Freddie Mac, 3 Ginnie Mae, 4 Municipal, 5 Treasury bill, 6 Treasury bond, 7 Treasury note, 8 Other, 9 Zero coupon. 0 on non-bonds                             |
| `+0x112` |     4 | Coupon frequency, `i32`, −1 = none: 0 monthly, 1 every other month, 2 quarterly, 3 twice a year, 4 yearly, 5 at maturity, 6 no interest                                                                      |
| `+0x11A` |     4 | S&P rating, `i32`, −1 = none: 0 unrated, 1 AAA, 2 AA, 3 A, 4 BBB, 5 BB, 6 B, 7 CCC, 8 CC, 9 C                                                                                                                |
| `+0x11E` |     8 | Yield to maturity, IEEE double (zero in every file seen, unverified)                                                                                                                                         |
| `+0x12E` |     4 | Mutual-fund back load, IEEE single (zero in every file seen, unverified)                                                                                                                                     |
| `+0x13A` |     4 | Bond call date, 0 = none                                                                                                                                                                                     |
| `+0x13E` |     8 | Coupon rate, IEEE double (zero in every file seen, unverified)                                                                                                                                               |
| `+0x16E` |    22 | Asset-class mix: one `u8` percentage per asset-class code 0–21                                                                                                                                               |

Other bytes are unknown, including `+0x104`, `+0x116`, the 8 bytes from
`+0x126` to `+0x12D` and the bytes from `+0x146` to `+0x165`. The bytes from
`+0x166` to `+0x16D`, and at `+0x184` and `+0x185`, are zero in every file seen.
A security need not have a ticker. No face value is stored.

### A new security

A security added in Quicken's dialog is one `0x0f2` record and one `0x096`
[identity link](record-index.md#identity-links-0x096-50-bytes) whose target
type is `0x0f2`. No string records are added, and neither the `.IDX` nor the
`.QPH` stream changes until the security gets a price. Its key is the highest
security reference plus one. The type's next-key field stays 0.

It differs from the built-in index securities (Dow Jones Industrials and
others) in these bytes, besides the key, name, ticker and type index:

|   Offset | Built-in index | Added in Quicken                                           |
| -------: | -------------- | ---------------------------------------------------------- |
|  `+0xB4` | `0xC0`         | `0x80` (Download Quotes)                                   |
| `+0x146` | the text `0`   | 4 nonzero bytes that differ per security, no known meaning |

A file whose new securities hold zero in `+0x146` to `+0x14F` opens and
passes Validate.

### Bond fields

The bond fields are bond type `+0x10E`, coupon frequency `+0x112`, rating
`+0x11A`, yield `+0x11E`, call date `+0x13A` and coupon rate `+0x13E`. They
belong to two [type codes](#investment-type-table) only: 2 (Bond) and 9 (US
savings bond). Quicken reads them for those two codes and for no other. A CD
(code 3) uses only the maturity date at `+0xD0`.

On every other type, the bond bytes are zero. There, 0 is not Corporate,
monthly or unrated, so treat the fields as absent.

On codes 2 and 9, read the values as stored. A bond created in Quicken with
no coupon frequency or rating holds −1 in `+0x112` and `+0x11A`, −1 in
`+0x116`, and `0x8000000000000000` in the 8 bytes at `+0x126`. A bond can also
hold zero in every byte from `+0x10E` to `+0x13D`, even with a maturity date
set. Quicken then reads 0 as Corporate, monthly and unrated, as the tables above
say.

### Security identifier

The text at `+0xD4` is the identifier Quicken shows as the security's CUSIP
ID. Quicken does not require a CUSIP there. In files seen, most securities hold
a 9-character CUSIP with a valid check digit. Others hold 9 characters that fail
the check digit, other text (4 to 8 characters, or a 31-character download ID)
or nothing. Check the length and the CUSIP check digit before treating the text
as a CUSIP.

`+0xD4` is the current value. The [associated record](#associated-record-0x0f3)
keeps the value each financial institution was first sent, and `+0xD4` is the
fallback for an institution with no entry there.

### Asset-class mix

When `+0xC0` is `0xFFFF`, the security is a mixture: byte `+0x16E + code` is
the percentage held in that asset class. Observed codes include:

| Value | Asset class      |
| ----: | ---------------- |
|     1 | Domestic Bonds   |
|     2 | Large Cap Stocks |
|    10 | Cash             |

For example (invented), a fund that is 30% Domestic Bonds, 60% Large Cap
Stocks and 10% Cash stores 30 at `+0x16F`, 60 at `+0x170` and 10 at `+0x178`.

Securities with a single class often carry a mix too, summing to 100. Use the
mix only when `+0xC0` is `0xFFFF`.

The codes for the US profile are 0 Unclassified, 1 Domestic Bonds, 2 Large Cap
Stocks, 3 Small Cap Stocks, 4 Global Bonds, 5 International Stocks, 6 Money
Market, 7 Other, 8 Bonds, 9 Stocks, 10 Cash, 11 Mid Cap Stocks, 12 Crypto,
13 Alternative, and 14 to 21 Custom 1 to Custom 8. The mix at `+0x16E` has 22
bytes, indexed by code. The older table at `+0xF4` covers codes 0 to 11 only.
Where both are present, they are usually equal. Newer securities have only the
`+0x16E` mix, and a refreshed mix changes only `+0x16E`.

For an option, the dword at `+0xF4` may instead hold the underlying security
reference, in place of the mix (unverified). No security of the option type
has been seen. The securities seen with an underlying security hold it at
`+0x109`.

### Asset-class names (`0x16c`)

Item size 73 bytes. The names of the asset classes are stored in records of
type `0x16c`. `+0x04` is a `u32` asset-class code from the table above, and
`+0x08` is the NUL-padded name. A file seen has 18 records:

| Value | Name                 |
| ----: | -------------------- |
|     0 | Unclassified         |
|     1 | Domestic Bonds       |
|     2 | Large Cap Stocks     |
|     3 | Small Cap Stocks     |
|     4 | Global Bonds         |
|     5 | International Stocks |
|     7 | Other                |
|    10 | Cash                 |
|    12 | Crypto               |
|    13 | Alternative          |
| 14–21 | Custom1 to Custom8   |

The Custom names are probably the ones the user can change. Codes 6, 8, 9 and
11 have no record in files seen with 18 records. A file has no records of this
type until asset classes are first used or edited.

## Investment-type table

A security's type is stored indirectly. `0x0f2` `+0xB3` = n selects entry n
of a table in the file header (type `0x001`, see
[record index](record-index.md#file-header-0x001)). An index of 0, an index
above 32 and an unused entry all mean no type.

The table starts at header `+0x36` and holds 32 entries of 6 bytes:

|  Offset | Width | Meaning                                                           |
| ------: | ----: | ----------------------------------------------------------------- |
| `+0x00` |     4 | Type name, [string pool](strings.md) reference (0 = unused entry) |
| `+0x04` |     1 | Flags. Bit 0 is set on every used entry. Other bits are unknown   |
| `+0x05` |     1 | Type code                                                         |

Type codes: 1 Other, 2 Bond, 3 CD, 4 Employee stock option, 5 Market index,
6 Mutual fund, 7 Stock, 8 ESPP, 9 US savings bond, 10 Option, 11 Crypto,
12 Investment partnership, 13 RSU. The index is not the code. In the table
below, the Value column is the index n, and Code is the type code. A typical
US-English table looks like this:

| Value | Name            | Code |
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

`0x0f3` is an associated record type of `0x0f2`. It is keyed by the security
reference, and not every security has one. It holds the security ID used for
each financial institution (BID, see
[accounts](accounts.md#financial-institution-id-bid)). The record has these
fields:

| Offset  | Width | Meaning                                         |
| ------- | ----: | ----------------------------------------------- |
| `+0x00` |     4 | Security reference                              |
| `+0x04` |     2 | Entry count                                     |
| `+0x22` |    24 | First entry. Entry `i` starts at `+0x22 + 24*i` |

Within entry `i`, the `u32` at `+0x26 + 24*i` is a string-pool reference to the
security ID, and the `u32` at `+0x2A + 24*i` is the BID. Other entry bytes are
unknown. The base size is 278 bytes, which holds 10 entries. The record grows
by 24 bytes for each additional entry.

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

The prefix has these fields:

|  Offset | Width | Meaning                                           |
| ------: | ----: | ------------------------------------------------- |
| `+0x00` |     4 | File version, always `4`. Reject other values     |
| `+0x04` |     4 | Offset of the first series record, 0 = none       |
| `+0x08` |     4 | Offset of the first free series slot, 0 = none    |
| `+0x0C` |     4 | Offset of the first free quote-row slot, 0 = none |
| `+0x10` |    16 | Zero                                              |

A stream is exactly 32 + 51 × series + 54 × rows bytes when no slot is free. A
free slot keeps its old bytes, and its first `u32` links to the next free
slot. Follow the chains instead of scanning by stride.

### Series record (51 bytes)

Each series record has these fields:

|  Offset | Width | Meaning                                             |
| ------: | ----: | --------------------------------------------------- |
| `+0x00` |     4 | Offset of the next series record, 0 ends the list   |
| `+0x04` |     4 | Kind: `1` ticker series, `2` security-handle series |
| `+0x08` |    39 | Kind 1: ticker, Windows-1252, NUL-padded            |
| `+0x2D` |     2 | Kind 2: security reference (`0x0f2` `+0x00`)        |
| `+0x2F` |     4 | Offset of the series' first quote row, 0 = none     |

### Quote row (54 bytes)

Each series has a chain of quote rows. The rows need not be contiguous or in
stream order. Each quote row has these fields:

|  Offset | Width | Meaning                                                                                                                      |
| ------: | ----: | ---------------------------------------------------------------------------------------------------------------------------- |
| `+0x00` |     4 | Offset of the next row, 0 ends the chain                                                                                     |
| `+0x04` |     4 | [Date](data-types.md): day `u8`, month `u8`, year − 1900 `u16`                                                               |
| `+0x08` |     4 | Price type: 10 on prices from transactions, 60 on downloaded quotes. 0, 30, 40 and 50 also occur and their origin is unknown |
| `+0x0C` |     4 | Row kind: `0` quote, `1` split, `999` end of list                                                                            |
| `+0x10` |     2 | Presence mask: `1` close, `2` high, `4` low, `8` volume                                                                      |
| `+0x12` |     8 | Close, encoded                                                                                                               |
| `+0x1A` |     8 | High, encoded, 0 = empty                                                                                                     |
| `+0x22` |     8 | Low, encoded, 0 = empty                                                                                                      |
| `+0x2A` |     4 | Volume, signed                                                                                                               |
| `+0x2E` |     4 | Volume multiplier, signed, usually 1                                                                                         |
| `+0x32` |     4 | Source code, set from the price type (see the next table)                                                                    |

The source code at `+0x32` depends on the price type at `+0x08`:

| Price type `+0x08` | Source code `+0x32`                                              |
| -----------------: | ---------------------------------------------------------------- |
|                  0 | 3                                                                |
|                 10 | 2 (4 when dated after the day entered)                           |
|                 30 | 1 if dated before the day entered, 3 if the same day, 4 if after |
|                 40 | 1                                                                |
|             50, 70 | 2                                                                |
|                 60 | 1 if dated before the day entered, else 2                        |

Any other type gives 3. Split rows leave `+0x32` undefined.

A field whose mask bit is clear is 0. Volume is the volume at `+0x2A` times
the multiplier at `+0x2E`. A quote row with mask 0 holds no value.

Real files use all of these: both series kinds, quote masks 0, 1, 6, 7, 9,
10 and 15, and price types 0, 10, 30, 40, 50 and 60.

A split row is not a quote. It holds the ratio as two
[share64](transactions.md#shares-share64) values, new shares at `+0x10` and old
shares at `+0x18`. Its bytes from `+0x20` on are
undefined. Example (invented): a 3-for-2 split stores 3 at `+0x10` and 2 at
`+0x18`. Neither value is zero. A reverse split stores a new count below the
old one (1 and 10 for a 1-for-10), and a count can be fractional (a 7-for-1 can
be stored as 1 and 0.142857).

Encoded prices are 64-bit little-endian. The low `u32` is the whole part. The
high `u32` is `0x80000000` plus the fraction in units of 1e-8. Example: 123.45
is stored as low `123` and high `0x80000000 + 45000000`. Zero means empty.

A row belongs to the series whose chain contains it. A kind-1 series names its
securities by ticker (`0x0f2` `+0x91`), and one ticker can name several
securities. A kind-2 series names one security by its security reference.
Ignore kind-2 series whose handle is not a security reference.

A security's full quote history combines both series: the quote rows of each
kind-1 series for its ticker, and the quote rows of the kind-2 series for its
reference. When both have a quote for the same security and date, the ticker
series wins.

Within one series, a date can have several rows. Quicken's own rule for
picking one is unverified. A workable precedence, in order:

1. Mask `1`.
2. Mask `3`.
3. Mask `7` or `15`.
4. Mask `9`.
5. Any other mask.

On ties, keep the first row in chain order.

### Latest price

An investment account's [market value](accounts.md#register-dates-and-count)
uses each security's latest price:

1. Take the quote rows that have a close, from both series of the security.
2. Pick the latest date. On that date, a row of the kind-1 series wins over
   one of the kind-2 series, and the precedence above picks among rows of one
   series.
3. Divide its close by the ratio (new over old) of every split row dated after
   it.

For example (invented), a last close of 20.00 followed by a 2-for-1 split
gives a latest price of 10.00. Whether a quote dated after the current day
counts is unverified.

### Prices written by transactions

Saving an investment row adds a quote row to the ticker series of its
security, dated like the row. The price depends on the row's action:

- `Bought`, `BoughtX`, `Sold`, `SoldX` and the reinvestments: the row's price.
- `Added`: the cost per share.
- `Removed`: the basis per share.

Such rows have price type 10, mask 1 (close only) and source code 2. A security
with no series gets a new kind-1 series, put first in the series list. A new
row goes first in its series' chain. A second price on the same date
overwrites that row's close. A `StkSplit` row adds a split row in the same
way.

## Open questions

See [open questions](open-questions.md#securities).
