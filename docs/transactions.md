# Transactions

Each register transaction is one `0x0f7` record. Associated records keyed by
its register reference hold the rest: split lines (`0x0b3`), a companion
body (`0x0f8`), investment lot assignments (`0x0f9`), and notes and flags
(`0x113`). Amounts are signed 64-bit cents.

```text
0x0f7 register row (+0x00 register ref)
  ├─ 0x0b3 split lines        (+0x00 = register ref)
  ├─ 0x0f8 companion body     (+0x00 = register ref)
  ├─ 0x0f9 lot assignments    (+0x00 = register ref)    see investment lots
  ├─ 0x113 note and flag      (record ID = register ref)
  ├─ +0x04 ──► 0x080 account
  ├─ +0x4E ──► 0x080 category or transfer account
  ├─ +0x52 ──► 0x07f tag
  ├─ +0x63 ──► 0x000 string pool (payee)
  ├─ +0x67 ──► 0x000 string pool (memo)
  └─ +0x85 ──► 0x0f2 security (investment rows)
```

## Register row (`0x0f7`)

Item size 211 bytes. The fields are:

|  Offset | Width | Meaning                                                                                                                                                                                                                       |
| ------: | ----: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `+0x00` |     4 | Register reference                                                                                                                                                                                                            |
| `+0x04` |     2 | Account handle (`0x080` `+0x00`)                                                                                                                                                                                              |
| `+0x06` |     1 | Day                                                                                                                                                                                                                           |
| `+0x07` |     1 | Month                                                                                                                                                                                                                         |
| `+0x08` |     2 | Year − 1900                                                                                                                                                                                                                   |
| `+0x0A` |     4 | Register sort key; see [check numbers](#check-numbers) and [register order](#register-order)                                                                                                                                  |
| `+0x0E` |     2 | `0xFFFF` on every row seen. Meaning not known. It is the last field of the register-order key copied into `.IDX`                                                                                                              |
| `+0x10` |    20 | Cloud sync ID: u16 3, u16 type (4), 8 zero bytes, then a u64 ID at `+0x1C`. Often all zero. It is a different identifier from the client GUID in `0x156`                                                                      |
| `+0x24` |     8 | Amount, signed cents; on investment rows the carried cost basis; see [investment amounts](#investment-amounts)                                                                                                                |
| `+0x2C` |    13 | Check number, text or number; see [check numbers](#check-numbers)                                                                                                                                                             |
| `+0x3D` |     3 | Cleared date: day, month, year − 1900, one byte each; 0 when unset. Not the statement date                                                                                                                                    |
| `+0x4E` |     4 | Category handle, or account handle for a transfer                                                                                                                                                                             |
| `+0x52` |     4 | Tag handle (`0x07f` `+0x00`)                                                                                                                                                                                                  |
| `+0x56` |     4 | Register reference of the other side of a transfer; see [transfers](#transfers)                                                                                                                                               |
| `+0x5A` |     1 | Bit field, mostly unknown. Quicken writes `0x12` on both sides of a transfer and `0x22` on a split row, and adds `0x10` to a split row that has transfer lines. See [adding a split or transfer](#adding-a-split-or-transfer) |
| `+0x5F` |     4 | Flags; see [flags](#flags)                                                                                                                                                                                                    |
| `+0x63` |     4 | Payee string ID: the payee as displayed, after renaming                                                                                                                                                                       |
| `+0x67` |     4 | Memo string ID; 0 = none; see [memo](#memo)                                                                                                                                                                                   |
| `+0x77` |     1 | `0x11` on every row seen. Meaning not known                                                                                                                                                                                   |
| `+0x85` |     4 | Security reference (`0x0f2` `+0x00`); investment rows only                                                                                                                                                                    |
| `+0x89` |     8 | Shares, signed share64; investment rows only                                                                                                                                                                                  |
| `+0x91` |     2 | Investment action code (below); 0 on rows that are not investment rows                                                                                                                                                        |
| `+0x93` |     8 | Investment amount, signed cents; see [investment amounts](#investment-amounts)                                                                                                                                                |
| `+0x9B` |     8 | Minus the value brought in from another account: cash, or the basis on `Added` and `Removed`; see [fields by action](#investment-row-fields-by-action)                                                                        |
| `+0xA3` |     8 | Change in the investment account's cash, cents                                                                                                                                                                                |
| `+0xAB` |     8 | Commission or fee, cents; 0 on rows that are not trades                                                                                                                                                                       |
| `+0xB3` |     4 | Employee stock options: register reference (`+0x00`) of the row's `Grant` row; 0 = none, and on the `Grant` row itself; see [employee stock option grants](investment-lots.md#employee-stock-option-grants)                   |
| `+0xC3` |    16 | Row GUID, version 4, little-endian GUID bytes, unique to the row. Zero on a few rows                                                                                                                                          |

Other bytes are unknown.

A handle at `+0x4E` that matches an account in the `0x080` catalog is a
transfer. Otherwise it is a category. On a split row (flags bit 0), `+0x4E` is
the first line's handle instead (see [adding a split or
transfer](#adding-a-split-or-transfer)). Test bit 0 before reading `+0x4E`.
Resolve the handle through [accounts](accounts.md) or [categories](categories.md).

### Flags

`+0x5F` is a `u32` bit field.

| Bits | Meaning                                                                                                                                                                                                                                          |
| ---: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|    0 | Has split lines: a `0x0b3` record exists for the row                                                                                                                                                                                             |
|    1 | Set by Quicken on the rows it writes as a transfer side. Other rows also have it, and some transfer sides lack it, so it is not a transfer test                                                                                                  |
|  2–3 | Cleared status: `0` uncleared, `1` cleared, `2` reconciled                                                                                                                                                                                       |
|   15 | Paycheck deposit ([paychecks](paychecks.md#register-link-0x0f8-0x150))                                                                                                                                                                           |
|   16 | Has lot assignments in `0x0f9` ([investment lots](investment-lots.md))                                                                                                                                                                           |
|   17 | Voided; the amount of a voided register row is 0                                                                                                                                                                                                 |
|   18 | Placeholder entry; the target shares are in the companion body at `+0x118`                                                                                                                                                                       |
|   19 | Backfill shares row; its pair is in the companion body at `+0x128`                                                                                                                                                                               |
|   20 | Backfill cash row; its pair is in the companion body at `+0x128`                                                                                                                                                                                 |
|   24 | Row created by accepting a downloaded transaction as new ([downloaded transactions](#downloaded-transactions-0x13c)). A typed row matched to a download lacks it. Older versions did not set it, so rows from before about late 2010 lack it too |
|   25 | Shares transferred out; see [share transfers](#share-transfers)                                                                                                                                                                                  |

Other bits are unknown.

### Check numbers

`+0x2C`–`+0x38` is a 13-byte union. The `u32` at `+0x2C` decides which form
it holds:

- **Nonzero: text.** Windows-1252, NUL-terminated, at most 12 characters
  shown. The first byte can be NUL while the `u32` is nonzero. The check
  number is then empty, and the bytes from `+0x30` are leftover text, not a
  number. Test the `u32`, not the first byte.

- **Zero: number.** `+0x30` is an `i32`. Positive is the check number,
  0 means none, and negative values are codes:

  | Value | Shown as                                               |
  | ----: | ------------------------------------------------------ |
  |    −1 | `Print`                                                |
  |    −3 | `Sent` in the payment list, blank in the main register |
  |    −4 | `FIXED`                                                |
  |    −5 | `Send`                                                 |
  |    −6 | `DEP`                                                  |
  |    −7 | `TXFR`                                                 |
  |    −8 | `ATM`                                                  |
  |    −9 | `EFT`                                                  |
  |   −11 | `OXfr` (online transfer)                               |

  −2 and −10 show nothing, and no writer for them is known. Only −6 and −8
  have been seen in files.

The number at `+0x30` is stored as is, with no offset. `+0x0A` is a separate
`i32`, the register sort key. Its value is the check number plus 1000 for a
numeric check, and otherwise 333 for deposits and 666 for payments. A split
row follows its total: 333 when the total is positive and 666 when it is
negative. Opening Balance rows use 0. An ordinary banking row with a zero amount
gets 333, as a deposit. The value can be
stale: a row can keep 666 after a number is entered at `+0x30`. Read the check
number from `+0x2C`, not from `+0x0A`. On investment rows `+0x0A` has a fixed
value (see [register order](#register-order)).

Example (invented): check 1205 has `0` at `+0x2C`, 1205 at `+0x30` and 2205 at
`+0x0A`. A deposit marked `DEP` has `0` at `+0x2C`, −6 at `+0x30` and 333 at
`+0x0A`.

### Memo

`+0x67` is a `u32` [string pool](strings.md) ID, and 0 means the row has no
memo. Memos are interned, so rows with the same memo text share one ID.
Split-line memos are stored separately, in each [split line](#split-lines-0x0b3)
at `+0x08`.

### Register order

Rows of an investment account are ordered by date, then by `+0x0A` read as a
signed 32-bit integer, then by register reference. The order covers every row
of the account, including rows with action 0. A row's position in this order
is its 1-based register key.

On investment rows `+0x0A` is 0, with two exceptions:

- −1 on stock-split rows (action 21).
- 10000 on placeholder entries, which are `Added` and `Removed` rows with bit
  18 of the flags at `+0x5F` set. These are older entries that stand in for
  holdings of unknown cost.

Because `+0x0A` is usually 0, the register reference breaks most ties. See
[check numbers](#check-numbers) for `+0x0A` on other rows.

### Register dates

A row's date at `+0x06` is repeated in other places, and the copies must agree:

- The `.IDX` row at `+0x0A`, `+0x32` and `+0x40`, and the `.IDX` lists 1 and
  3 in register order ([register index](container.md#register-index-idx)).
- The account's last register date at `0x0a3 +0x50`
  ([accounts](accounts.md#register-dates-and-count)).
- The payee's latest date at `0x125 +0x08` (below).

Type `0x125` (44 bytes, stored at full length) has one row per payee:

- `+0x00`: record key. It has no meaning of its own.
- `+0x04`: payee [string](strings.md) ID. It names a payee, not a register row.
- `+0x08`: the latest register date for that payee (day `u8`, month `u8`,
  year − 1900 `u16`).
- `+0x0C` to `+0x2B`: zero.

A payee has a row only while at least one register row uses it. A memorized
transaction alone does not keep one. The `0x125` `+0x04` reference does not
count toward the string's usage count. When a row's payee at `+0x63` changes,
the `0x125` rows must follow. Quicken does not refresh them when it opens a
file.

The consistent state, which file validation rebuilds, has one row for each
payee used by a register row with a nonzero amount. A row with zero at both
`+0x24` and `+0xA3` does not count, although entering such a row adds a
`0x125` row for its payee. Each `0x125` row is dated with that payee's
latest counted register row. File validation deletes every `0x125` record and
writes them again under new keys, assigned while walking the register from the
highest reference down. Key order is therefore arbitrary, and a writer may
assign keys in any order. Ordinary editing only ever moves a date forward.
When a payee's latest row moves to another payee, the date can be left later
than any of the payee's remaining rows. A writer should store the consistent
value.

### Changing a payee

Changing a row's payee also changes:

- the string usage counts (old −1, new +1, or a new string with count 1),
- the row's [`.IDX`](container.md#register-index-idx) payee copy at `+0x3C`,
- the `0x125` rows. The new payee gets a row or a later date. The old payee's
  date becomes the latest of its remaining rows, or its row is removed when
  none remain.

### Rows with no account

A register row can have account handle 0 (`+0x04`) and no `0x0f8`. Such a
row holds only its reference, date and amount, with an `0x096` link and an
`.IDX` row. It belongs to no account register, but an account's stored
balance (`0x0a3` `+0x22`, see [accounts](accounts.md)) can still include its
amount. A reader should skip rows whose account handle matches no `0x0a3`
record, and recompute a balance from the account's rows rather than trust the
stored one.

### Adding a row

A new register row needs, besides its `0x0f7`:

- A `0x0f8` companion body keyed by the same register reference. Type `0x0f8`
  does not use the next-key table.
- A `0x096` identity link to the row.
- A `0x125` payee row when the payee is new.
- The account's balance, row count and last date in `0x0a3`
  ([accounts](accounts.md#register-dates-and-count)).
- A `.IDX` row and list entries ([register index](container.md#register-index-idx)).

`0x0f7` `+0xC3` is a 16-byte version-4 GUID unique to the row, stored as
little-endian GUID bytes.

A full `.IDX` table, with every row slot used, is valid.

An ordinary banking row that the user typed has these values:

- The amount at `+0x24`, `+0x93` and `+0xA3`, and in its `0x0f8` at `+0x13E`.
- `+0x5A` = `0x02`, and 0 at `+0x56` and `+0x5F`.
- `+0x0A` = 333 for a deposit and 666 for a payment.
- `0xFFFF` at `+0x0E` and `0x11` at `+0x77`. A writer should copy both values.
- A `0x0f8` that holds only the register reference, the ID at `+0x04` and the
  amount at `+0x13E`. Every other byte is zero.

An Opening Balance row differs: the amount is at `+0x24` only, `+0x0A` is 0,
`+0x5A` is `0x04`, `+0x5F` is 8 and its `0x0f8` ID is zero.

A file whose new rows have a zero `0x0f8` ID opens and validates, so a writer
need not generate one.

### Adding a split or transfer

A split row sets `+0x4E` to its first line's handle, whatever kind it is.
When line 0 is a transfer line, `+0x4E` is that line's account handle (below
`0x1000`). The row also sets `+0x56` to `0xFFFFFFFF`, `+0x5A` to `0x22` and
`+0x5F` to 1. It also has a
[`0x0b3`](#split-lines-0x0b3) record and a 2,546-byte `0x128` record, both
keyed by the register reference. The `0x0b3` index uses 14-byte entries (key
and sequence).

The `0x128` record is optional. Splits added by QIF import have none (`.IDX`
`+0x68` is 0). Their lines hold only the handle, tag, memo ID, amount and, on
transfer lines, the counterpart reference at `+0x18`. Every other byte is
zero, so `+0x25` and the line ID at `+0x31` are 0. Lines the user typed also
have `0x00050002` at `+0x25` and take line IDs from the `0x038` next key.
Quicken adds one class-7 [`0x156`](memorized-transactions.md#client-id-map-0x156)
row for each typed line and none for an imported line.

Both forms are valid. A writer that writes imported-form lines needs no
`0x128` and no `0x156` rows, and leaves the `0x038` next key alone. A writer
that writes typed-form lines should add the `0x156` rows.

A transfer is two rows, one per account. Each row has `+0x5A` = `0x12` and
`+0x5F` = 2. Each row's `+0x4E` is the other account's handle and its `+0x56`
is the other row's reference. Where the amount is stored depends on the side:

- **Side entered by the user:** has the lower reference. It holds the amount
  at `+0x24`, `+0x93` and `+0xA3`, and in its `0x0f8` at `+0x13E`. Its `0x0f8`
  ID at `+0x04` is set.
- **Payment side not entered by the user:** holds the amount in the same four
  places, but its `0x0f8` ID is zero.
- **Deposit side not entered by the user:** holds the amount only at `+0x24`.
  Its `0x0f8` is zero apart from the register reference.

Both shapes are valid stored states. Which account a writer treats as the
entered one is the writer's choice.

For example (invented), a card payment of 25.00 entered in the card's register
stores the card's +25.00 deposit first and then the checking account's −25.00
payment. Both rows hold all three amounts.

Each row has its own `0x0f8`, `0x096` link and `.IDX` row, and both accounts'
balance, row count and last date change.

### Deleting a row

Deleting a register row [frees](record-index.md#deleting-a-record) its
`0x0f7`, its `0x0f8`, its `0x096` link and any
[note and flag](transaction-annotations.md) record. A split also frees its
`0x0b3` records (every sequence) and its `0x128`, if any. Deleting either
side of a transfer deletes both rows.

Deleting a split with transfer lines (`+0x5A` = `0x32`, which is `0x22 | 0x10`)
also deletes each counterpart row. A counterpart shared by several lines is
deleted once.

Other records change as follows:

- **Strings:** the usage counts of the row's payee and memo drop by one. The
  strings stay. Split-line memos keep their counts.
- **`0x125`:** the payee's row is removed when the payee has no register rows
  left. Otherwise its date is the latest date of the remaining rows.
- **`0x0a3`:** balance, row count and last date are recomputed. The last date
  can go down.
- **Memorized transactions:** kept.
- **`.IDX`:** the row's slot is cleared (ref 0), and rows are not renumbered.
  Each list drops the row's number, later entries move down and the tail is
  zeroed. Each list header's `+0x08` count drops, and its `+0x18` counter rises
  by one per deleted row.

### Splits with a transfer line

A split line whose `+0x00` handle is below `0x1000` is an account handle. Such
a line is a transfer line. Its `+0x18` holds the register reference of the
counterpart row in that account, or 0 when there is none. Zero-amount lines to
an investing account may or may not have a counterpart. Zero-amount lines to a
liability account always have one.

- **Split row:** `+0x56` stays `0xFFFFFFFF`. With a nonzero transfer line,
  `+0x5A` gains bit `0x10` and `+0x5F` gains bit `0x2`. When line 0 is a
  transfer line, `+0x4E` is its account handle.
- **Counterpart:** an ordinary other-side row in the target account. It has the
  split's date and payee, `+0x24` = minus the line amount, `+0x4E` = the
  split's account and `+0x56` = the split's reference. Most investment
  counterparts follow this. A minority keep `+0x4E` = 0. Its memo at `+0x67` is
  the line's memo ID and its tag is the line's tag. It has its own `0x096`
  link, whose group may or may not match the split's.
  - A deposit counterpart holds the amount at `+0x24` only. Its `0x0f8` is zero
    apart from the register reference, as on a transfer's deposit side not
    entered by the user.
  - A payment counterpart is the same: the amount at `+0x24` only, zero at
    `+0x93`, `+0xA3` and `0x0f8` `+0x13E`, and a `0x0f8` that is all zero.
  - Banking targets, and liability targets such as a loan payment's principal
    ([loans](loans.md#payments-in-the-register)), use `+0x5A` = `0x12` and
    `+0x5F` = 2.
  - Investment targets use action XIn (`0x16`) or XOut (`0x17`). For a line
    that moves cash into an IRA (account subtype 2, see
    [accounts](accounts.md#investments)), the counterpart is a `ContribX`
    (`0x2C`) that carries the [tax year](#contribution-tax-year-contribx).
    Its `0x0f8` `+0x12C` holds the handle of the split's account.
- **Unlinked lines:** a nonzero transfer line can have `+0x18` = 0 while a
  row in the target account has the split's date, minus the line amount and
  `+0x4E` = `+0x56` = 0. Everything else about the pair matches a linked
  one, the counterpart's `0x0f8` included. The two rows are not linked, and
  a reader can pair them only by account, date and amount.
- **Several lines to one account:** the target account's family seems to
  decide.
  - Lines to the same liability account (loan payments) share one counterpart
    whose amount is minus their sum.
  - Lines to the same investing account get one counterpart each, XIn or XOut.
    One split of two opposite-signed lines shared one counterpart carrying the
    net amount.
  - Lines to the same banking account share one counterpart whose amount is
    minus their sum. Its memo at `+0x67` is the first such line's memo.

### Category changes

The category handle at `+0x4E` has no copies elsewhere. Changing the category
of a row that is neither a split nor a transfer needs no other record changes.
No stored category totals were observed to change.

### Transfers

`+0x56` holds the register reference of the matching row in the other
account. The values `0` and `0xFFFFFFFF`, and the row's own reference, all mean
that the row has no such link.

For investment rows, `+0x56` is the cash-transfer link (BoughtX, SoldX, XIn,
XOut, ContribX, WithdrwX). `Added`, `Removed` and most other rows with no cash
transfer carry their own reference. The account handle at `+0x4E` of such a
row similarly equals the row's own account.

The other side usually points back, but not always. Do not assume the link is
symmetric.

`+0x56` alone does not make a row a transfer. On a row that is not an
investment row and whose `+0x4E` is a category, `+0x56` can hold a leftover
reference to an unrelated row: in another account, in the same account, or a
row that no longer exists. Such a row is not a transfer. A large file can have
many of these rows. None of their targets points back, and none is
a split row.

To read a transfer link, take row B named by row A's `+0x56`. Reject B if it
does not exist or is in A's own account. Otherwise A and B are linked when any
of these holds:

- `+0x4E` of A is an account handle (below `0x1000`) and B is in that account.
  This covers every banking, card and other non-investment transfer seen.
- B's `+0x56` is A's reference. This covers investment rows, whose `+0x4E` can
  be 0 or a category (`SoldX` holds `_RlzdGain`).
- B is a split row (flags bit 0). A is then a
  [split counterpart](#splits-with-a-transfer-line), which points at the split
  while the split's own `+0x56` is `0xFFFFFFFF`. The split's transfer line for
  A usually holds A's reference at `+0x18`, but it can hold 0. Its account is
  normally A's account. One row seen points at a split whose matching line
  names another account.

The transfer account is B's account. On an investment row the
[companion](#companion-body-0x0f8) `+0x12C` names it too, but it is 0 on some
`SoldX` rows. An `XIn` can name a transfer account at `+0x12C` and still have
`+0x56` = 0, with no other row.

### Investment amounts

On many rows `+0x24` and `+0x93` hold the same amount. `+0x24` is the
register amount, and `+0x93` carries the sign of the investment transaction
(negative for `Bought`, positive for `Sold`). The two fields differ on two
kinds of row:

- **`Sold`:** `+0x24` is minus the cost basis and `+0x93` the proceeds. When
  the lots sold carry no basis, `+0x24` holds plus the proceeds instead, and
  the companion `+0x136` is 0.
- **[Share transfers](#share-transfers):** `+0x24` is the cost basis carried
  with the shares, and `+0x93` is their market value on the transfer date. The
  signs follow the actions table: on the `Added` row `+0x24` is positive and
  `+0x93` negative, and on the `Removed` row the reverse. The companion body
  repeats the carried basis at `+0x12E` on the `Added` row only. It is 0 on
  the `Removed` row. For example (invented), 10 shares moved with a basis of
  500.00 and a market value of 800.00 have `+0x24` = 50000 and `+0x93` =
  −80000 on the `Added` row, and `+0x24` = −50000 and `+0x93` = 80000 on the
  `Removed` row.

Which field holds an amount depends on the [action](#investment-actions):

- **Investment amount:** `+0x93` for codes `0x01`, `0x02`, `0x04`, `0x06`,
  `0x08`, `0x11`–`0x14`, `0x1B`–`0x1E`, `0x20` and `0x27`–`0x2A`, and `+0x24`
  for every other code.
- **Transaction amount:** the same choice, except that codes `0x29` and `0x2A`
  use `+0x24`. If the chosen value is 0, use `+0x24`, negated for `Bought`,
  `BoughtX` and `Added` when `+0x24` is positive.

The investment amount is the amount of the investment transaction, signed as
an investment (negative for `Bought`). Use it for an investment transaction's
amount. The transaction amount is a second value Quicken computes for the
same row. The two agree on every row seen except when `+0x93` is 0. Some
`Sold`, `SoldX` and `Added` rows store 0 at `+0x93`, mostly older ones. Their
investment amount is then 0, and their transaction amount falls back to
`+0x24` as above. On `Sold` and `SoldX` that is minus the cost basis. For the
proceeds of such a row, use its companion's `+0x136` plus `+0x13E`. Codes
`0x29` and `0x2A` were not seen.

Neither amount nor `+0x24` always equals the row's effect on cash. That effect
is the sum of the companion's [cash legs](#companion-body-0x0f8).

**Transfer amount.** The amount one side of a [transfer](#transfers) moves is
`+0x24` on a row that is not an investment row, and minus `+0x9B` on an
investment row. The two sides are equal and opposite in every two-way linked
pair seen. On `XIn`, `XOut`, `ContribX`, `WithdrwX` and `BoughtX`,
minus `+0x9B` equals `+0x24`. On `SoldX` and `IntIncX` it usually does not,
because `+0x24` holds minus the basis or 0.

For example (invented), a `SoldX` that sells shares with a basis of 400.00 for
1,000.00 and sends the cash to checking stores `+0x24` = −40000, `+0x93` and
`+0x9B` = 100000. The checking row stores `+0x24` = 100000, which is minus
the transfer amount of the investment side (−100000).

### Share transfers

A transfer of shares between accounts is written as independent investment
rows: a `Removed` row in the source account and `Added` rows in the
destination. Neither side stores the register reference of the other. `+0x56`
of these rows is the row's own reference, so it gives no link, and no other
record type pairs them.

- **Flag:** bit 25 of the `+0x5F` flags (mask `0x02000000`) is set on the
  `Removed` row of a transfer out. It is set only on `Removed` rows and is
  clear on a `Removed` row that is a disposal. Capital gains reports leave out
  `Removed` rows with the bit set. They report other `Removed` rows as
  disposals with no gain or loss.
- **Lots:** the destination gets one `Added` row per source lot, each with
  that lot's [acquired date](#companion-body-0x0f8) and cost basis. Their
  share counts add up to the shares removed. The source's `0x0f9` entries name
  the `Removed` row as the closing transaction
  ([investment lots](investment-lots.md#lot-assignments-0x0f9)).
- **Memo:** the memo text usually names the other account. It is free text and
  can be edited.

Example (invented): moving 30 shares of one security that were bought in
three lots of 10 writes one `Removed` row (−30, bit 25 set) in the source
account and three `Added` rows (10 each) in the destination, each with its
own acquired date and basis.

### Investment actions

`+0x91` holds one of these action codes:

|  Value | Action   |  Value | Action   |  Value | Action   |
| -----: | -------- | -----: | -------- | -----: | -------- |
| `0x01` | Bought   | `0x0E` | ReinvSh  | `0x17` | XOut     |
| `0x02` | BoughtX  | `0x10` | RtrnCap  | `0x19` | ReinvInt |
| `0x03` | CGLong   | `0x11` | Sold     | `0x1B` | IntIncX  |
| `0x05` | CGShort  | `0x12` | SoldX    | `0x22` | Grant    |
| `0x07` | Div      | `0x13` | Added    | `0x23` | Vest     |
| `0x09` | IntInc   | `0x14` | Removed  | `0x24` | Exercise |
| `0x0C` | ReinvDiv | `0x15` | StkSplit | `0x27` | ShtSell  |
| `0x0D` | ReinvLg  | `0x16` | XIn      | `0x2C` | ContribX |
|        |          |        |          | `0x2D` | WithdrwX |

Codes not listed were not observed. The investment-amount rule above also
names unlisted codes (`0x04`, `0x06`, `0x08`, `0x1C`–`0x1E`, `0x20` and
`0x28`–`0x2A`), which apply if they appear.

A row is an investment row when its account is in [catalog family](accounts.md)
8 and `+0x91` is nonzero. `XIn`, `XOut`, `ContribX` and `WithdrwX` are cash
transactions. They move cash into or out of the account and involve no
security.

### Investment row fields by action

Each investment row is a copy of the account's opening row with the fields
below set. In the table, `a` is the amount in cents. The share and price fields
follow [shares](#shares-share64) and the [companion body](#companion-body-0x0f8).
The table names the categories at `+0x4E` by their internal names: `_DivInc`
(dividend), `_IntInc` (interest), `_ST CapGnDst` and `_LT CapGnDst` (short and
long-term capital gain distributions), `_RlzdGain` (realized gain). These are
hidden records in the category catalog (see
[internal categories](categories.md#internal-categories)).

| Action                                       | `0x0f7`                                                                   | `0x0f8` cash legs               |
| -------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------- |
| `XIn`, `ContribX`                            | `+0x24` and `+0xA3` `a`, `+0x9B` −`a`                                     | `+0x146` `a`                    |
| `XOut`, `WithdrwX`                           | `+0x24` and `+0xA3` −`a`, `+0x9B` `a`                                     | `+0x146` −`a`                   |
| `Bought`                                     | `+0x24` `a`, `+0x93` and `+0xA3` −`a`, `+0x5A` `0x22`                     | `+0x136` −`a`                   |
| `Sold`                                       | `+0x24` −basis, `+0x93` and `+0xA3` proceeds, `+0x5A` `0x32`, `_RlzdGain` | `+0x136` basis, `+0x13E` gain   |
| `Div`, `IntInc`, `CGShort`, `CGLong`         | `+0x24`, `+0x93` and `+0xA3` `a`, income category                         | `+0x13E` `a`                    |
| `RtrnCap`                                    | `+0x24` −`a`, `+0x93` and `+0xA3` `a`, `+0x5A` `0x22`                     | `+0x136` `a`                    |
| `ReinvDiv`, `ReinvLg`, `ReinvSh`, `ReinvInt` | `+0x24` `a`, `+0x5A` `0x12`, income category                              | `+0x136` −`a`, `+0x13E` `a`     |
| `Added`                                      | `+0x24` cost, `+0x93` and `+0x9B` −cost, `+0x5A` `0x12`                   | `+0x136` −cost, `+0x146` cost   |
| `Removed`                                    | `+0x24` −basis, `+0x93` and `+0x9B` basis, `+0x5A` `0x12`                 | `+0x136` basis, `+0x146` −basis |
| `StkSplit`                                   | `+0x0A` −1, `+0x89` the ratio's new side, every amount 0                  | none                            |

Further notes on the table:

- `+0xA3` is the cash the row moves. It is 0 on rows that move none.
- The companion's `+0x12E` holds `a` (0 on `Removed`).
- The `Added` and `Removed` rows give a plain addition or removal, where the
  value is the basis. On a [share transfer](#share-transfers), `+0x93` and
  `+0x9B` hold the market value instead, as described above.
- The companion's `+0x12C` holds the transfer account on transfer actions and
  the row's own account handle on `Added` and `Removed`.
- A `StkSplit` companion holds the ratio as share64 at `+0xC0` (new) and
  `+0xC8` (old).
- `IntInc` can have no security (`+0x85` = 0).

**Cash to or from another account.** `BoughtX`, `SoldX` and `IntIncX` are the
plain action with the cash leg moved to another account. They differ from the
plain action as follows:

- `+0x9B` equals `+0x93`, and `+0xA3` is 0.
- `+0x5A` is `0x12` (`IntIncX` keeps the plain value).
- `IntIncX` stores 0 at `+0x24`.
- The companion's `+0x146` is minus the sum of `+0x136` and `+0x13E`.

The other account gets an ordinary transfer row at the next register reference,
linked through `+0x56`, whose payee is the security's name. The investment row
has no payee.

**Cash between two investment accounts.** Such a transfer is an `XOut` in one
investment account and an `XIn` in the other, at consecutive register
references. Each `+0x56` names the other row, each companion `+0x12C` names the
other account, and both rows share the payee. `+0x4E` may be 0 or the other
account's handle. Validate and Repair sets the handle.

**Share transfers** use `Removed` and `Added` as above (see
[share transfers](#share-transfers)). The default memos are `Xfr To: <account>`
on the `Removed` row and `Xfr From: <account>` on the `Added` row.

### Shares (share64)

Shares use the [share64](data-types.md#share64) encoding, which
[investment lots](investment-lots.md) also use. In register rows, bit 31 is
the sign, and a set bit means negative.

Example (invented): `-2.5` shares is high word `0x80000000 + 50000000`, low
word `0x80000002`.

Shares are negative when they leave the account. On `StkSplit` rows the field
holds the split ratio. The register row does not hold the price per share. It
is in the [companion body](#companion-body-0x0f8) at `+0xB8`.

## Split lines (`0x0b3`)

Item size 778 bytes. A split transaction has one `0x0b3` record holding up to
10 lines. A transaction that is not split has no `0x0b3` record.

Each record starts with this header:

| Offset           | Width | Meaning                                  |
| ---------------- | ----: | ---------------------------------------- |
| `+0x00`          |     4 | Register reference (`0x0f7` `+0x00`)     |
| `+0x04`          |     2 | Sequence number; `0` is the first record |
| `+0x06`          |     2 | Line count in this record, 1 to 10       |
| `+0x08 + 77 × i` |    77 | Line _i_                                 |

Each line:

|  Offset | Width | Meaning                                                             |
| ------: | ----: | ------------------------------------------------------------------- |
| `+0x00` |     4 | Category handle, or account handle for a transfer; 0 = none         |
| `+0x04` |     4 | Tag handle                                                          |
| `+0x08` |     4 | Memo string ID                                                      |
| `+0x0C` |     8 | Amount, signed cents                                                |
| `+0x18` |     4 | Counterpart register reference on a transfer line; 0 otherwise      |
| `+0x25` |     4 | `0x00050002` on typed lines; 0 on imported lines                    |
| `+0x31` |     4 | Line ID, one more than the highest in the file; 0 on imported lines |

The rest of the line is zero. The lines sum to the register amount. The
same 77-byte line shape appears in [paychecks](paychecks.md) and
[loans](loans.md).

A transaction can have more than 10 lines. A record with sequence 1 continues
the list: sequence 0 then holds exactly 10 lines, and sequence 1 holds the next
lines in the same layout. Sequences 2 and 3 continue the same way, 10 lines
each, so lines past 30 are in sequence 3. A file with a 40-line split stored
in sequences 0 to 3 opens and validates. Each record is `8 + 77 × count` bytes
long.

Invented example, a 120.00 payment split two ways:

| Line | `+0x00` target | `+0x0C` amount |
| ---: | -------------- | -------------: |
|    0 | Groceries      |         −80.00 |
|    1 | Household      |         −40.00 |

## Companion body (`0x0f8`)

Item size 360 bytes, one per `0x0f7` record. `+0x00` is the register reference.
`+0x150` is a link field, described in
[paychecks](paychecks.md#register-link-0x0f8-0x150).

When a row's address differs from the payee's address book entry, Quicken can
keep both by adding a second entry with a description. The row's payee text
then ends in that description in braces, as in `Payee{description}`.

The fields are:

| Offset   | Width | Field                                                                                                                                                                                |
| -------- | ----: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `+0x04`  |    16 | ID. Its first four bytes are a Unix time near when the row was entered. Zero on rows the user did not enter: transfer sides not entered, split counterparts and Opening Balance rows |
| `+0x14`  |    20 | Payee address: five string IDs (`u32`), lines 1–5 of the check address, in order; 0 = empty line. Stored per row, separately from the payee's address book entry                     |
| `+0x48`  |     4 | Key of the reconciliation statement (`0x09c`) the row was marked in; 0 = none                                                                                                        |
| `+0xB8`  |     8 | Price per share, [share64](data-types.md#share64); 0 = no price                                                                                                                      |
| `+0x118` |     8 | Target shares, [share64](data-types.md#share64); valid when `0x0f7` flag bit 18 is set                                                                                               |
| `+0x128` |     4 | Register reference of the paired backfill row; 0 = none                                                                                                                              |
| `+0x12C` |     2 | Account handle (`0x080` `+0x00`) of the transfer account; 0 and `0xFFFF` = none                                                                                                      |

Quicken writes `+0xB8` when it saves the row. A price that Quicken computed
from amount and shares is stored already rounded to 8 decimal places.
Cash-only actions such as `Div`, `XIn` and `ContribX` store 0.

Four signed 64-bit amounts in cents follow. They restate the `0x0f7` amount
(`+0x24`), split by role. Which of them are set depends on the
[investment action](#investment-actions):

| Offset   | Width | Field                                                                                                                              |
| -------- | ----: | ---------------------------------------------------------------------------------------------------------------------------------- |
| `+0x12E` |     8 | Investment amount                                                                                                                  |
| `+0x136` |     8 | Minus the amount, on actions that move shares (Bought, BoughtX, Sold, SoldX, Added, Removed, ReinvDiv, ReinvInt, ReinvLg, ReinvSh) |
| `+0x13E` |     8 | The amount, on banking rows and on reinvestment, dividend and interest actions                                                     |
| `+0x146` |     8 | The amount, on transfer-type actions (BoughtX, SoldX, IntIncX, Added, Removed, XIn, XOut, ContribX, WithdrwX)                      |

On many older rows the four fields are all zero. On the `Added` rows a
[share transfer](#share-transfers) writes, `+0x12E` holds the carried cost
basis, as `0x0f7` `+0x24` does. On its `Removed` row, `+0x12E` is 0. On a ReinvDiv row, for example, `+0x136` is
minus the amount and `+0x13E` is the amount.

`+0x136`, `+0x13E` and `+0x146` are the cash legs. Summed in
[register order](#register-order) over every row of an investment account,
they give the account's running cash balance. The contributions are:

- `Bought` subtracts the cost (`+0x136`).
- `Sold` adds the proceeds (`+0x136` basis plus `+0x13E` gain).
- `XIn` and `XOut` add the transfer (`+0x146`).
- Reinvestments net to zero.
- Rows with no investment action add their amount (`+0x13E`).

Another field in the body is the acquired date:

| Offset  | Width | Field                                                               |
| ------- | ----: | ------------------------------------------------------------------- |
| `+0xE0` |     4 | Date acquired (cost basis date), [date](data-types.md); 0 = not set |

On an `Added` row, `+0xE0` is the date the shares were acquired. It can be
earlier or later than the row's own date. A lot's acquired date is `+0xE0`
when it is nonzero and the row date otherwise. On other actions the field has
other uses and is not an acquired date, and some rows hold values that are not
valid dates. Read it as an acquired date only on `Added` rows. On `ContribX`
rows it is the [tax year](#contribution-tax-year-contribx).

On other actions the field is zero on banking rows and on many trades. When it
is set on a trade, it is the row date or the later date the row was written
(a Unix time in the ID at `+0x04` of this companion body). On the source row
of a share transfer, it is the oldest acquired date among the lots moved.

### Contribution tax year (ContribX)

On a `ContribX` row, the year of the date at `+0xE0` is the tax year of the
contribution. Quicken shows that year in the contribution's Tax year field.
Read the year only (u16 at `+0xE2`, plus 1900). The day and month vary:

| Stored date                                                                | When                                                                                                                                                                                                       |
| -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 31 December of the tax year, day then month (`1F 0C`)                      | The tax year was chosen for a split line into the IRA                                                                                                                                                      |
| 31 December of the tax year, month then day (`0C 1F`), so not a valid date | A tax year other than the row's year was chosen in the investment register                                                                                                                                 |
| The row date as first entered                                              | The row's own year was kept in the investment register. It is not updated when the row's date is edited later, so it can differ from the row date by a few days. The year still matches the tax year shown |
| Zero                                                                       | No tax year is stored                                                                                                                                                                                      |

Example (invented): a contribution dated 2026-03-12 for tax year 2025 stores
2025-12-31 in either byte order. A writer that adds a `ContribX` with a tax
year stores 31 December of that year (day, month), and otherwise leaves
`+0xE0` at 0. `WithdrwX` rows have no tax year: `+0xE0` is zero or a date
with no known meaning.

The rest of the record is unknown.

## FITIDs (`0x086`)

Item size 961 bytes. `+0x00` is a register reference and `+0x81` is the
financial institution's transaction ID (FITID), NUL-terminated.

`+0x3AC` is a `u32` holding the BID of the institution the downloaded row came
from, or 0 for none (see
[accounts](accounts.md#financial-institution-id-bid)). The canonical downloaded
transaction (`0x13c`, also 961 bytes) has the same field at the same offset.
An account's rows can switch BID over time when the institution changes.

## Downloaded transactions (`0x13c`)

Item size 961 bytes, one record per transaction downloaded from an
institution. `0x134` (211 bytes) is its account-scoped index. A download stays
in the file after the user accepts or deletes it in Quicken's Downloaded
Transactions tab. Two fields give its review state:

| `+0x5F` (`u8`) | `+0x3A8` (`u8`) | State                                     |
| -------------- | --------------- | ----------------------------------------- |
| 0              | 0               | Pending: still in the tab                 |
| 1              | `0x99`          | Accepted as a new register row            |
| 1              | `0x19`          | Accepted, matched to an existing row      |
| 1              | `0x20`          | Deleted without entering it               |
| 1              | 0               | Reviewed, method not stored (older files) |

Reviewing a download also sets these fields:

- `+0x79` (Date) takes the transaction date. It is zero while pending.
- `+0x15` (Text) payee is replaced by the payee after renaming rules.
- In `0x134`, `+0xB7` (Date) takes the review date, `+0xBB` becomes 1 and
  `+0x4E`–`+0x55` become `0xFF`. These are the same for accepted and deleted
  rows, and older reviewed rows often have `+0xBB` = 0.

Bit `0x80` of `+0x3A8` is set when accepting created the register row.
An accepted download also has a register row (`0x0f7`) and a FITID record
(`0x086`). A deleted one has neither. A bank can send the same transaction
more than once: each copy is its own `0x13c` record with the same FITID, so
a pending copy can share its FITID with an accepted one.

## Open questions

See [open questions](open-questions.md#transactions).
