# Accounts

This page describes account records (`0x0a3`), their link to the catalog
(`0x080`) and the reconciliation records. The catalog gives the broad account
family. The account record supplies the subtype, IRA designation, flags and
credit limit. Offsets start at the first byte of each record body.

## Joining the records

Join an account to its catalog entry by matching the `u16` handle at `0x0a3`
`+0x04` to the `u32` handle at `0x080` `+0x00`. Do not read four bytes on both
sides. That includes two unrelated bytes from the account record and can
silently lose matches.

| Record  | Size | Offset  | Type | Meaning                                 |
| ------- | ---: | ------- | ---- | --------------------------------------- |
| `0x080` |  850 | `+0x00` | u32  | Catalog handle                          |
| `0x080` |  850 | `+0x04` | u8   | Catalog family                          |
| `0x0a3` |  278 | `+0x00` | u32  | Account record ID for child records     |
| `0x0a3` |  278 | `+0x04` | u16  | Catalog handle                          |
| `0x0a3` |  278 | `+0x1E` | u32  | Description string ID; 0 = none         |
| `0x0a3` |  278 | `+0x2A` | u32  | Register row count                      |
| `0x0a3` |  278 | `+0x36` | i64  | Credit limit in cents for credit cards  |
| `0x0a3` |  278 | `+0x66` | u8   | Subtype within the catalog family       |
| `0x0a3` |  278 | `+0xB8` | u16  | IRA designation for investing subtype 2 |
| `0x0a3` |  278 | `+0xBA` | u16  | Account use                             |
| `0x0a3` |  278 | `+0xBC` | u16  | Account section (sets account intent)   |
| `0x0a7` |  266 | `+0x8A` | u32  | Financial institution ID (BID)          |
| `0x0ae` |  191 | `+0x06` | u32  | Financial institution ID (BID)          |

