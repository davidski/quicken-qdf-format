# Budgets

A budget is one `0x144` header plus one `0x14b` record for each budget year.
Integers are little-endian. Amounts are signed 64-bit cents.

These record types make up a budget:

| Type    | Role                                                |
| ------- | --------------------------------------------------- |
| `0x144` | Budget header                                       |
| `0x14b` | Budget year with category/month items               |
| `0x096` | Generic link; one row links a new budget to `0x144` |
| `0x080` | Account/category catalog; resolves category targets |
| `0x146` | Category groups; names group rows                   |
| `0x178` | Budget name record; see [new budget](#new-budget)   |
| `0x172` | Budget notes, see [notes](#notes-0x172)             |

## Header (`0x144`)

The base size is 256 bytes. The header holds these fields:

|  Offset | Width | Meaning                            |
| ------: | ----: | ---------------------------------- |
| `+0x00` |     4 | Budget ID                          |
| `+0x04` |    41 | Name, Windows-1252, NUL-terminated |

## Budget year (`0x14b`)

The record length varies. The 512-byte item size in the
[directory](directory.md) is the year header plus one item, which is the
shortest a record with any items can be. The full record is:

```text
256-byte year header + item_count × 256-byte items
```

The year header has these fields:

|  Offset | Width | Meaning                                                              |
| ------: | ----: | -------------------------------------------------------------------- |
| `+0x00` |     4 | Budget-year ID                                                       |
| `+0x04` |     4 | Parent budget ID (`0x144` `+0x00`)                                   |
| `+0x08` |     4 | Date: day `u8`, month `u8`, year − 1900 `u16`; January 1 of the year |
| `+0x0C` |     2 | Item count                                                           |

Item *i* starts at `0x100 + i × 0x100`. Each item has these fields:

|  Offset | Width | Meaning                                                               |
| ------: | ----: | --------------------------------------------------------------------- |
| `+0x00` |     4 | Target ID; meaning set by the target kind                             |
| `+0x04` |     4 | Flags                                                                 |
| `+0x20` |    96 | Twelve monthly budget amounts, January first                          |
| `+0x80` |    96 | Twelve secondary monthly values (manual rollover amounts, unverified) |
| `+0xE0` |     1 | Target kind (below)                                                   |
| `+0xE1` |     4 | Group ID: own ID on group rows, else the parent group                 |

The flags are:

| Value    | Meaning                                                                                                                        |
| -------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `0x0001` | Group row                                                                                                                      |
| `0x0002` | Income-direction marker on an account target: set on every kind `0x01` (transfer in) item, clear on kind `0x02` (transfer out) |
| `0x0010` | Line is in the budget                                                                                                          |
| `0x0020` | Parent row of a category                                                                                                       |
| `0x0100` | Parent family: set on the parent, "Other" and remainder rows (likely)                                                          |
| `0x0200` | Summary row: group rows and the parent's "Other" row (likely)                                                                  |
| `0x0400` | Recognised but never seen                                                                                                      |
| `0x0800` | Rollover enabled (unverified)                                                                                                  |
| `0x1000` | Income side: income categories, transfers in (kind `0x01`), paychecks, and their group rows                                    |
| `0x2000` | Seen only with `0x0800`; meaning unknown                                                                                       |
| `0x8000` | Parent's own remainder row ("Everything Else")                                                                                 |

Bit `0x0008` is unknown. It appears on parent rows. Parent and child category
rows can both be present, so don't sum every row.

Group rows hold zero in both monthly arrays in every file seen. They carry no
budget of their own. A group's total comes from its items, under the parent
rules below.

Amounts carry the cash-flow sign. Outflows (expense categories, transfers out,
loan payments) are negative. Inflows (income categories, transfers in, paycheck
lines) are positive. This holds whatever the `0x1000` flag says: an expense
category listed on the income side, such as a payroll deduction, is still
negative. Quicken's budget views and reports print the magnitude. A few expense
rows hold positive amounts (budgeted refunds).

### Parent budgets

A parent category's rows share its target ID and group ID:

- The parent row (`0x0020`).
- The "Other" row (`0x0300`).
- The remainder row (`0x8000`).

The Other and remainder rows are separate budget lines, and either can be
budgeted. Match the remainder by both target ID and group ID, because a
category can have rows in more than one group.

Use the set bits of the parent and remainder rows to find the parent's budget:

| Parent `0x0010` | Remainder `0x0010` | Parent's budget                                                                                                      |
| --------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------- |
| set             | set                | Sum of the budgeted rows under it, Other and remainder included. Ignore the parent's stored amounts.                 |
| set             | clear              | The parent's own stored amounts (`0x20`), covering the whole subtree. Its subcategories are not budgeted separately. |
| clear           | any                | Sum of the budgeted rows under it.                                                                                   |

Example (invented): a parent has `0x0010`, its remainder does not, and the
parent stores 50.00 in every month. Its budget is 600.00 for the year, and
spending in any of its subcategories counts against it.

Item byte `+0x08` is 0, 1 or 2. Its meaning is unknown.

## Target kind

Target IDs come from several numbering schemes (categories, accounts,
paychecks, groups), and the numbers collide. Resolve an item's target in this
order:

1. Flag `0x0001` set: a **group** row. The group ID is `+0xE1`. Do not resolve
   `+0x00`.
2. Otherwise `+0xE0` is the target kind:

|  Value | Target       | `+0x00` resolves through                                 | Confidence |
| -----: | ------------ | -------------------------------------------------------- | ---------- |
| `0x00` | Category     | `0x080` category catalog                                 | Confirmed  |
| `0x01` | Account      | Account handle, transfer in                              | Confirmed  |
| `0x02` | Account      | Account handle, transfer out                             | Confirmed  |
| `0x10` | Paycheck     | Paycheck ID, `0x0c6` `+0x53` ([paychecks](paychecks.md)) | Confirmed  |
| `0x11` | Loan account | Account record ID at [`0x0a3` `+0x00`](accounts.md)      | Confirmed  |
| `0x12` | Savings goal | Account handle                                           | Probable   |

On group rows, `+0xE0` is the kind the group holds: `0x10`, `0x11` or `0x12`
for the paycheck, loan and savings-goal groups, else 0. Loan targets are
described in [loans](loans.md).

A row written before the target-kind byte existed can carry `0x10` for a
category that has since been deleted. Kind `0x10` alone doesn't prove a
paycheck target. Check that a `0x0c6` record has that ID.

## Group names

Every item carries a group ID at `+0xE1`. On a group row, `+0xE0` says where
the name comes from:

|  Value | Group          | Name                                            |
| -----: | -------------- | ----------------------------------------------- |
| `0x00` | Category group | `0x146` record whose `+0x00` equals `+0xE1`     |
| `0x10` | Paychecks      | Fixed label `Paychecks`, no record              |
| `0x11` | Loan payments  | Fixed label `Detailed Loan Payments`, no record |
| `0x12` | Savings goals  | Fixed label `Savings Goals`, no record          |

The three labels are the English text Quicken uses for these groups (probable).
The file stores no name for them.

The three built-in groups take the first three IDs from 0 to 999 that no
category group uses. ID 0 always counts as used. Loan payments take the first
ID, paychecks the second, and savings goals the third. Their IDs therefore move
when category groups are added or deleted, and can differ between budget years.

A kind-0 group ID with no `0x146` record is a deleted category group. Its
name was not found anywhere in the files seen.

To name a non-group item's group, find the group row with the same `+0xE1` in
the same budget year and use that row's kind. Within a year, each group ID has
one group row. Don't look the ID up in `0x146` first. The built-in groups' IDs
move, so an older year's paycheck or loan group can have the ID of a category
group created later. An item with group ID 0 has no group.

Group membership is stored per year. A category item's `+0xE1` is normally
its category's current group (`0x080 +0x32A`, see
[categories](categories.md)), but it can differ. Use `+0xE1` to group a
year's items.

Group rows appear to be stored in alphabetical order of their names
(unverified).

### Category group (`0x146`)

Each record is 84 bytes and holds one user-defined category group. Type
`0x07f` is the [tag catalog](tags.md), not category groups, so the two ID
ranges share numbers only by coincidence.

|  Offset | Width | Meaning                                                          |
| ------: | ----: | ---------------------------------------------------------------- |
| `+0x00` |     4 | Group ID; matches `0x14b` item `+0xE1` and `0x080 +0x32A`        |
| `+0x04` |     4 | Sort index, zero-based                                           |
| `+0x08` |    41 | Name, Windows-1252, NUL-terminated                               |
| `+0x31` |     4 | Flags; bits 0–1 give the group's income/expense mix (unverified) |

IDs are not dense. Deleted groups leave gaps.

## Historical budget maintenance

A budget year (`0x14b`) can keep items whose targets are missing from the
current catalog or paycheck definitions. Those items can still carry nonzero
monthly amounts.

Quicken can rewrite the item lists of historical years. In the files seen,
several years had different item lists after budgets were viewed and the file
was closed without edits. The unmatched items were gone, and some of their
monthly amount patterns had no exact match in the new lists.

In both budgets seen, most year records had been rewritten to one shared item
list, and every year in the later copy held that same list. Items missing from
the current list are dropped, and the new list's items are added. Retained
items keep their flags, and nearly all keep their amounts. The action that
triggers the rewrite is unknown. The item lists alone can't show whether
Quicken kept the amounts under other targets.

## New budget

Creating a budget adds these records. Only `0x14b` uses linked slots.

| Type    | Records       | Content                                                      |
| ------- | ------------- | ------------------------------------------------------------ |
| `0x144` | One           | Header; see below                                            |
| `0x14b` | One per year  | The full item table, linked slots of 4,056 bytes plus a tail |
| `0x178` | One, 57 bytes | Budget name record; see below                                |
| `0x156` | One           | Client ID, class 9, reference = budget ID                    |
| `0x096` | One           | Link to the `0x144` record                                   |

For a type with no records, the first key is 1, and the type's next key becomes
2.

After the name, the header holds these fields: `+0x6E` `u16` (`0x0C84` in the
one sample, meaning unknown), `+0x76` date of January 1 of the earliest year,
and `+0x7A` byte 1 (meaning unknown).

The year header at `+0x0E` holds the save date (4 bytes, in the same format as
`+0x08`), then the second, minute and hour bytes.

The budget name record (`0x178`) has these fields:

|  Offset | Width | Meaning                            |
| ------: | ----: | ---------------------------------- |
| `+0x00` |     4 | Record ID                          |
| `+0x04` |     4 | Budget ID                          |
| `+0x08` |    41 | Name, Windows-1252, NUL-terminated |
| `+0x31` |     8 | Save time, Unix milliseconds       |

### Item table order

Every year of a new budget holds the same list, in this order:

1. Income categories (catalog family 0), then expense categories (family 1),
   each sorted by path, case-insensitively, compared one path component at a
   time. A category with subcategories gets three rows: parent (`0x0120`),
   Other (`0x0300`) and remainder (`0x8100`). Categories without subcategories
   get flags 0. Income rows add `0x1000`. Group ID: the category's group.
2. Two rows per account, sorted by account family then name: transfer in
   (kind 1, flags `0x1002`) and transfer out (kind 2, flags 0). The hidden
   bill-presentment account is left out.
3. One kind-`0x11` row per loan account (target = account record ID, group =
   the loan group).
4. One group row per `0x146` group, sorted by name: flags `0x1201` if the group
   holds income-side rows, otherwise `0x0201`. Then the loan (`0x11`, flags
   `0x0201`), paycheck (`0x10`, `0x1201`) and savings-goal (`0x12`, `0x0201`)
   groups.

A budgeted line gets flag `0x0010` and its monthly amounts. Byte `+0x08` was 2
on the budgeted lines of the first year created and 0 in a year added later.
Its meaning is unknown.

## Notes (`0x172`)

Each record is 70 bytes and holds one budget note, attached to one category
cell of one budget month. Status: **confirmed**.

|  Offset | Width | Meaning                                              |
| ------: | ----: | ---------------------------------------------------- |
| `+0x00` |     4 | Record ID                                            |
| `+0x04` |     4 | Category, a `0x080` key                              |
| `+0x08` |     4 | Budget year, a [`0x14b`](#budget-year-0x14b) key     |
| `+0x0C` |     4 | Month, 0-based (0 = January)                         |
| `+0x10` |     4 | Note text, a [string pool](strings.md) ID            |
| `+0x14` |    50 | Zero in every record seen                            |

The budget year gives both the budget (its `+0x04` budget ID) and the calendar
year, so a note needs no budget ID of its own. In the [example](#example) below,
a note on category 4210 in the January 2025 cell has `+0x04` = 4210, `+0x08` =
120 and `+0x0C` = 0.

## Example

Invented budget `Household`, ID 7, year 2025:

```text
0x144  +0x00 = 7      +0x04 = "Household"
0x14b  +0x00 = 120    +0x04 = 7    +0x08 = 01 01 7d 00 (2025-01-01)   +0x0C = 2
  item 0: +0x00 = 4210  flags 0x0000  kind 0x00  monthly −25000 (−250.00) × 12
  item 1: +0x00 = 4     flags 0x1201  kind 0x10  group 4  (paycheck group)
```

With category groups 1 and 2 in use, the built-in groups get IDs 3 (loan
payments), 4 (paychecks) and 5 (savings goals).

## Open questions

See [open questions](open-questions.md#budgets).
