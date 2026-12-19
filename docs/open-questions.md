# Open questions

Unresolved points, grouped by page. Each page links here.

## [Container](container.md)

- Internal layout of `.QTX`, and the page and record layouts of `.QEL`.
- What the register record's bytes `+0x10` to `+0x23` hold beyond the cloud
  sync ID, and what the `0x099` records that repeat it are.
- How Quicken treats a list that has a dead slot inside its used range.
  No file seen has one.

## [Record index](record-index.md)

- Contents of `0x0cd` records with `seq` ≥ 1, and what the `0x0cd` type is.
- Whether files with freed leaf pages need the chain walk rather than a scan
  of all kind-8 pages.
- A file with a non-empty free-page list. None has been seen.

## [String pool](strings.md)

- Which record types reference strings without being counted by a recount.

## [Transactions](transactions.md)

- Other `0x0f7` flag bits and unknown bytes.
- Meaning of `0x0f8` `+0xE0` on actions other than `Added`, including
  reinvested dividends dated earlier than the row and contributions dated
  months later.
- What the target shares in `0x0f8` `+0x118` mean, and bits 7 and 24 of the
  `0x0f7` flags (both common).
- Names of investment action codes not seen in files.
- Who writes check-number codes −2 and −10, and whether −11 shows `OXfr`.
- Whether placeholder entries (flag bit 18) relate to lot assignments.

## [Accounts](accounts.md)

- Investment subtypes and IRA designations marked unverified.
- Where a past statement's ending date is stored. `0x09c` keeps only the date
  of the latest marked row.
- `0x0a6 +0x60` (probable next statement date) and the other `0x0a6` and
  `0x09c` bytes.

## [Categories](categories.md)

- Meaning of the three-character code in tax-line labels.
- Which category type value (0 or 1) is income, and the high nibble of
  `0x080 +0x2A9`.

## [Securities](securities.md)

- Unknown `0x0f2` bytes: `+0x104`, `+0x116`, `+0x12D`, `+0x146` to `+0x165` and
  those from `+0x186`. Whether the older asset mix at `+0xF4` is ever
  rewritten, and what it holds on an option.
- Coupon rate, yield and back load: no file seen has a nonzero value.
- Where the `.QPH` price types 0, 30, 40 and 50 at `+0x08` come from, and which
  of two rows for the same date Quicken itself keeps.

## [Loans](loans.md)

- Fields `+0x1E` (second length, perhaps a balloon term), `+0x2E`, `+0x7D`,
  `+0x81` (reminder mode), `+0x85`, the 24 bytes from `+0x89`, `+0x9F9`,
  `+0x9FB` and `+0x9FC`.
- The text that `+0x79` points to, and why some loans store 0 at `+0x2A`
  although they have a split line 1.
- Whether extra principal is folded into split line 0 and the following
  `0x0cc` payment after it changes.
- Online, adjustable-rate and asset-linked loans were not observed.

## [Budgets](budgets.md)

- Target flag bits other than those documented, for example `0x0002` and `0x0200`.
- What triggers historical budget maintenance.
- The sign convention for expense amounts.

## [Paychecks](paychecks.md)

- Line types 3, 4 and other values.
- Whether layouts and `+0x150` are stable across builds.
- Name field length (at most 67 bytes if it ends at `+0x47`, unverified).

## [Saved reports](saved-reports.md)

- Most component words and the filter trailer.
- Report type number to name mapping.
- Width of each group capacity entry.
- A category group with filter-word bit 1 clear, and how categories created after
  saving are marked.

## [Scheduled and memorized transactions](scheduled-transactions.md)

- The contents of the `0x0fe` body and the `0x101` line extensions. All are zero
  in files seen, apart from the `0x101` line count.
- The meaning of `0x105` `+0x20` values 1 and 2, the `+0xF4` status byte, the
  online bill flag bits, and the unnamed bytes of the frequency block.
- Which `0x105` `+0x66` bits other than 6 to 10, 12, 13 and 14 are used.
- How a loan payment schedule's amount is computed when it matches the loan's
  next payment. No file seen has a matching case.
- How an amount type 5 schedule differs from type 0, if at all.
- The text shown for a live schedule of transaction type 5.
- The exact condition for investing transfer lines of one split to share a
  counterpart row.
- Whether the `0x100` sequence 1 and higher records, `0x121`, and group
  schedules match the documented layout. No file seen has a group schedule or a
  split schedule over ten lines.

## [Memorized transactions](memorized-transactions.md)

- `0x10f` flag word A bits 25–26 (always set) and the meaning of the other
  transaction-type values.
- `0x107 +0x12C` on banking rows of older files.
- `0x107 +0x28`, `+0xC0` and `+0xC8`.
- `0x156` object classes 0, 8 and 9, and the flag at `+0x20`.

## [Transaction notes, flags and attachments](transaction-annotations.md)

- Flag colors other than Green.
- The `0x14f`/`0x150` variants.
- Cloud-only attachments (location ≠ 0).

## [Sign-in records](sign-in.md)

- Bit 8 of the `0x05c` flags, `+0x165`, and the first 128 bytes of `0x039`.
- The role of `0x187` `+0x04` through `+0x13`, and of its other fields after
  `+0x20`.
- Which `0x04d` token slots belong to which synced resource.
- Whether the `0x062` list is exactly the accounts with cloud sync enabled.
- The `0x0f5` bytes from `+0x4A`.
- Behavior after signing out of the Quicken ID or changing its email.
