# Budgets

A budget is one `0x144` header and one `0x14b` record per budget year.
Integers are little-endian. Amounts are signed 64-bit cents.

| Type    | Role                                                |
| ------- | --------------------------------------------------- |
| `0x144` | Budget header                                       |
| `0x14b` | Budget year with category/month items               |
| `0x096` | Generic link; one row links a new budget to `0x144` |
| `0x080` | Account/category catalog; resolves category targets |

## Header (`0x144`)

Base size 256 bytes.

| Offset | Width | Meaning                            |
| -----: | ----: | ---------------------------------- |
| `0x00` |     4 | Budget ID                          |
| `0x04` |    41 | Name, Windows-1252, NUL-terminated |

## Budget year (`0x14b`)

Variable length. The 512-byte item size is a minimum. The full record is:

```text
256-byte year header + item_count × 256-byte items
```

Year header:

| Offset | Width | Meaning                                                              |
| -----: | ----: | -------------------------------------------------------------------- |
| `0x00` |     4 | Budget-year ID                                                       |
| `0x04` |     4 | Parent budget ID (`0x144` `+0x00`)                                   |
| `0x08` |     4 | Date: day `u8`, month `u8`, year − 1900 `u16`; January 1 of the year |
| `0x0C` |     2 | Item count                                                           |

Item *i* starts at `0x100 + i × 0x100`:

| Offset | Width | Meaning                                                               |
| -----: | ----: | --------------------------------------------------------------------- |
| `0x00` |     4 | Target ID; meaning set by the target kind                             |
| `0x04` |     4 | Flags                                                                 |
| `0x20` |    96 | Twelve monthly budget amounts, January first                          |
| `0x80` |    96 | Twelve secondary monthly values (manual rollover amounts, unverified) |
| `0xE0` |     1 | Target kind (below)                                                   |
| `0xE1` |     4 | Group ID: own ID on group rows, else the parent group                 |

Flags:

| Bit      | Meaning                                         |
| -------- | ----------------------------------------------- |
| `0x0001` | Group row                                       |
| `0x0800` | Rollover enabled (unverified)                   |
| `0x1000` | Set on transfer-in account rows (kind `0x01`)   |

Other bits (for example `0x0002`, `0x0200`) are unknown. Parent and child
category rows can both be present, so do not sum every row.

## Target kind

Target IDs come from several numbering schemes (categories, accounts,
paychecks, groups) that collide. Resolve them in this order:

1. Flag `0x0001` set: a **group** row. The group ID is `+0xE1`. Do not resolve
   `+0x00`.
2. Otherwise `+0xE0` is the target kind:

| `+0xE0` | Target       | `+0x00` resolves through                                 | Status     |
| ------: | ------------ | -------------------------------------------------------- | ---------- |
|  `0x00` | Category     | `0x080` category catalog                                 | confirmed  |
|  `0x01` | Account      | Account handle, transfer in                              | confirmed  |
|  `0x02` | Account      | Account handle, transfer out                             | confirmed  |
|  `0x10` | Paycheck     | Paycheck ID, `0x0c6` `+0x53` ([paychecks](paychecks.md)) | confirmed  |
|  `0x11` | Loan account | Account record ID at [`0x0a3` `+0x00`](accounts.md)        | confirmed  |
|  `0x12` | Savings goal | Account handle                                           | unverified |

On group rows, `+0xE0` is the kind the group holds: `0x10`, `0x11` or `0x12`
for the paycheck, loan and savings-goal groups, else 0. Group names are not
mapped.

A row written before the target-kind byte existed can carry `0x10` for a
category that has since been deleted. Kind `0x10` alone does not prove a
paycheck target: check that a `0x0c6` record has that ID.

## Historical budget maintenance

A budget year (`0x14b`) can retain items whose targets are missing from the
current catalog or paycheck definitions. Those items can still carry nonzero
monthly amounts.

In Quicken for Windows 27.1.69.53, several historical years had different
item lists after the user viewed budgets and closed the file without editing
the budgets. The unmatched items were gone. Some of their monthly amount
patterns had no exact match in the new lists.

The exact trigger is unknown. The new lists alone cannot establish whether
Quicken preserved the amounts under other targets.

## Example

Invented budget `Household`, ID 7, year 2025:

```text
0x144  +0x00 = 7      +0x04 = "Household"
0x14b  +0x00 = 120    +0x04 = 7    +0x08 = 01 01 7d 00 (2025-01-01)   +0x0C = 2
  item 0: +0x00 = 4210  flags 0x0000  kind 0x00  monthly −25000 (−250.00) × 12
  item 1: +0x00 = 3     flags 0x0201  kind 0x10  group 3  (paycheck group)
```

The sign convention for expense amounts is unverified.
