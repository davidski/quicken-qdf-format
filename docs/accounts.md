# Accounts

In Quicken Classic for Windows 27.1.69.53, the catalog gives the broad
account family. The account record supplies the subtype, IRA designation,
flags and credit limit. Offsets start at the first byte of each record body.
All multibyte integers are little-endian.

## Joining the records

Match the `u16` handle at `0x0a3 +0x04` to the `u32` handle at
`0x080 +0x00`. Reading four bytes on both sides includes two unrelated
bytes from the account record and can silently lose matches.

| Record  | Size | Offset  | Type | Meaning                                 |
| ------- | ---: | ------- | ---- | --------------------------------------- |
| `0x080` |  850 | `+0x00` | u32  | Catalog handle                          |
| `0x080` |  850 | `+0x04` | u8   | Catalog family                          |
| `0x0a3` |  278 | `+0x00` | u32  | Account record ID for child records     |
| `0x0a3` |  278 | `+0x04` | u16  | Catalog handle                          |
| `0x0a3` |  278 | `+0x2a` | u32  | Register row count                      |
| `0x0a3` |  278 | `+0x36` | i64  | Credit limit in cents for credit cards  |
| `0x0a3` |  278 | `+0x66` | u8   | Subtype within the catalog family       |
| `0x0a3` |  278 | `+0xb8` | u16  | IRA designation for investing subtype 2 |
| `0x0a7` |  266 | `+0x8a` | u32  | Financial institution ID (BID)          |
| `0x0ae` |  191 | `+0x06` | u32  | Financial institution ID (BID)          |

The catalog also contains non-account entries. A catalog row can lack a
matching account. Keep missing metadata distinct from zero-valued fields.
For credit cards, a stored zero does not establish whether the user entered
a zero limit or left it unset. Example (invented): a limit of 7,654.32 stores
765432.

A credit card's register rows have the same layout as a banking account's:
charges are negative and refunds and payments positive. Its balance (`0x0a3`
`+0x22`) is the signed sum, so an amount owed is negative.

For category descriptions, group references and tax codes in the same catalog,
see [Categories](categories.md).

## Account families and subtypes

Interpret the subtype only within its family. For example, subtype 5 means
vehicle for an asset and identifies an internal account for investments.

| Family | Meaning     | Selected subtypes                               |
| -----: | ----------- | ----------------------------------------------- |
|      3 | Banking     | 1 savings (unverified)                          |
|      4 | Credit card |                                                 |
|      5 | Cash        |                                                 |
|      6 | Asset       | 3 house, 5 vehicle                              |
|      7 | Liability   | Loans have a `0x0cb` record ([loans](loans.md)) |
|      8 | Investing   | See below                                       |

### Investments

| Subtype | Meaning                                  |
| ------: | ---------------------------------------- |
|       0 | Brokerage                                |
|       1 | 401(k)                                   |
|       2 | IRA family                               |
|       3 | Dividend reinvestment plan (unverified)  |
|       5 | Internal tax impact account              |
|       8 | 529 plan (unverified)                    |

Single mutual fund status is an independent flag. An account can have
subtype 2 and this flag set. Preserve both fields. To match Quicken's IRA
test, require family 8, subtype 2 and a **clear** single mutual fund flag.
The 401(k) test requires family 8 and subtype 1.

### IRA designation

Read `0x0a3 +0xb8` separately from the subtype. A generic IRA has no
specific designation. Do not default it to traditional or infer a designation
from the account name.

| Value | Meaning                    |
| ----: | -------------------------- |
|     0 | IRA, unspecified           |
|     1 | Traditional IRA            |
|     2 | Roth IRA                   |
|     3 | Coverdell ESA (unverified) |
|     4 | Keogh (unverified)         |
|     5 | SEP IRA (unverified)       |
|     6 | SIMPLE IRA (unverified)    |

## Account flags

Test each mask independently against the byte at the given `0x0a3` offset.
A set bit means true.

| Offset  | Mask   | Meaning                    |
| ------- | ------ | -------------------------- |
| `+0x3e` | `0x10` | Hidden in the account list |
| `+0x40` | `0x40` | Hidden in the account bar  |
| `+0x40` | `0x80` | Separate account           |
| `+0x42` | `0x10` | Single mutual fund         |
| `+0x42` | `0x40` | Tax-deferred account       |
| `+0x45` | `0x40` | Closed                     |
| `+0x73` | `0x80` | Positions-only tracking    |

Positions-only (simple) tracking applies to investment accounts. The account
still stores downloaded transactions, but its holdings come from the positions
the institution reports, not from those transactions. The bit is clear on every
non-investment account and on accounts that use full tracking.

## Register dates and count

`0x0a3 +0x4c` and `+0x50` hold the account's first and last register dates
(day u8, month u8, year − 1900 u16). `+0x2a` is the number of register rows.
`+0x22` is an i64 holding the account balance in cents, including every
register row. Adding or removing a row must update it. For an investment
account it is the market value: the cash (the sum of every row's
[cash legs](transactions.md#companion-body-0x0f8)) plus each holding's shares
times the security's latest price, adjusted for any later split. Example
(invented): cash 500.00 and 6 shares last priced at 20.00 before a 2-for-1
split store 56000. A new price, from a transaction or a quote, changes this
value in every investment account holding the security, not only the one
with the row.
Zero there means the count is unknown and is rebuilt from the rows. See
[register dates](transactions.md#register-dates).

## Financial institution ID (BID)

The BID is Quicken's financial-institution ID (the "Quicken BID" shown in an
institution's contact information). Each account stores it in two associated
record types, both keyed by the `0x0a3` account record key:

- `0x0a7` holds it as a `u32` at `+0x8a`.
- `0x0ae` repeats it as a `u32` at `+6`.

Read `0x0a7` first and fall back to `0x0ae`. The two agree where both exist.
A value of 0 means no institution. A BID can remain after an account stops
downloading. The file stores no institution names; the BID is only a number.

Downloaded transactions record the BID they came from;
see [transactions](transactions.md#fitids-0x086). Securities keep a per-BID
security ID; see [securities](securities.md#associated-record-0x0f3).

## Open questions

See [open questions](open-questions.md#accounts).
