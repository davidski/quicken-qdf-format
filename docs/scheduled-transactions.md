# Scheduled and memorized transactions

Scheduled bills, deposits and transfers, and memorized payees.

## Record families

| Type                               | Item size | Role                                                                  |
| ---------------------------------- | --------: | --------------------------------------------------------------------- |
| `0x0fc`                            |       211 | Scheduled transactions; one per schedule                              |
| `0x105`                            |       280 | Scheduled-transaction body, same ID as `0x0fc` (unverified)           |
| `0x0c2`, `0x12b`, `0x12d`          |           | Sidecars of `0x0fc`                                                   |
| `0x106`                            |       211 | Memorized transactions                                                |
| `0x107`, `0x10f`                   |           | Memorized-transaction companions, one per `0x106` record (unverified) |
| `0x079`, `0x0f1`, `0x12c`, `0x12e` |           | Sidecars of `0x106`                                                   |

Both families carry ordinary transaction data: account, payee, memo,
category, transfer account and split lines. In `0x0fc`, the `u32` category
field is at `+0x4e`; other byte offsets in `0x0fc` and `0x105` are not mapped.

## Values

These are the stored values; their offsets are unverified.

**Date:** day `u8`, month `u8`, year − 1900 `u16`. `12/31/5000` means no end
date. On a schedule the transaction date is the next due date.

**Remaining payments:** 999 means unlimited.

### Amount type

The stored amount and the amount Quicken shows differ by amount type:

| Value | Meaning                        | Shown amount                     |
| ----: | ------------------------------ | -------------------------------- |
|     0 | Fixed                          | Equals the stored amount         |
|     1 | Estimated from recent payments | Average of recent payments       |
|     2 | From the credit-card balance   | The card balance on the due date |

On an estimated schedule the stored split lines can be stale: they need not
sum to the shown amount.

### Entry mode

| Value | Meaning             |
| ----: | ------------------- |
|     0 | Remind              |
|     1 | Automatically enter |

Lead time is the days-in-advance setting and applies to both modes.

### Method

Text values: `Payment`, `Deposit`, `Transfer`, `Paycheck Deposit`. A
`Paycheck Deposit` schedule is not linked to a paycheck definition
(see [paychecks](paychecks.md#what-is-and-isnt-stored)).

### Linked flag (`0x105` +0x67)

Bit `0x10` of the byte at `0x105` `+0x67` marks a schedule with an entered
instance linked: its `0x096` link shares a group with the `0x0f7` link of the
register transaction entered from it (unverified).

### Loan payment flag (`0x105` +0x05)

Bit `0x0800` of the `u16` at `0x105` `+0x05` marks a loan payment schedule.
Its category field (`0x0fc` `+0x4e`) then holds the loan account handle,
which makes the schedule a transfer to the loan account rather than a
categorized payment. See
[loans](loans.md#payment-schedule-link).

### Schedule link maintenance

In Quicken for Windows 27.1.69.53, a read operation can clear bit
`0x10` at `0x105` `+0x67` and assign a new group ID to the schedule's
`0x096` link. The register transaction remains in the file, but the two
links no longer share a group ID.

## Open questions

- Field offsets in `0x0fc`, `0x105` and `0x106`.
- Roles of the sidecar and companion types.
- Schedule groups and their link to memorized transactions.
