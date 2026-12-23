# Paychecks

A paycheck has a definition (type `0x0c6`) and, each payday, a split
transaction in the register (`0x0f7` with `0x0f8`). Budgets refer to the
definition by its paycheck ID. Amounts are signed 64-bit cents.

```text
0x0c6 paycheck definition
  +0x53 paycheck ID <-- 0x0f8 +0x150 (each paycheck instance)
                    <-- 0x14b budget item, kind 0x10 (see budgets)
```

## Definition (`0x0c6`)

Item size 2,561 bytes. A stored record can be shorter: in files seen it is
`0x61` bytes plus a whole number of 77-byte lines.

|  Offset | Width | Meaning                                                      |
| ------: | ----: | ------------------------------------------------------------ |
| `+0x00` |     4 | Record ID                                                    |
| `+0x04` |    65 | Name, Windows-1252, NUL-terminated (at most 64 characters)   |
| `+0x45` |     2 | Unknown word (8 in files seen)                               |
| `+0x47` |     8 | Gross amount, used when the line count is 0                  |
| `+0x53` |     4 | Paycheck ID. Budgets and register rows use this, not `+0x00` |
| `+0x5B` |     2 | Line count                                                   |
| `+0x61` |   n/a | Lines, 77 bytes (`0x4D`) each                                |

The two IDs can differ. Use `+0x53` to join.

Line *i* starts at `0x61 + i × 0x4D`:

|  Offset | Width | Meaning                                  |
| ------: | ----: | ---------------------------------------- |
| `+0x00` |     4 | Target: category or account handle       |
| `+0x04` |     4 | Tag handle, 0 in files seen (unverified) |
| `+0x08` |     4 | Memo string ID, 0 = none                 |
| `+0x0C` |     8 | Amount                                   |
| `+0x14` |     2 | Flags. Line type is `(flags >> 6) & 0xf` |

Each line has one of these types:

|     Value | Meaning                                                                                                                                  | Target              |
| --------: | ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
|         0 | Not a paycheck line (an ordinary split line)                                                                                             | any                 |
|         1 | Gross pay. Gross is the sum of type-1 lines                                                                                              | category            |
|         2 | Employee deduction or contribution, negative amount. Flag bit `0x08` marks a 401(k) contribution                                         | account or category |
|         3 | Tax or other deduction, negative amount (unverified)                                                                                     | category            |
|         4 | Another deduction, negative amount (unverified)                                                                                          | account or category |
|         5 | Not part of the net deposit, like type 0 (unverified, not seen)                                                                          | unknown             |
|         6 | Employer-paid contribution: a transfer to the plan account (negative) and an offsetting income line (positive). Flag bit `0x10` marks it | account or category |

