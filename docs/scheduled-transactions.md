# Scheduled and memorized transactions

This page describes how scheduled bills, deposits and transfers are stored.
Each schedule is a set of records that share one schedule ID. The table below
also lists the record types of memorized transactions, which are described on
their own page: [memorized transactions](memorized-transactions.md).

## Record families

The table lists each record type, its item size in bytes, and its role.

| Type                                        | Item size | Role                                                                                        |
| ------------------------------------------- | --------: | ------------------------------------------------------------------------------------------- |
| `0x0fc`                                     |       211 | Schedule row, register layout. One per schedule                                             |
| `0x105`                                     |       280 | Schedule body: recurrence, amount rule, entry mode                                          |
| `0x100`                                     |       778 | Schedule split lines. Only schedules with splits                                            |
| `0x0fd`                                     |       360 | Schedule companion. Only some schedules                                                     |
| `0x0fe`                                     |        78 | Schedule data from an older file format. Only in converted files                            |
| `0x101`                                     |       308 | Schedule lines from an older file format, ten per record. Only in converted files           |
| `0x121`                                     |  92 + 52n | Per-occurrence adjustments of a schedule                                                    |
| `0x110`                                     |  variable | Payments recorded for a schedule, see [payments](#payments-0x110)                           |
| `0x158`                                     |    12,340 | Skipped occurrences of a schedule, at most 100 entries                                      |
| `0x175`                                     |    20,845 | Adjusted split data for per-occurrence adjustments                                          |
| `0x0c2`                                     |     2,059 | Scheduled transaction in the older format, replaced by `0x0fc`                              |
| `0x0ff`, `0x102`–`0x104`, `0x12b`, `0x12d`  |           | Other associated records of `0x0fc`, no records seen                                        |
| `0x106`                                     |       211 | Memorized transactions                                                                      |
| `0x107`, `0x10f`                            |           | Memorized-transaction companions, one per `0x106` record (unverified)                       |
| `0x079`, `0x0f1`, `0x10a`, `0x12c`, `0x12e` |           | Other associated records of `0x106`, including the memorized split lines `0x10a`            |

`0x0fc`, `0x105`, `0x100`, `0x0fd`, `0x0fe`, `0x101`, `0x121`, `0x158` and
`0x175` all start with the `u32` schedule ID and share it as their key.
Schedules are listed in ascending ID order. Entries of `0x121`, `0x158`
and `0x175` can remain for deleted schedules.

### Converted schedules (`0x0fe`, `0x101`)

Files converted from an older format contain `0x0fe` and `0x101`. Conversion
moves each older schedule extension into these records, so every schedule that
existed before the conversion has one `0x0fe`. A schedule created in the current
format gets neither. Status: **probable**.

- `0x0fe`: the schedule ID at `+0x00`, then 74 bytes carried over unchanged.
  Their meaning is not known. They are zero in files seen.
- `0x101`: the schedule's older line list, ten lines per record.

The `0x101` record has this layout:

|  Offset | Width | Meaning                                    |
| ------: | ----: | ------------------------------------------ |
| `+0x00` |     4 | Schedule ID                                |
| `+0x04` |     2 | Sequence of this record, from 0            |
| `+0x06` |     2 | Lines in this record                       |
| `+0x08` |   300 | Ten 30-byte lines                          |

In files seen, the `0x101` line count equals the line count of the matching
`0x100` record, and the 30-byte lines are zero. Neither record is needed to
read a schedule.

Each `0x0fc` and `0x106` associated record type has a counterpart in the
register family at the same position and size: see
[family counterparts](record-index.md#family-counterparts).

```text
0x0fc schedule row  (+0x00 = schedule ID)
  ├─ 0x105 body       (+0x00 = schedule ID)
  ├─ 0x100 splits     (+0x00 = schedule ID)    split schedules only
  └─ 0x0fd companion  (+0x00 = schedule ID)    transfer account at +0x12C
```

## Schedule row (`0x0fc`)

A schedule row has the same 211-byte layout as the
[register row](transactions.md#register-row-0x0f7) `0x0f7`. On a schedule, the
transaction date field holds the next due date. The row has these fields:

|  Offset | Width | Meaning                                                                                                                    |
| ------: | ----: | -------------------------------------------------------------------------------------------------------------------------- |
| `+0x00` |     4 | Schedule ID                                                                                                                |
| `+0x04` |     2 | Account handle (`0x080` `+0x00`)                                                                                           |
| `+0x06` |     4 | Next due date: day `u8`, month `u8`, year − 1900 `u16`, see [dates](#dates)                                                |
| `+0x24` |     8 | Stored amount, signed cents, see [amount type](#amount-type)                                                               |
| `+0x2C` |    13 | Check-number text, as on register rows                                                                                     |
| `+0x4E` |     4 | Category handle, or account handle for a transfer, `0xFFFFFFFF` = none                                                     |
| `+0x5F` |     4 | Flags. Bit 0 means the schedule has split lines, but it is not set on stored schedules. Use the `0x100` line count instead |
| `+0x63` |     4 | Payee string ID ([string pool](strings.md))                                                                                |
| `+0x67` |     4 | Memo string ID, 0 = none                                                                                                   |
| `+0x85` |     2 | `0xFFFF` on schedules with no security. The low half of the 4-byte security reference on register rows                     |
| `+0x91` |     2 | Investment action code, nonzero on investment schedules                                                                    |

Other register-row fields are not mapped for schedules.

## Schedule body (`0x105`)

Item size 280 bytes. The body has these fields:

|             Offset | Width | Meaning                                                                                                                                         |
| -----------------: | ----: | ----------------------------------------------------------------------------------------------------------------------------------------------- |
|            `+0x00` |     4 | Schedule ID                                                                                                                                     |
|            `+0x05` |     2 | Flags: bit `0x0200` investment schedule, bit `0x0400` payee found in the payee list, bit `0x0800` [loan payment](#loan-payment-flag-0x105-0x05) |
|            `+0x07` |     2 | Remaining payments, 999 = unlimited                                                                                                             |
|            `+0x0B` |     1 | [Entry mode](#entry-mode)                                                                                                                       |
|            `+0x0E` |     2 | [Schedule group](#schedule-groups) number, 1 to 14, 0 = none                                                                                    |
|            `+0x10` |     1 | [Transaction type](#transaction-type)                                                                                                           |
|            `+0x12` |     4 | Repeating-payment model ID, transaction type 5 only. 0 in files seen                                                                            |
|            `+0x20` |     2 | [List state](#list-state): 0 normal, 3 proposed and not accepted, 4 rejected. Read 1 and 2 as normal                                            |
|            `+0x22` |     2 | [Amount type](#amount-type)                                                                                                                     |
|            `+0x24` |     2 | Number of payments used for the estimate (a setting)                                                                                            |
|            `+0x26` |     2 | Number of stored amounts, 0 to 6                                                                                                                |
|            `+0x28` | 8 × 6 | Stored amounts, signed cents, newest first. Unused slots are −1                                                                                 |
|            `+0x5A` |     4 | Pending ID, 0 in files seen                                                                                                                     |
|            `+0x66` |     4 | [Flags](#flags-0x105-0x66)                                                                                                                      |
|            `+0x6A` |     4 | [Frequency](#frequency) code                                                                                                                    |
|            `+0x72` |     4 | End date: day `u8`, month `u8`, year `u16`, see [dates](#dates)                                                                                 |
|            `+0x84` |     2 | Interval *n* for the "every *n*" frequencies, signed                                                                                            |
|            `+0xB8` |     4 | Web payment URL, a string ID. 0 in files seen                                                                                                   |
|            `+0xBC` |     2 | Number of split lines at the last save, older rows hold 0 (unverified)                                                                          |
|            `+0xBE` |     1 | Delivery method, 0 on most schedules                                                                                                            |
|            `+0xBF` |     4 | Online-bill ID                                                                                                                                  |
|            `+0xC3` |     2 | Lead days (days in advance)                                                                                                                     |
|            `+0xC5` |     4 | Biller ID                                                                                                                                       |
|            `+0xC9` |     8 | Additional amount, signed cents                                                                                                                 |
|            `+0xD1` |     4 | Biller status                                                                                                                                   |
|            `+0xD5` |     4 | Implicit biller linking                                                                                                                         |
|            `+0xD9` |     1 | Display the bill in the dashboard                                                                                                               |
|            `+0xDA` |     1 | Remote print-and-send flag                                                                                                                      |
| `+0xDB` to `+0xF3` |    25 | Last online bill payment: amount and date near the start. Not decoded further                                                                   |
|            `+0xF4` |     1 | A status byte of the last online payment block, meaning not known                                                                               |
|            `+0xF5` |     1 | Bit flags for online bill payment, zero in files seen                                                                                           |
|            `+0xF6` |     4 | Delivery date of a remote payment                                                                                                               |
|            `+0xFA` |     1 | Do not show the bill-pay error                                                                                                                  |
|            `+0xFB` |     8 | Payee ID of an online biller                                                                                                                    |
|           `+0x103` |     1 | Payment eligibility bits, zero in files seen                                                                                                    |
|           `+0x104` |     4 | Payee name for online payments, a string ID                                                                                                     |
|           `+0x108` |     4 | Payment account ID                                                                                                                              |
|           `+0x10C` |     4 | Logo key                                                                                                                                        |
|           `+0x110` |     4 | Subscription and trial bits, zero in files seen                                                                                                 |

The online-bill fields from `+0xB8` on are not decoded beyond the table. The
frequency block starts at `+0x6A` and is 78 bytes long. These bytes of the
block are decoded:

- Twice a month (code 3): `+0x78` and `+0x79` are the two days of the month,
  and 99 means the last day.
- Monthly and yearly: `+0x78` is the day of the month.
- Yearly: `+0x77` is the month.

Other bytes of the block are not decoded. Other bytes of the body are unknown.

### Flags (`0x105` +0x66)

The flags word has these bits:

|  Bit | Mask     | Meaning                                                |
| ---: | -------- | ------------------------------------------------------ |
|    6 | `0x40`   | Reminder on business days only                         |
|    7 | `0x80`   | The schedule has per-occurrence adjustments in `0x121` |
|    8 | `0x100`  | Exclude from cash-flow forecasting                     |
|    9 | `0x200`  | Sync to the calendar                                   |
|   10 | `0x400`  | The end date was set by the user                       |
|   12 | `0x1000` | The schedule has a skipped-occurrence list in `0x158`  |
|   13 | `0x2000` | Online-payment default date state                      |
|   14 | `0x4000` | Move to the next instance                              |

Other bits are unknown.

Quicken reads an adjustment record (`0x121`) only when bit 7 is set, so it
ignores a record without the bit. The entry count is the `u32` at `+0x04`.
Entries are 52 bytes each and start at `+0x28`. The record is 92 + 52n bytes,
which is 52 bytes more than its entries need (`0x28 + 52n`). Those extra bytes
are zero in files seen, and only records with one entry were seen. Each entry
holds these fields, in order. Offsets are from the start of the entry:

- `u32` flags: bit 0 means the date is moved, bit 1 means the amount is
  replaced, and bit 4 means the category is replaced.
- `u32` scheduled date.
- `u32` replacement date, used when bit 0 is set.
- `i64` replacement amount at `+0x0C`.
- `u32` replacement category at `+0x14`.

An occurrence that has an entry shows the entry's values instead of the
schedule's.

### Dates

The next due date stores the year minus 1900, and the end date stores the full
year. A year below 1900 is read as an offset from 1900. A date with year 5000,
a month outside 1–12 or a day outside 1–31 means none. `12/31/5000` is the
usual value for no end date. An end date of all zero bytes is also none: the
schedule has no end date, the same as `12/31/5000`. In files seen, Quicken
writes 0 on loan payment reminders and on the proposed schedules it adds itself.

Setting the remaining payments (`+0x07`) to a count other than 999 stores the
date of the last of those payments as the end date, and 999 stores
`12/31/5000`. Setting an end date stores the count and sets flag bit 10.

### List state

Only values 3 and 4 of `+0x20` change how a schedule is treated:

- 3: a schedule Quicken proposed that the user has not accepted.
  Accepting it sets 0.
- 4: a proposal the user rejected.

Every other value is a normal schedule. Value 1 occurs on ordinary live
reminders, and on the payment reminder of a loan Quicken has just set up. The
next open of the file sets that reminder's value to 0. Value 2 is not seen.
What sets 1 is unknown.

Quicken can add proposed schedules (value 3) when it opens a file. They are not
the user's schedules until accepted.

### Frequency

The frequency is a `u32` code at `+0x6A`. The interval *n* is the `i16` at
`+0x84`.

| Value | Frequency                          |
| ----: | ---------------------------------- |
|     0 | Only Once                          |
|     1 | Weekly. *n* > 1: every *n* weeks   |
|     2 | Every 2 weeks                      |
|     3 | Twice a month                      |
|     4 | Every 4 weeks                      |
|     5 | Monthly. *n* > 1: every *n* months |
|     6 | Quarterly                          |
|     7 | Twice a year                       |
|     8 | Yearly. *n* > 1: every *n* years   |
|     9 | No frequency text                  |
|    10 | Every 2 months                     |
|    11 | Estimated Tax                      |
|    12 | No frequency text                  |
|    13 | Daily. *n* > 1: every *n* days     |
|   14+ | No frequency text                  |

### Transaction type

The transaction type is a `u8` at `+0x10`. Quicken shows it as the schedule's
method, using the US English names below.

| Value | Method            |
| ----: | ----------------- |
|     0 | Payment           |
|     1 | Deposit           |
|     2 | Printed Check     |
|     3 | Transaction Group |
|     4 | Online Payment    |
|     5 | Repeating Payment |
|     6 | Customer Invoice  |
|     7 | Vendor Invoice    |
|     8 | Customer Payment  |
|     9 | Vendor Payment    |
|    10 | Bill Manager      |
|    11 | Investment Txn    |
|    12 | Paycheck Deposit  |
|    13 | Transfer          |
|    14 | Dividend Deposit  |
|    15 | Interest Deposit  |

Values above 15 read as 0. Only 0, 1 and 13 have been seen in files. The other
names are unverified. Type 5 is an online repeating payment, and `0x105` `+0x12`
holds its model ID. A schedule with a nonzero [group number](#schedule-groups)
is always saved as type 3. A `Paycheck Deposit` schedule is not linked to a
paycheck definition (see [paychecks](paychecks.md#what-is-and-isnt-stored)).

### Amount type

The amount type is a `u16` at `+0x22`. Depending on its value, the amount
Quicken shows can differ from the stored amount (`0x0fc` `+0x24`):

| Value | Meaning                        | Shown amount                                                                               |
| ----: | ------------------------------ | ------------------------------------------------------------------------------------------ |
|     0 | Fixed                          | The stored amount                                                                          |
|     1 | Estimated from recent payments | Mean of the recent amounts                                                                 |
|     2 | From the credit-card balance   | The card's register balance on the next due date                                           |
|     3 | Invalid                        | 0                                                                                          |
|     4 | Same time last year            | The payee's register amount nearest the same date a year earlier, within 7 days. 0 if none |
|     5 | Stored                         | The stored amount, same as type 0                                                          |

Values above 5 read as 0. Transaction type 5 always reads as amount type 0.

**Estimated:** *n* is the smaller of the number of payments to use at
`0x105` `+0x24` and the number of stored amounts at `0x105` `+0x26`. The amount
is the sum of the first *n* `i64` values at `0x105` `+0x28`, divided by *n* and
truncated toward zero. It is 0 when *n* is 0.

**Same time last year:** the date is the schedule's next due date (`0x0fc`
`+0x06`) minus one year. The amount comes from the `0x0f7` rows with the same
payee string ID. The row whose date is nearest, within 7 days either way, is
used.

**Credit-card balance:** when the [transfer account](#transfer-account) is a
credit card (`0x080` `+0x04` = 4), the amount is the sum of that account's
`0x0f7` `+0x24` amounts dated on or before the schedule's next due date.
Future-dated register rows count. For any other transfer account, it is 0.

On an estimated schedule, the stored split lines can be stale. They need not
sum to the shown amount.

### Entry mode

The entry mode is a `u8` at `+0x0B`. The lead time (`+0xC3`) is the
days-in-advance setting and applies to both modes.

| Value | Meaning             |
| ----: | ------------------- |
|     0 | Automatically enter |
|     1 | Remind              |

Other values read as Remind.

## Split lines (`0x100`)

A split schedule has one `0x100` record with the same layout as the register's
[split lines](transactions.md#split-lines-0x0b3) `0x0b3`: schedule ID, `u16`
sequence number, `i16` line count at `+0x06`, then 77-byte lines at `+0x08`.
Each line holds:

- `+0x00`: category or transfer-account handle.
- `+0x04`: tag handle.
- `+0x08`: memo string ID.
- `+0x0C`: signed amount in cents.

A schedule holds up to 251 lines. Lines beyond the tenth continue in `0x100`
records with the same key and sequence 1, 2 and so on. The sequence stops at
the first missing number. Files seen hold only sequence 0.

A split schedule has no category of its own. Its `0x0fc` `+0x4E` is ignored
when the line count is above 0.

## Transfer account

A schedule's transfer account is found as follows:

1. If the schedule's account is an investment account (`0x080` `+0x04` = 8)
   and `0x0fc` `+0x91` is nonzero, the transfer account is the `u16` at
   `0x0fd` `+0x12C`, when it names an existing account. This is the same
   offset as the [companion body](transactions.md#companion-body-0x0f8)
   transfer account (`+0x12C`).
2. Otherwise, or if that value is 0, the transfer account is the low 16 bits
   of `0x0fc` `+0x4E`. This applies only when the `u32` is nonzero, the low
   word is below `0x1000` and it names an existing account.
3. Otherwise, there is none.

A transfer schedule's category field therefore holds the transfer account's
handle.

## Skipped-occurrence flag (`0x105` +0x67)

Bit `0x10` of the byte at `0x105` `+0x67` is bit 12 of the [flags](#flags-0x105-0x66)
word. It marks a schedule that has a skipped-occurrence list in `0x158`. It is
likely not a link between the schedule and an entered instance.

## Loan payment flag (`0x105` +0x05)

Bit `0x0800` of the `u16` at `0x105` `+0x05` marks a loan payment schedule.
Its category field (`0x0fc` `+0x4E`) then holds the loan account handle,
which makes the schedule a transfer to the loan account rather than a
categorized payment. The shown amount for an occurrence is the loan's scheduled
payment when that occurrence is the loan's next payment. Otherwise, the usual
amount rules apply. A schedule counts as a loan payment only when the flag is
set and a loan exists whose account handle equals `0x0fc` `+0x4E`. For the loan
side, see [loans](loans.md#payment-schedule-link).

## Schedule link maintenance

A read operation can clear bit
`0x10` at `0x105` `+0x67` and assign a new group ID to the schedule's
`0x096` link. The register transaction remains in the file, but the two
links no longer share a group ID. This happens when the flag is set and the
`0x158` list is missing or empty. Likely, the new group ID is a side effect of
rewriting the skipped-occurrence list, not a separate link rule.

## Schedule groups

A schedule with a group number from 1 to 14 at `0x105` `+0x0E` is a group of
transactions. Its members are the [memorized transactions](memorized-transactions.md)
whose flag word A bits 0 to 3 equal the group number. Flag word A bits 16 to 19
hold the previous group number.

- The shown amount is the sum of the members' amounts. The stored amount and the
  amount type are ignored.
- The transaction type is forced to 3 (Transaction Group).
- The group is an investment group when its first member is an investment
  transaction. Then the `0x0200` bit of `0x105` `+0x05` is set.
- No schedule in files seen has a group number, and no memorized row has a
  group number.

## Payments (`0x110`)

For each scheduled transaction, a variable-length `0x110` record lists the
register transactions recorded as its payments. There is no fixed item size.
The record has this layout:

|       Offset | Width | Meaning                                                                                                                                       |
| -----------: | ----: | --------------------------------------------------------------------------------------------------------------------------------------------- |
|      `+0x00` |     4 | Key: the schedule's `0x0fc` key                                                                                                               |
|      `+0x04` |     4 | Number of payments `n`                                                                                                                        |
|      `+0x08` |    64 | Reserved: always zero in files seen                                                                                                           |
| `+0x48 + 8i` |     8 | Payment `i`: `u32` register reference, then the instance's original scheduled date (day `u8`, month `u8`, year − 1900 `u16`, or 0 if unknown) |

- **Length:** `72 + 8 × max(n, 5)` bytes, unused entries zero. The record is
  written whole.
- **Creation:** a schedule gets a record when its first payment is recorded.
- **Deletion:** deleting a schedule leaves its record behind, and entries for
  deleted register rows are kept.
- **Only link:** no register row stores the schedule reference.

## Open questions

See [open questions](open-questions.md#scheduled-and-memorized-transactions).
