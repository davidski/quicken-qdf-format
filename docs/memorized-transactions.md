# Memorized transactions

Memorized transactions (the Memorized Payee List and QuickFill) use the same
record shapes as register transactions under their own item types. All of
them are keyed by the memorized transaction's reference, the `0x106` key.

```text
0x106 memorized row        (211 bytes, own key from the next-key table)
  ├─ 0x107 companion body  (360 bytes, same key)
  ├─ 0x10f flags and rules (190 bytes, same key)
  └─ 0x10a split lines     (778 bytes, (key, sequence), only for 2+ lines)
```

`0x107`, `0x10f` and `0x10a` do not use the next-key table: their entries
stay 0. The `0x106` key space is independent of register references, so a
memorized row and a register row with the same number are unrelated.

## Memorized row (`0x106`)

The row has the same layout as the [register row](transactions.md#register-row-0x0f7),
with these differences:

| Offset  | Width | Meaning                                                                                                                                                                         |
| ------- | ----: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `+0x00` |     4 | Memorized reference (the key)                                                                                                                                                   |
| `+0x04` |     2 | Account handle. **0 = not tied to an account**                                                                                                                                  |
| `+0x06` |     4 | Date last used: the date of the transaction when it was last memorized (day, month, year − 1900)                                                                                |
| `+0x10` |    20 | Cloud sync ID, as on register rows. All zero in files seen                                                                                                                      |
| `+0x24` |     8 | Amount, signed cents                                                                                                                                                            |
| `+0x2C` |    13 | Check-number text, as on register rows                                                                                                                                          |
| `+0x4E` |     4 | Category handle, or the account handle for a transfer. On a split, the first line's category                                                                                    |
| `+0x52` |     4 | Tag handle                                                                                                                                                                      |
| `+0x5F` |     4 | Flags: bit 0 = split. Bits 2–4 are 2 (mask value `0x08`) when the mark-as-cleared option (`0x10f` flag word A bit 6) is off, and 0 when it is on. They are not a cleared status |
| `+0x63` |     4 | Payee [string](strings.md) ID                                                                                                                                                   |
| `+0x67` |     4 | Memo string ID. 0 = none                                                                                                                                                        |
| `+0x85` |     4 | Security reference (investment rows only)                                                                                                                                       |
| `+0x89` |     8 | Shares (investment rows only)                                                                                                                                                   |
| `+0x91` |     2 | Investment action (investment rows only). 0 otherwise                                                                                                                           |

Memorized rows leave these register-row fields at 0:

- The sort key at `+0x0A`.
- The other transfer leg at `+0x56`.
- The status word at `+0x5A`.
- The amount copies at `+0x93` and `+0xA3`.
- The commission at `+0xAB`.
- The row GUID at `+0xC3`.

A transfer is memorized as one row, from the side it was entered on.

When a transaction is memorized again, Quicken writes the new row under a
**new key** and removes the old row. It frees the old row's `0x106`, `0x107`
and `0x10f` records, any `0x10a` records and its `0x096` link. The old row's
`0x156` client ID remains, and the new row gets a new one.

Rows added by QIF import are not memorized. A payee can hold several memorized
rows (by default at most 50). When the limit is reached, the oldest unlocked
row is replaced.

Removing a memorized row also removes its `0x107` and `0x10f` records and all
sequences of its `0x10a` records. This is unverified for splits.

## Companion body (`0x107`)

The memorized counterpart of the register
[companion body](transactions.md#companion-body-0x0f8). On banking rows, it
holds only the key, with the rest zero, including the 16-byte ID at `+0x04`.
Investment rows use the price at `+0xB8` and the following share fields, and
`+0x12C` holds the transfer account. Some older banking rows also carry a copy
of the low 16 bits of `0x106 +0x4E` at `+0x12C`. The reason is unknown.

## Flags and rules (`0x10f`)

The record has these fields:

| Offset  | Width | Meaning                                                                                     |
| ------- | ----: | ------------------------------------------------------------------------------------------- |
| `+0x00` |     4 | Memorized reference                                                                         |
| `+0x04` |     4 | Flag word A (below)                                                                         |
| `+0x08` |     4 | Flag word B: bit 4 = investment action, bit 5 = amount filter on, bit 6 = account filter on |
| `+0x3E` |     2 | Number of split lines (0 if not split)                                                      |
| `+0x44` |     8 | Amount filter: range start, cents                                                           |
| `+0x4C` |     8 | Amount filter: range end, cents                                                             |
| `+0x54` |     2 | Amount filter condition                                                                     |
| `+0x56` |     4 | "Rename to" payee string ID. 0 = none                                                       |
| `+0x5A` |    20 | Account filter: up to 10 account handles (`u16`)                                            |

Other bytes are zero in every file seen.

Flag word A has these bits:

| Bits  | Mask         | Meaning                                                                                                                                                           |
| ----- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0–3   | `0x0000000F` | [Scheduled-transaction group](scheduled-transactions.md#schedule-groups) (0 = none)                                                                               |
| 4–5   | `0x00000030` | Transaction type: 2 = payment, 3 = deposit. 0 and 1 not seen                                                                                                      |
| 6     | `0x00000040` | Mark as cleared: the option that marks a transaction filled in from this row as cleared (effect unverified). Set exactly when bits 2–4 of `0x106 +0x5F` are not 2 |
| 13    | `0x00002000` | Has a category                                                                                                                                                    |
| 14    | `0x00004000` | Electronic payment, only when the transaction type is 1                                                                                                           |
| 15    | `0x00008000` | Split amounts are percentages                                                                                                                                     |
| 16–19 | `0x000F0000` | Last scheduled group                                                                                                                                              |
| 20    | `0x00100000` | Amortize                                                                                                                                                          |
| 23    | `0x00800000` | Locked: QuickFill does not overwrite or replace the row                                                                                                           |
| 24    | `0x01000000` | Show on calendar                                                                                                                                                  |
| 25–26 | `0x06000000` | Always set; meaning unknown                                                                                                                                       |
| 27    | `0x08000000` | Never auto-categorize. The same on every row of one payee                                                                                                         |

A row the user memorizes explicitly is locked and shown on the calendar. Rows
memorized automatically from register entry are not locked.

## Split lines (`0x10a`)

The layout is the same as the register [split lines](transactions.md#split-lines-0x0b3).
Records are keyed by `(memorized reference, sequence)`, with up to 10 lines per
record. Sequence 1 and up hold lines 11 and beyond. A record exists only when
the transaction has **two or more** lines. A one-line split sets bit 0 of
`0x106 +0x5F` and sets `0x10f +0x3E` to 1, with no `0x10a` record. The line ID
at `+0x31` is 0 on rows written by current versions.

## Links

Each memorized row has one `0x096`
[identity link](record-index.md#identity-links-0x096-50-bytes) (target type
`0x106`). When a register row is memorized, its link joins the memorized row's
identity group. Links to removed memorized rows are not cleaned up.

### Client ID map (`0x156`)

`0x156` (38 bytes) maps an object to a stable 16-byte client ID:

| Offset  | Meaning                |
| ------- | ---------------------- |
| `+0x04` | Object class           |
| `+0x08` | Object reference       |
| `+0x0C` | GUID                   |
| `+0x1C` | `u16` split line index |
| `+0x1E` | Split line ID          |

Object classes:

| Value | Object                 |
| ----: | ---------------------- |
|     1 | Category               |
|     3 | Account                |
|     4 | Renaming rule          |
|     5 | Memorized transaction  |
|     7 | Register split line    |
|    10 | Scheduled split line   |
|    11 | Memorized split line   |

Re-memorizing adds a new class-5 entry, with a new client ID, for the new key.
The old entry stays, so a file can hold class-5 entries for memorized rows
that no longer exist.

Quicken adds one class-7 row for each split line the user types. Its object
reference is the register reference, and `+0x1C` holds the line's split index.
Lines added by QIF import (line ID 0) get none. A writer that writes
imported-form split lines needs no `0x156` rows and does not advance the
`0x038` next key. A writer that writes typed-form lines should add them (see
[adding a split or transfer](transactions.md#adding-a-split-or-transfer)).

The cloud sync ID at `0x106 +0x10` is a different identifier from the class-5
GUID. The `0x10f` record has no sync ID of its own.

## Open questions

See [open questions](open-questions.md#memorized-transactions).
