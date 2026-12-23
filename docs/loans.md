# Loans

A loan account has one loan record (type `0x0cb`) and one rate-change row
(type `0x0cc`) for each change to its rate or payment. Both are top-level
types. Integers are little-endian, and amounts are signed 64-bit cents. Dates
are day `u8`, month `u8`, year − 1900 `u16`.

```text
0x0cb loan
  +0x00 loan ID     <-- 0x0cc +0x04 (each rate change)
  +0x04 account handle = 0x080 +0x00 = 0x0a3 +0x04
                    <-- 0x0fc +0x4E (payment schedule, see below)
0x0a3 +0x00         <-- 0x14b budget item, kind 0x11 (see budgets)
```

## What makes an account a loan

An account is a loan when a `0x0cb` record carries its handle at `+0x04`.
The catalog family alone doesn't decide it. A liability account (family 7,
see [accounts](accounts.md#account-families-and-subtypes)) without a `0x0cb`
record is a plain liability.

Budgets refer to a loan by the account record ID (`0x0a3 +0x00`), not by the
handle (see [budgets](budgets.md#target-kind)).

## Loan (`0x0cb`)

Item size 2,560 bytes. Each loan record has these fields:

|   Offset | Width | Meaning                                                                                        |
| -------: | ----: | ---------------------------------------------------------------------------------------------- |
|  `+0x00` |     4 | Loan ID; `0x0cc` rows join on it                                                               |
|  `+0x04` |     2 | Loan account handle                                                                            |
|  `+0x12` |     8 | Original balance                                                                               |
|  `+0x1A` |     4 | Original length in hundredths of the unit at `+0x9F8`; `1500` is 15 years                      |
|  `+0x1E` |     4 | Second length in the unit at `+0x9FA`; always 0 in files seen                                  |
|  `+0x22` |     2 | Payments per year                                                                              |
|  `+0x24` |     4 | Opening date                                                                                   |
|  `+0x28` |     2 | Compounding period: 0 monthly, 1 semi-annually, 2 daily                                        |
|  `+0x2A` |     4 | Interest category handle: the category of split line 1 when saved with 2 or more lines, else 0 |
|  `+0x2E` |     4 | Unknown; always 0 in files seen                                                                |
|  `+0x32` |     2 | Payment object: 0 = scheduled transaction (`0x0fc`), 1 = memorized (`0x106`)                   |
|  `+0x34` |     4 | Payment date at the last loan save; probably the next payment date then (unverified)           |
|  `+0x38` |    65 | Payee (lender), Windows-1252, NUL-terminated                                                   |
|  `+0x79` |     4 | String ID of a short text (up to 64 characters). `0xFFFF` (`0x0000FFFF` in the 4 bytes) = none |
|  `+0x7D` |     4 | Unknown; always 0 in files seen                                                                |
|  `+0x81` |     2 | Payment-reminder mode (an enumeration); 1 in files seen                                        |
|  `+0x83` |     2 | Days in advance for the payment reminder                                                       |
|  `+0x85` |     2 | Flag, 0 or 1; unknown meaning                                                                  |
|  `+0x87` |     2 | Handle of the account the payment comes from                                                   |
|  `+0x89` |    24 | Unknown; all zero in files seen                                                                |
|  `+0xA1` |     2 | Split line count                                                                               |
|  `+0xA3` |   n/a | Split lines, 77 bytes (`0x4D`) each                                                            |
| `+0x9F6` |     2 | Number of `0x0cc` rows for this loan                                                           |
| `+0x9F8` |     1 | Length unit for `+0x1A`: 1 years, 2 months, 3 weeks, 0 payment periods                         |
| `+0x9F9` |     1 | Unused; 0                                                                                      |
| `+0x9FA` |     1 | Unit of the second length at `+0x1E`, same coding                                              |
| `+0x9FB` |     1 | Flag, 0 or 1; unknown meaning                                                                  |
| `+0x9FC` |     4 | Flag bits; bit 0 is often set and bit 1 is clear; unknown meaning                              |

The record doesn't store the current balance, current rate, next due date or
remaining term. Derive them as follows:

- Balance on a date: the sum of the loan account's register amounts dated on
  or before that date. The original balance (`+0x12`) is already in the
  register as the opening row or rows, so don't add it again. Payments post
  only principal to the loan register. Interest is a category line on the
  paying account. Liability accounts without a loan record are summed the
  same way.
- Current rate and payment: the latest `0x0cc` row dated on or before the
  as-of date, or the earliest row when none is that early.
- Next due date: the linked schedule's next date.

### Payment split lines

Line *i* starts at `0xA3 + i × 0x4D`. The layout matches the paycheck line
([paychecks](paychecks.md#definition-0x0c6)). Each line has these fields:

|  Offset | Width | Meaning                                    |
| ------: | ----: | ------------------------------------------ |
| `+0x00` |     4 | Target: category, or account handle        |
| `+0x08` |     4 | Memo string ID ([string pool](strings.md)) |
| `+0x0C` |     8 | Amount; negative is paid out               |

Each line targets one of these:

| Line | Target                                                  |
| ---: | ------------------------------------------------------- |
|    0 | The loan account                                        |
|    1 | The interest category                                   |
|    2 | The loan account again (extra principal)                |
|   3+ | Other amounts, such as escrow; a category or an account |

Treat the lines as the payment template saved with the loan, not as the
next payment's split. In files seen, line 0's amount is the full
principal-and-interest payment, not the principal portion, and line 1 holds a
separate interest figure. On a newly created loan, line 1 holds the interest
of the next payment due, and line 2 and an "other" line 3 hold 0. The live
amount is on the linked schedule, whose split lines hold the next payment's
principal and interest.

## Rate changes (`0x0cc`)

Item size 28 bytes. There is one row per change. Each row has these fields:

|  Offset | Width | Meaning                                      |
| ------: | ----: | -------------------------------------------- |
| `+0x00` |     4 | Row ID                                       |
| `+0x04` |     4 | Loan ID (`0x0cb +0x00`)                      |
| `+0x08` |     4 | Effective date                               |
| `+0x0C` |     8 | Interest rate in percent, `f64` (6.8 = 6.8%) |
| `+0x14` |     8 | Payment from that date                       |

- Row IDs are not in date order. Sort a loan's rows by `+0x08`.
- The earliest row is the initial rate. It is dated on or after the opening
  date.
- A loan created after its opening date has its first row dated at the first
  payment due after the day it was created, not at the opening date. The
  creation day is the date of the [catch-up row](#catch-up-row), when the file
  still has one. For example, a loan opened on 2025-01-01 with payments due on
  the 1st and created on 2026-12-19 has its only row dated 2027-01-01. Its rate
  and payment still apply from the opening date, as the current-rate rule above
  gives.
- A row can repeat the previous rate, because rows also record payment
  changes such as an extra-principal or escrow change.

## Payment schedule link

A loan and its payment schedule point at each other through the loan account
handle and a flag. Neither stores the other's record ID.

- `0x0fc +0x4E` (`u32`, the schedule's category field) holds the loan account
  handle (`0x0cb +0x04`). Because the value is an account, it is a transfer to
  the loan account, not a category. Read it as the schedule's transfer
  account.
- Bit `0x0800` of the `u16` at `0x105 +0x05` marks the schedule as a loan
  payment.

A schedule is a loan's payment when both hold. When `0x0cb +0x32` is 1, the
payment is a memorized transaction (`0x106`) that targets the loan account
handle instead (unverified).

## Payments in the register

A loan payment is an ordinary split with a transfer line (see
[transactions](transactions.md#splits-with-a-transfer-line)). No loan record
changes when a payment is made.

- **Paying row:** a split in the paying account. Line 0 is a transfer to the
  loan account (the principal), and line 1 is the interest category. Later
  lines are other categories (escrow) or the loan account again (extra
  principal). `+0x4E` holds line 0's target, the loan account handle.
- **Loan row:** one row in the loan account for the whole split, shared by
  every line to the loan. Its amount is minus the sum of those lines, so the
  principal reduces the balance. It is an ordinary other-side row: `+0x5A` =
  `0x12`, `+0x5F` = 2, sort key `+0x0A` = 333, `+0x93` and `+0xA3` = 0,
  `+0x4E` = the paying account and `+0x56` = the split's reference. Its
  `0x0f8` record is zero after the key.

The interest never reaches the loan register.

## Catch-up row

A loan created with an opening date in the past gets one more register row,
dated the day it was created:

- Payee `Balance Adjustment`, `+0x4E` = the loan account's own handle, no
  link (`+0x56` = 0), sort key 333 and all three amount copies set.
- Its amount is the principal of the payments due between the opening date and
  creation, as if each was made on time. On one loan it matched, to the cent,
  monthly payments whose interest is the balance times the rate / 12, rounded
  half up.

It is not a payment. Software that adds the past payments itself must
remove it, or the principal is counted twice.

## A new loan

Creating a loan in Quicken adds the loan account (liability family 7), with
these loan-specific parts:

- The account record's u16 at `+0xE4` is the loan type, `0x190` for a mortgage
  and `0x191` for another loan. Its `0x0a7` record holds the string ID of the
  rate as text (for example "5" or "6.5") at `+0x28`.
- One `0x0cb` and one `0x0cc` dated at the next payment, with that payment.
- A payment reminder (`0x0fc`, `0x100`, `0x105`) for the next payment. `0x105`
  `+0x07` is the number of payments left: the term in payments less those due
  before the setup day.
- An Opening Balance row of minus the amount borrowed, with only the amount at
  `+0x24` set, then the [catch-up row](#catch-up-row) when payments were due
  before setup.
- With no suitable categories in the file, Quicken adds `Loan Payment` and
  its subcategories `Principal`, `Interest` and `ZZZZZ` for the payment lines.

The payment is the standard annuity payment for the monthly rate (rate / 12),
rounded half up to the cent. Each month's interest is the balance times the
monthly rate, rounded half up. That reproduces the payment, the catch-up
principal and the next interest to the cent.

## Example

Invented loan on account handle `0x1234`, record ID 9:

```text
0x0cb  +0x00 = 9   +0x04 = 0x1234   +0x12 = 20000000 (200,000.00)
       +0x1A = 3000 (30 years)   +0x22 = 12   +0x24 = 01 03 7c 00 (2024-03-01)
       +0x32 = 0   +0x38 = "Example Lender"   +0xA1 = 3   +0x9F6 = 2
0x0cc  +0x00 = 40  +0x04 = 9   +0x08 = 01 04 7c 00   rate 6.5   payment 126414
0x0cc  +0x00 = 41  +0x04 = 9   +0x08 = 01 04 7d 00   rate 6.5   payment 136414
0x0fc  +0x4E = 0x1234          0x105 +0x05 bit 0x0800 set
```

## Open questions

See [open questions](open-questions.md#loans).