The line has the shape of a register split line
([transactions](transactions.md#split-lines-0x0b3)). Each paycheck entered from
the definition copies the line's memo to its split line. In files seen, those
split lines hold the same memo string IDs as the definition.

The same type field appears on the split lines of paycheck register rows
(`0x0b3`). A paycheck deposit's amount is the sum of the line amounts whose
type is neither 0 nor 5. Lines sort by type, then target. Types 7 to 15 are not
seen.

A line's target at `+0x00` is a handle in the `0x080` catalog. It names a
category, except on the line types whose Target column includes an account,
where it can name an account instead.

## Year-to-date amounts (`0x0ee`)

An associated record of `0x0c6`, keyed by the definition's record ID (`+0x00`,
not the paycheck ID). It holds the year-to-date amounts entered for the
paycheck. Item size 2,478 bytes, stored at full size. Confidence: **Confirmed**.

|   Offset | Width | Meaning                                                         |
| -------: | ----: | --------------------------------------------------------------- |
|  `+0x00` |     4 | `0x0c6` record ID                                               |
|  `+0x04` |     4 | As-of [date](data-types.md). Its year is the year of the totals |
|  `+0x08` |     2 | Line count                                                      |
|  `+0x0A` |   n/a | Up to 32 lines of 77 bytes, in the definition's line layout     |
| `+0x9AA` |     4 | Unknown, nonzero and not a date                                 |

The year-to-date gross is the sum of the amounts at line `+0x0C` of the type-1
lines, counted only when the as-of year is the current year. The lines repeat
the definition's targets and types.

## Register link (`0x0f8` `+0x150`)

`0x0f8` is the 360-byte companion of `0x0f7`. Records pair by record ID:
`0x0f8` `+0x00` holds the same transaction ref as `0x0f7` `+0x00`. Every
pair seen matches. A register row with account handle 0 can have no companion.

| Type    |   Offset | Width | Meaning                                                                 |
| ------- | -------: | ----: | ----------------------------------------------------------------------- |
| `0x0f8` |  `+0x00` |     4 | Transaction ref                                                         |
| `0x0f8` | `+0x150` |     4 | Scheduled-transaction ID, or on paycheck rows the paycheck ID. 0 = none |

A register row is a paycheck deposit when bit 15 of its `0x0f7` flags
(`+0x5F`) is set. How to read `+0x150` depends on that bit:

- On a row with bit 15 set, `+0x150` is the paycheck ID (`0x0c6` `+0x53`).
- A row with bit 15 set can also have `+0x150` = 0. This includes a single
  instance in an otherwise regular series.
- A row with bit 15 set whose `+0x150` names no `0x0c6` record belongs to a
  paycheck whose definition was deleted. In files seen, such rows form
  contiguous series of pay dates, one series per former definition. The
  series chain in time, and none has the current paycheck's payee.
- On rows without bit 15, `+0x150` holds a scheduled-transaction ID from a
  different namespace, so read it as a paycheck link only when bit 15 is set.
  Some of these IDs name a current schedule, and many name schedules that no
  longer exist.
- A `+0x150` value that happens to equal a `0x0c6` record ID (`+0x00`) is not
  a paycheck link.

### Budget actual

The actual for a budget's paycheck line (`0x14b` kind `0x10`) in a period is
the net register amount of the linked deposits in that period, less their
split lines whose category or transfer account is itself budgeted in that
budget year. Those split lines count toward their own budget lines. The
definition's lines and gross are not used.

Example (invented): a linked deposit of 2,000.00 has a 150.00 split line to a
category with its own budget line. The paycheck's actual is 1,850.00.

### Register record fields

The `0x0f7` register row layout (account, date, amount, category, payee) is in
[transactions](transactions.md#register-row-0x0f7).

## Split lines

A paycheck instance is a split transaction. Its category is the gross-pay
category and its amount is the net deposit. The split lines, stored in `0x0b3`
(see [transactions](transactions.md#split-lines-0x0b3)), carry the detail:
each line has a category or transfer account, a memo, and an amount. The lines
sum to the register amount. A line that transfers to an Investing account has a
counterpart row there, described under
[splits with a transfer line](transactions.md#splits-with-a-transfer-line).

A 401(k) deduction with an employer match is two transfer lines into the
401(k) account, the employee contribution and the match, plus a positive
line in the employer-contribution category that offsets the match. Quicken's
paycheck editor shows the deduction's account from the employee line. When
that line's account is the paycheck's own account, the editor shows the
account blank, even when the match line is linked.

Example (invented) with a net deposit of 3,317.50:

| Line | Target                                      |   Amount |
| ---: | ------------------------------------------- | -------: |
|    0 | Salary                                      | 5,000.00 |
|    1 | Tax:Fed                                     |  −700.00 |
|    2 | Tax:Soc Sec                                 |  −310.00 |
|    3 | Tax:Medicare                                |   −72.50 |
|    4 | Tax:State                                   |  −200.00 |
|    5 | Transfer to `401k Account`                  |  −400.00 |
|    6 | Transfer to `401k Account` (employer match) |  −200.00 |
|    7 | Employer match income                       |   200.00 |

## What is and isn't stored

Stored:

- The definition's name, gross, lines and paycheck ID (`0x0c6`).
- The link from each posted instance to the definition (`0x0f8` `+0x150`).
- Budget items that target the paycheck (`0x14b`, kind `0x10`).

Not stored, or not linked:

- `0x0f8` `+0x150` is not set on every instance, so an instance can lack the
  link. Bit 15 of `0x0f7` `+0x5F` still marks it as a paycheck deposit.
- The paycheck ID does not appear in `0x0b3` or in the `0x080` catalog.
- A scheduled paycheck deposit is an ordinary scheduled transaction (method
  `Paycheck Deposit`). No field linking it to `0x0c6` is known.

## Open questions

See [open questions](open-questions.md#paychecks).