The catalog also holds categories, whose handles are `0x1000` or higher (see
[categories](categories.md)). Entries below `0x1000` are accounts, including
two that Quicken keeps for its own use (see
[internal accounts](#internal-accounts)). In files seen every account entry
has a matching `0x0a3`. One file had an `0x0a3` with handle 0 and no catalog
entry, left over from an incomplete operation. Do not assume the join always
succeeds, and keep missing metadata distinct from zero-valued fields.

A credit limit of 0 means no limit. A new card starts at 0, and Quicken applies
its credit-limit checks only to a limit above 0. There is no separate "unset"
state, so a limit entered as 0 cannot be told apart from no limit
(**probable**). Example (invented): a limit of 7,654.32 is stored as `765432`.

A credit card's register rows have the same layout as a banking account's:
charges are negative, and refunds and payments are positive. The card's
balance (`0x0a3` `+0x22`) is the signed sum, so an amount owed is negative.

For category descriptions, group references and tax codes in the same catalog,
see [categories](categories.md).

## Account families and subtypes

Interpret the subtype only within its family. For example, subtype 5 means
vehicle for an asset and identifies an internal account for investments.
The Value column is the family number. Families 6 to 8 have their subtypes in
the sections that follow.

|  Value | Meaning     | Selected subtypes                               |
| -----: | ----------- | ----------------------------------------------- |
|      3 | Banking     | 1 savings, any other value checking             |
|      4 | Credit card |                                                 |
|      5 | Cash        |                                                 |
|      6 | Asset       | See below                                       |
|      7 | Liability   | See below                                       |
|      8 | Investing   | See below                                       |

A family 3 account whose handle has account type 7 is an
[internal account](#internal-accounts), not a banking account. Do not label it
checking.

### Assets

Family 6 subtypes:

|   Value | Meaning                                                    |
| ------: | ---------------------------------------------------------- |
|       0 | Other asset                                                |
|       1 | Customer invoices (accounts receivable)                    |
|       3 | House                                                      |
|       5 | Vehicle                                                    |
|       6 | Home inventory value tracking                              |
|       7 | Estimates                                                  |
|  10, 11 | Tax-advantaged spending account, such as an FSA (not 401k) |

Customer invoice and estimate accounts belong to the business edition. Files
seen contain none of those accounts, have no subtype 11, and use subtype 10
for FSAs.

### Liabilities

Family 7 subtypes:

|   Value | Meaning                            |
| ------: | ---------------------------------- |
|       0 | Loan or other liability            |
|       1 | Vendor invoices (accounts payable) |
|       3 | Sales tax                          |

A subtype 0 account is a loan when it has a `0x0cb` record, which holds the
loan terms ([loans](loans.md)). Without a `0x0cb` record, it's a plain
liability. Vendor invoice and sales tax accounts belong to the business edition,
and files seen contain none.

### Investments

Family 8 subtypes:

|   Value | Meaning                                                   |
| ------: | --------------------------------------------------------- |
|       0 | Brokerage (also shown for 4 to 7 and for values above 12) |
|       1 | 401(k), Roth 401(k) or 403(b)                             |
|       2 | IRA family                                                |
|       3 | Dividend reinvestment plan (DRIP)                         |
|       5 | Internal tax impact account (shown as Brokerage)          |
|       8 | 529 plan                                                  |
|    9–12 | Other investments                                         |

Files seen contain no DRIP, 529 or subtype 9 to 12 accounts.

Single mutual fund status is an independent flag. An account can have
subtype 2 and this flag set (see [account flags](#account-flags)). Preserve
both fields. To identify an IRA the way Quicken does, require family 8,
subtype 2 and the single mutual fund flag not set (`+0x42` bit `0x10` is 0).
To identify a 401(k), require family 8 and subtype 1.

### IRA designation

Read `0x0a3` `+0xB8` separately from the subtype. A generic IRA (value 0)
has no specific designation. Don't treat it as traditional.

| Value | Meaning                    |
| ----: | -------------------------- |
|     0 | IRA, unspecified           |
|     1 | Traditional IRA            |
|     2 | Roth IRA                   |
|     3 | Coverdell ESA              |
|     4 | Keogh                      |
|     5 | SEP IRA                    |
|     6 | SIMPLE IRA                 |

Other values have no name. Files seen contain no designations 3 to 6.

## Internal accounts

Quicken keeps three accounts for its own use. They are not accounts the user
created, so leave them out of account lists. Find them by their fields. Their
names are translated text.

| Account                      | Test                                                                                                                     | Notes                                                                                                                                                                                               |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bill presentment placeholder | Account type 7 in the handle's high byte ([handle bytes](state-records.md#account-handle-bytes)) and `0x0a3` `+0x66` = 2 | Catalog family 3 (banking). Named "Unspecified Bill Presentment Account" in the US edition. At most one per file. No register rows. Its handle is often `0x0700` but not always                     |
| Broken transfer account      | Account type 7 in the handle's high byte and `0x0a3` `+0x66` = 1                                                         | Named "Unspecified Account" in the US edition. At most one per file. No register rows of its own. Transactions whose transfer account is missing point to it, with category `[Unspecified Account]` |
| Tax impact account           | Family 8, subtype 5                                                                                                      | Holds register rows. Shown as Brokerage                                                                                                                                                             |

Quicken creates the bill presentment placeholder when it first needs it, and
reuses an existing account of type 7 with subtype 2. It creates the broken
transfer account the same way, with subtype 1. Validate and Repair also
creates it: it points transfers whose other leg is missing at it.

## Account flags

Test each mask independently against the byte at the given `0x0a3` offset.
A set bit means true.

| Offset  | Mask   | Meaning                    |
| ------- | ------ | -------------------------- |
| `+0x3E` | `0x10` | Hidden in the account list |
| `+0x3F` | `0x04` | Reconciled at least once   |
| `+0x3F` | `0x08` | Reconciliation in progress |
| `+0x40` | `0x40` | Hidden in the account bar  |
| `+0x40` | `0x80` | Separate account           |
| `+0x42` | `0x10` | Single mutual fund         |
| `+0x42` | `0x40` | Tax-deferred account       |
| `+0x45` | `0x40` | Closed                     |
| `+0x73` | `0x80` | Positions-only tracking    |

Positions-only (simple) tracking applies to investment accounts. The account
still stores downloaded transactions, but its holdings come from the positions
the institution reports, not from those transactions. The flag is clear on
non-investment accounts and on accounts that use full tracking.

## Account intent

An investment account's intent, Investment or Retirement, is shown in the
account's display options and decides where the account appears in the
account bar. It follows the section code at `0x0a3` `+0xBC`, not the
tax-deferred flag or the subtype. Investment accounts have use 3 at `+0xBA`.

|   Value | Intent     |
| ------: | ---------- |
|       4 | Investment |
|       5 | Retirement |

Other use and section pairs seen are (0, 0), (2, 1), (2, 2), (2, 3), (4, 6)
and (4, 7). Their meanings are not known.

## Register dates and count

`0x0a3` `+0x4C` and `+0x50` hold the account's first and last register dates
(day `u8`, month `u8`, year − 1900 `u16`). `+0x2A` is the number of register
rows. A zero there means the count is unknown and must be rebuilt from the
rows. See [register dates](transactions.md#register-dates).

`+0x22` is an `i64` holding the account balance in cents, including every
register row. Adding or removing a row must update it.

For an investment account, the balance is the market value. It is the cash
(the sum of every row's [cash legs](transactions.md#companion-body-0x0f8))
plus each holding's shares times the security's
[latest price](securities.md#latest-price). For example
(invented), cash 500.00 and 6 shares last priced at 20.00 are stored as a
total of `62000`. A new price, from a transaction or a quote, changes this
value in every investment account holding the security, not only the one with
the row.

## Financial institution ID (BID)

The BID is Quicken's financial-institution ID (the "Quicken BID" shown in an
institution's contact information). Each account stores it in two associated
record types, both keyed by the `0x0a3` account record key:

- `0x0a7` holds it as a `u32` at `+0x8A`.
- `0x0ae` repeats it as a `u32` at `+0x06`.

Read `0x0a7` first and fall back to `0x0ae`. The two agree where both exist.
A value of 0 means no institution. A BID can remain after an account stops
downloading. The file stores no institution names. The BID is only a number.

Downloaded transactions record the BID they came from
(see [transactions](transactions.md#fitids-0x086)). Securities keep a per-BID
security ID (see [securities](securities.md#associated-record-0x0f3)).

## Reconciliation

Two associated record types hold reconciliation data. Both refer to the account
by its `0x0a3` record key.

**Current statement (`0x0a6`).** One 132-byte record per account, keyed by the
account record key. It holds the most recent statement, including one that is
still in progress.

| Offset  | Width | Meaning                                                                                                                        |
| ------- | ----: | ------------------------------------------------------------------------------------------------------------------------------ |
| `+0x00` |     4 | Account record key                                                                                                             |
| `+0x04` |     4 | String ID of a text box on the Bank Statement Information page; 0 in files seen                                                |
| `+0x08` |     4 | String ID, as above; 0 in files seen                                                                                           |
| `+0x0C` |     4 | String ID, as above; 0 in files seen                                                                                           |
| `+0x10` | 6 × 4 | Six more string IDs of that page; 0 in files seen                                                                              |
| `+0x28` |     8 | Service-charge amount, i64 cents; 0 in files seen, reset to 0 when a reconciliation is finished                                |
| `+0x30` |     2 | Credit card: statement date in the old packed form (day + 32 × month + 512 × (year − 1900)). Other accounts: 0                 |
| `+0x34` |     2 | Service-charge category handle (credit card: a second old-form date, meaning unknown)                                          |
| `+0x38` |     8 | Interest-earned amount, i64 cents (credit card: finance charge); 0 in files seen, reset to 0 when a reconciliation is finished |
| `+0x40` |     2 | High word of the interest category pair; 0 on banking accounts                                                                 |
| `+0x44` |     2 | Interest-earned category handle (credit cards use an expense category, others an income one)                                   |
| `+0x48` |     4 | Balance-adjustment category or account handle                                                                                  |
| `+0x50` |     4 | Second category pair read with it; the low half holds a handle                                                                 |
| `+0x58` |     2 | Choice of adjustment option, 0 to 3                                                                                            |
| `+0x5A` |     2 | Account handle chosen for the adjustment                                                                                       |
| `+0x5C` |     4 | Statement ending date; 0 = never reconciled                                                                                    |
| `+0x60` |     4 | Service-charge date, kept for the next reconcile                                                                               |
| `+0x64` |     4 | Interest-earned date, kept for the next reconcile                                                                              |
| `+0x68` |     8 | Statement ending balance, i64 cents. Zero on investment accounts                                                               |
| `+0x70` |     8 | Investment accounts only; 0 in files seen                                                                                      |
| `+0x78` |     8 | Investment accounts only; 0 in files seen                                                                                      |

After the user finishes a reconciliation (Finish), `+0x60` and `+0x64` each
move forward one calendar month. The two amounts (`+0x28` and `+0x38`)
reset to 0. Until then they
hold the day of the reconcile. With nothing entered, both default to the
statement ending date. Credit cards leave both at 0. The category and option
fields at `+0x30` to `+0x5A` are likely readings. Bytes from `+0x80` are
zero.

**Statement history (`0x09c`).** One 100-byte record per completed
reconciliation. An unfinished reconciliation adds none.

| Offset  | Width | Meaning                                                                           |
| ------- | ----: | --------------------------------------------------------------------------------- |
| `+0x00` |     4 | Record key                                                                        |
| `+0x04` |     4 | Account record key; may name an account that no longer exists                     |
| `+0x08` |     4 | Statement date as Quicken lists it (below)                                        |
| `+0x0C` |     4 | Statement period start date; often `0xFFFF0C02` or `0x00000102`, which mean unset |
| `+0x10` |     8 | Statement opening balance, i64 cents                                              |
| `+0x18` |     8 | Statement ending balance, i64 cents                                               |

`+0x08` is the statement ending date on online accounts. On every other account
it is the date of the latest row marked in that reconciliation. The ending dates
of past statements of those other accounts are not stored. Only the current
statement's ending date is kept, in `0x0a6` `+0x5C`.

`+0x20` is a flag word, 0 in files seen. All other bytes are zero.

The companion `0x0f8` of a reconciled row holds the key of its statement at
`+0x48`. 0 means none.

For one account, each record's opening balance usually equals the previous
record's ending balance, but not always: files show breaks between consecutive
completed statements. Do not derive one record's opening from the previous
record's ending.

`0x0a6` describes the latest reconciliation, finished or not: `+0x5C` and
`+0x68` hold its statement date and ending balance. While a reconciliation is
unfinished, the account's `0x0a3` `+0x3F` bit `0x08` is set, the rows marked
so far stay cleared (status 1), and their `0x0f8` `+0x48` stays 0. Finish
marks them reconciled and links them to the new `0x09c` record.

Creating a banking or credit card account adds a first record for the
account's Opening Balance row. `+0x08` and `+0x0C` both hold the opening date,
`+0x10` is 0 and `+0x18` is the opening balance. The row's `0x0f8` holds its
key at `+0x48`, so the Opening Balance row counts as reconciled. The
account's `0x0a6` stays zero apart from its key. Investment accounts get no
record.

A record with `+0x08` 0 and both balances 0 is likely such a first record for
an account that had no reconciled rows when it was created. In files seen, every
such record is its account's first.

Example (invented): an account first reconciled to a statement dated
2025-01-31 with opening balance 5,000.00 and ending balance 7,126.55 has
`0x0a6` `+0x5C` = 2025-01-31 and `+0x68` = 712655, and one `0x09c` record with
`+0x10` = 500000 and `+0x18` = 712655.

## Opening balance

No account field holds the opening balance. It is the amount at `0x0f7`
`+0x24` of the account's Opening Balance row, an ordinary register row whose
category (`+0x4E`) is the account itself. Quicken changes the opening balance
by changing that row.

The Opening Balance row that Quicken writes when it creates an account is the
account's first row in date and `+0x0A` order, and its `+0x0A` is 0. The other
fields depend on the family:

| Family               | Payee (US edition)   | `+0x5A` | `+0x5F`         | Amount copies     | `0x09c` statement                           |
| -------------------- | -------------------- | ------- | --------------- | ----------------- | ------------------------------------------- |
| Banking, credit card | Opening Balance      | `0x04`  | 8 (reconciled)  | `+0x24` only      | Yes: `+0x10` is 0, `+0x18` equals `+0x24`   |
| Asset, liability     | Opening Balance      | `0x02`  | 0               | `+0x24` only      | None                                        |
| Investing            | Opening Cash Balance | `0x02`  | 0               | All, when nonzero | None                                        |

On a banking or credit card account the row's `0x0f8` holds that statement's
key at `+0x48` (see [reconciliation](#reconciliation)).

Other rows can also have the account as their category: an asset's balance
updates, a loan's balance adjustments and adjustments made when reconciling.
Quicken dates them after the Opening Balance row and gives them `+0x0A` 333 or
666 outside investment accounts.

Files with a long history do not always follow these rules. In such files:

- Many accounts have no row whose category is the account, and so no Opening
  Balance row.
- An Opening Balance row need not be the account's first row, because older
  rows can be entered later.
- Opening Balance rows outside investment accounts can have `+0x0A` 333 or
  666, and some have every amount copy set.
- An account can have two Opening Balance rows, or rows whose category is the
  account but none that is an Opening Balance row.

No field marks the Opening Balance row in every case. Taking the earliest row
(by date, `+0x0A` and register reference) whose category is the account finds
it whenever it exists, but in an account without one it picks a different row.
Treat the result as a best guess, and treat an account without such a row as
having no recorded opening balance.

## Account extensions

These associated records of `0x0a3` are keyed by the account record key at
`+0x00`. Text fields hold [string pool](strings.md) IDs.

### CheckFree setup (`0x0a4`)

52 bytes. String IDs from `+0x04` hold CheckFree bill-pay setup text. Reading
an account's CheckFree data creates an empty record, zero apart from the key,
so most records are empty. The field meanings are not known. Status:
**probable**.

### Vehicle details (`0x0a9`)

22 bytes, on vehicle asset accounts. Status: **confirmed** for the positions,
**probable** for the names.

|  Offset | Width | Meaning                  |
| ------: | ----: | ------------------------ |
| `+0x00` |     4 | Account record key       |
| `+0x04` |     4 | Make, string ID          |
| `+0x08` |     4 | Model, string ID         |
| `+0x0C` |     2 | Model year               |
| `+0x0E` |     4 | Unknown, 0 in files seen |

### House details (`0x0ab`)

44 bytes, on house asset accounts. Status: **confirmed** unless marked.

|  Offset | Width | Meaning                                                                        |
| ------: | ----: | ------------------------------------------------------------------------------ |
| `+0x00` |     4 | Account record key                                                             |
| `+0x04` |     4 | Flags. Bit `0x02`: the home-value banner was closed                            |
| `+0x08` |     4 | Street, string ID                                                              |
| `+0x0C` |     4 | ZIP code, string ID                                                            |
| `+0x10` |     4 | Unknown                                                                        |
| `+0x14` |     4 | City, string ID                                                                |
| `+0x18` |     4 | State, string ID                                                               |
| `+0x1C` |     4 | String ID, empty in files seen. Cleared when Quicken saves a copy of the file  |
| `+0x20` |     4 | String ID, short code-like text (unknown)                                      |
| `+0x24` |     4 | String ID, a date written as text (probable)                                   |
| `+0x28` |     4 | Unknown small integer                                                          |

Closing the home-value banner on a house account that has no `0x0ab` record
adds one, holding only the account key and flag bit `0x02`.

### Web pages (`0x0cd`)

The financial institution's web pages for an account. The record is variable
length: the 1,031-byte item size is the maximum. Status: **confirmed**.

|  Offset | Width | Meaning                                       |
| ------: | ----: | --------------------------------------------- |
| `+0x00` |     4 | Account record key                            |
| `+0x04` |     2 | Page slot: 0 home, 1 activity, 2 extra        |
| `+0x06` |   n/a | URL, NUL-terminated, at most 1,025 bytes      |

A missing slot, or a record whose URL is empty, means no URL is set.

## Records of a new account

A banking account created in Quicken has these records. Each record is new
unless the table says otherwise.

| Record          | Contents                                                                                                                                                                           |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0x080`         | Catalog entry, keyed by the account handle, with the name in a 32-byte field at `+0x05`. Handles run per group: banking 1, 2, 3, credit cards `0x300`, `0x301`                     |
| `0x0a3`         | Account record, with the name's string ID at `+0x1A`. `+0x66` is 0 for checking, 1 for savings, and `+0x67` is 4                                                                   |
| `0x0a6`         | Current statement, zero apart from the key                                                                                                                                         |
| `0x0a7`         | Online data. `+0x04` is the creation time in Unix seconds, followed by 10 random bytes                                                                                             |
| `0x16e`         | Per-account record: key, then the account handle at `+0x04`, zero after that                                                                                                       |
| `0x09c`         | First statement record (see [reconciliation](#reconciliation))                                                                                                                     |
| `0x0f7`/`0x0f8` | The Opening Balance row. Its payee is "Opening Balance" and its category is the account itself. The amount is at `0x0f7` `+0x24` only; `+0x93`, `+0xA3` and `0x0f8` `+0x13E` are 0 |
| `0x156`         | Two client IDs: class 1 with the next serial, class 3 with the account record key                                                                                                  |
| `0x096`         | Identity links to the `0x080`, `0x0a3` and `0x0f7` records, in one group                                                                                                           |
| `0x116`         | Changed: the account handle is added to each Home tile filter ([named filters](state-records.md#named-filters-0x116))                                                              |
| File header     | Changed: the next-handle slot of the account's group ([file header](record-index.md#file-header-0x001))                                                                            |

A credit card's records are the same, with the balance owed negative. The
account record's credit limit (`+0x36`) starts at 0.

A brokerage account differs in three ways. Its opening row has payee "Opening
Cash Balance" and flags `0x02`, and carries the amount in every copy (`0x0f7`
`+0x24`, `+0x93`, `+0xA3` and `0x0f8` `+0x13E`). It gets no `0x09c`
statement record. Its name string starts with 7 uses, not 3.

A new vehicle (asset family 6, subtype 5) opens at its purchase price with an
Opening Balance row whose amount is at `+0x24` only, and gets no `0x09c`. A
current value different from the price adds a balance-update row on the setup
day: no payee, category the account itself, flags `0x04`, status R and every
amount copy set. The model year is a u16 at `+0x0C` of a 22-byte `0x0a9`
record keyed by the account record key (see
[vehicle details](#vehicle-details-0x0a9)). The name string starts with 6 uses.

A new loan is described in [loans](loans.md#a-new-loan).

### Fields of a new account

Each record of a new account is zero except for the fields below, for every
kind seen:

- `0x080`: the key (the handle), the family at `+0x04` and again at `+0x2A9`,
  the name at `+0x05`, and u32 7 at `+0x32A` and `+0x32E`.
- `0x0a7`: the key, the creation time, 10 random bytes and u16 `0xABCD` at
  `+0x12`.
- `0x0a3`: its key, handle, name string ID and totals, and the fields in the
  table below.

Values are as Quicken writes them when it creates the account. The table gives
a new savings account's values. Its last column lists the kinds that start with
a different value. A blank cell means all kinds match.

| Offset   | Width | Initial value (savings) | Other kinds, where different                                    |
| -------- | ----- | ----------------------- | --------------------------------------------------------------- |
| `+0x2E`  | u16   | 1001                    |                                                                 |
| `+0x32`  | u8    | 100                     |                                                                 |
| `+0x3E`  | u8    | 1                       | 0 brokerage and IRA                                             |
| `+0x40`  | u8    | 1                       | 0 asset and loan                                                |
| `+0x42`  | u8    | 0                       | `0x40` IRA                                                      |
| `+0x66`  | u8    | 1                       | 0 checking, card, brokerage and loan, 2 IRA, 3 house, 5 vehicle |
| `+0x67`  | u8    | 4                       |                                                                 |
| `+0x71`  | u8    | 0                       | `0x20` brokerage and IRA                                        |
| `+0xB8`  | u8    | 0                       | IRA designation                                                 |
| `+0xBA`  | u8    | 2                       | 3 brokerage and IRA, 0 asset, 4 loan                            |
| `+0xBC`  | u8    | 2                       | 1 checking, 3 card, 4 brokerage, 5 IRA, 0 asset, 7 loan         |
| `+0xBE`  | u16   | `0xFFFF`                | 0 asset                                                         |
| `+0xC0`  | u16   | `0xFFFF`                |                                                                 |
| `+0xE4`  | u16   | 0                       | Loan type: `0x190` mortgage, `0x191` other loan                 |
| `+0x108` | u8    | 5                       |                                                                 |

An IRA's `0x0a7` also has u16 `0x1DD0` at `+0x2E` (meaning unknown). A
loan's has the rate text's string ID at `+0x28` and, for a mortgage, 2 at
`+0x89`.

Each new catalog entry, account or category, uses up one value of the `0x080`
next key ([record index](record-index.md)). A category takes that value as its
handle. An account's handle comes from its group, so its value goes unused.

The first investing account in a file also adds Quicken's investment
categories ([internal categories](categories.md#internal-categories)).

A new IRA is the same as a brokerage, with subtype 2 at `+0x66`, the IRA
designation at `+0xB8` (1 Traditional, 2 Roth), and 9 name uses.

Clicking OK in Account Details sets `0x0a3` `+0x41` to 1, clears `+0x67`,
writes the current date to `+0xCE` and `+0xD2`, and creates an `0x0a8` record
for the account, zero apart from its key. A brokerage gets no `0x0a8`. Account
Details also clears `0x0a3` `+0x108`. On an IRA, viewing Account Details
creates the `0x0a8`.

## Open questions

See [open questions](open-questions.md#accounts).
