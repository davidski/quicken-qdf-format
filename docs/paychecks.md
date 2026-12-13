# Paychecks

A paycheck has a definition (type `0x0c6`) and, each payday, a split
transaction in the register (`0x0f7` with `0x0f8`). Budgets refer to the
definition by its paycheck ID. Integers are little-endian; amounts are signed
64-bit cents.

```text
0x0c6 paycheck definition
  +0x53 paycheck ID <-- 0x0f8 +336 (each paycheck instance)
                    <-- 0x14b budget item, kind 0x10 (see budgets)
```

## Definition (`0x0c6`)

Item size 2,561 bytes.

| Offset | Width | Meaning                                                      |
| -----: | ----: | ------------------------------------------------------------ |
| `0x00` |     4 | Record ID                                                    |
| `0x04` |   n/a | Name, Windows-1252, NUL-terminated                           |
| `0x47` |     8 | Gross amount; used when the line count is 0                  |
| `0x53` |     4 | Paycheck ID; budgets and register rows use this, not `+0x00` |
| `0x5b` |     2 | Line count                                                   |
| `0x61` |   n/a | Lines, `0x4d` bytes each                                     |

The two IDs can differ. Use `+0x53` to join.

Line *i* starts at `0x61 + i × 0x4d`:

| Offset | Width | Meaning                                  |
| -----: | ----: | ---------------------------------------- |
| `0x00` |     4 | Target: category or account handle       |
| `0x0c` |     8 | Amount                                   |
| `0x14` |     2 | Flags; line type is `(flags >> 6) & 0xf` |

| Line type | Meaning                                                      | Target   |
| --------: | ------------------------------------------------------------ | -------- |
|         1 | Gross pay; gross is the sum of type-1 lines                  | category |
|         2 | Retirement-account contribution                              | account  |
|         6 | Retirement-account contribution (employer match, unverified) | account  |
|      3, 4 | Unknown                                                      | unknown  |

Targets of other types resolve through the `0x080` catalog as categories,
except where noted. Layout observed with build 27.1.69.53; other builds are
unverified.

## Register link (`0x0f8` +336)

`0x0f8` is the 360-byte companion of `0x0f7`. Records pair by record ID:
`0x0f8` `+0` holds the same transaction ref as `0x0f7` `+0`.

| Type    | Offset | Width | Meaning               |
| ------- | -----: | ----: | --------------------- |
| `0x0f8` |   `+0` |     4 | Transaction ref       |
| `0x0f8` | `+336` |     4 | Link handle; 0 = none |

On a paycheck instance, `+336` is the paycheck ID (`0x0c6` `+0x53`). `+336`
is a general link field: other nonzero values point to objects that are not
paychecks and are not identified. A value that happens to equal a `0x0c6`
record ID (`+0x00`) is not a paycheck link.

### Register record fields used here (`0x0f7`, 211 bytes)

|  Offset | Width | Meaning                               |
| ------: | ----: | ------------------------------------- |
|    `+0` |     4 | Transaction ref                       |
|    `+4` |     2 | Account handle                        |
|    `+6` |     1 | Day                                   |
|    `+7` |     1 | Month                                 |
|    `+8` |     2 | Year − 1900                           |
| `+0x24` |     8 | Amount                                |
| `+0x4E` |     4 | Category handle                       |
| `+0x52` |     4 | Tag                                   |
| `+0x56` |     4 | Transfer account; `0xFFFFFFFF` = none |
| `+0x63` |     4 | Payee string ID (unverified)          |

## Split lines

A paycheck instance is a split transaction. Its category is the gross-pay
category and its amount is the net deposit. The split lines carry the
detail: each line has a category or transfer account, a memo, and an amount.
The lines sum to the register amount.

Invented example, net deposit 3,317.50:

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

The record layout of register split lines is not documented here. Type
`0x0b3` (778 bytes, 77-byte lines, sidecar of `0x0f7`) is probably the posted
split parent (unverified).

## What is and isn't stored

Stored:

- The definition's name, gross, lines and paycheck ID (`0x0c6`).
- The link from each posted instance to the definition (`0x0f8` `+336`).
- Budget items that target the paycheck (`0x14b`, kind `0x10`).

Not stored, or not linked:

- `0x0f8` `+336` is not set on every instance; an instance can lack the link.
- The paycheck ID does not appear in `0x0b3` or in the `0x080` catalog.
- A scheduled paycheck deposit is an ordinary scheduled transaction (method
  `Paycheck Deposit`); no field linking it to `0x0c6` is known.

## Open questions

- Line types 3, 4 and other values.
- Whether layouts and `+336` are stable across builds.
- What other `+336` values point to.
- Whether `0x0f8` and `0x0f7` refs always match.
- Name field length (at most 67 bytes if it ends at `0x47`; unverified).
