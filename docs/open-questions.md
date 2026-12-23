# Open questions

Unresolved points, grouped by page. Each page links to its heading here.

## [Container](container.md)

- `.QTX`: the meaning of the stamp's leading digits, scaling of percent cells,
  and the meaning of the cell kinds that mark dollar cells.
- `.QTX`: the label of each cell. No cell is linked to a label yet.
- `.QTX`: the identities of the unlabeled rate-struct fields, and the zero
  block at `+0x0B0`.
- `.QTX`: whether the 283-cell build used the same cell order, what the 34 spare
  positions hold, and what Tax Planner shows after a `0x20242501` stream is
  discarded. No file with user-entered scenarios has been checked.
- `.QEL` page layout, field order after the key, the header counters, and the
  names of the sync request tags.
- What the register record's bytes `+0x10` to `+0x23` hold beyond the cloud
  sync ID, and what the `0x099` records that repeat it are.
- How Quicken treats a list that has a dead slot inside its used range.
  No file seen has one.

## [Directory](directory.md)

- Which reports use the `0x162`, `0x164`, `0x166` and `0x17d` column sets.
- What the `0x119` names (`SXD<n>`) stand for.
- The roles of `0x0f4` and `0x11a`, and which list `0x181` belongs to.

## [Record index](record-index.md)

- Contents of `0x0cd` records with `seq` ≥ 1.
- The names of the `0x14a` edition codes.
- Whether files with freed leaf pages need the chain walk rather than a scan
  of all kind-8 pages.
- How a non-empty free-page list behaves. No file seen has one.
- The exact rule for the next `0x096` stamp when two records are saved within
  one second.

## [String pool](strings.md)

- Which record types reference strings without being counted by a recount.
- Which `0x111` renaming-rule field is the matched text and which the new
  name, what `+0x04` and `+0x2E` select, and what the two dates mean.

## [Transactions](transactions.md)

- Other `0x0f7` flag bits and unknown bytes, including the meaning of
  `+0x0E` (`0xFFFF`) and `+0x77` (`0x11`), which are constant on every row
  seen.
- Meaning of `0x0f8` `+0xE0` on actions other than `Added` and `ContribX`,
  including reinvested dividends dated earlier than the row.
- Whether a split line out of an IRA, or into an account with another
  subtype, uses `WithdrwX` or `XOut` for its counterpart.
- What the target shares in `0x0f8` `+0x118` mean, and bit 7 of the
  `0x0f7` flags (both common).
- Names of investment action codes not seen in files.
- Who writes check-number codes −2 and −10.
- What Quicken shows as the amount of a `Sold` or `SoldX` row whose `+0x93`
  is 0.
- Whether placeholder entries (flag bit 18) relate to lot assignments.

## [Accounts](accounts.md)

- The meaning of `0x09c` `+0x20`, and of the high words of the `0x0a6`
  category pairs on accounts other than credit cards.
- Whether `0x09c` `+0x08` on an online account is the statement ending date, as
  expected.
- Whether Account Details shows a stored credit limit of 0 as 0 or as blank.
- The `0x0a4` CheckFree fields, and the `0x0ab` fields at `+0x10`, `+0x1C`,
  `+0x20` and `+0x28`.

## [Categories](categories.md)

- Meaning of the second and third characters of the code in tax-line labels.
- Whether `0x080 +0x2A9` bit `0x20` is the Tax-related setting, and what bit
  `0x40` means.
- What category type 2 at `+0x04` is. No file seen has one.
- The other bits of `+0x2AB`, and whether bits `0x01` and `0x02` mean anything
  apart.

## [Securities](securities.md)

- Unknown `0x0f2` bytes: `+0x104`, `+0x116`, `+0x126` to `+0x12D` and
  `+0x146` to `+0x165`. Whether the older asset mix at `+0xF4` is ever
  rewritten, and what it holds on an option.
- Coupon rate, yield and back load: no file seen has a nonzero value.
- Where the `.QPH` price types 0, 30, 40 and 50 at `+0x08` come from, and which
  of two rows for the same date Quicken itself keeps.
- Whether a `.QPH` quote dated after the current day counts as the
  [latest price](securities.md#latest-price).

## [Loans](loans.md)

- Fields `+0x1E` (second length, perhaps a balloon term), `+0x2E`, `+0x7D`,
  `+0x81` (reminder mode), `+0x85`, the 24 bytes from `+0x89`, `+0x9F9`,
  `+0x9FB` and `+0x9FC`.
- The text that `+0x79` points to, and why loans store 0 at `+0x2A`
  although they have a split line 1 (a newly created loan does too).
- Whether extra principal is folded into split line 0 and the following
  `0x0cc` payment after it changes.
- Online, adjustable-rate and asset-linked loans were not observed.

## [Budgets](budgets.md)

- Target flag bits `0x0008` and `0x2000`, and whether `0x0100` and `0x0400` have
  effects of their own.
- What triggers historical budget maintenance, which rewrites every year's item
  list to a single current list.

## [Paychecks](paychecks.md)

- The names of line types 3, 4 and 5, and whether types above 6 exist.
- Whether a definition line's tag (`+0x04`) is copied like its memo. No file
  seen has a tagged line.
- Whether layouts and `+0x150` are stable across builds.
- The `u16` at `+0x45` of the definition.
- The `u32` at `+0x9AA` of `0x0ee`.

## [Saved reports](saved-reports.md)

- Most bits of component `+0x76`, and header words `+0x34`, `+0x36` and `+0x38`.
- Which category flags at `+0x2AB` keep a new category out of the
  saved-report alert.
- Names of report types 33, 41, 48 to 51, 60, 61 and 63.
- Interval codes 2, 3, 4 and 7.
- What header word `+0x42` records on cash-flow reports.
- The account list direction on report types other than 2, 4, 14, 29 and 47.

## [Scheduled and memorized transactions](scheduled-transactions.md)

- What the 74 bytes of `0x0fe` and the 30-byte `0x101` lines held in the older
  format. Those bytes are zero in files seen.
- What sets `0x105` `+0x20` to 1 (it behaves as 0), the `+0xF4` status byte,
  the online bill flag bits, and the unnamed bytes of the frequency block.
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
- Whether a transaction filled in from a row with mark as cleared (bit 6) is
  entered as cleared or reconciled.
- `0x107 +0x12C` on banking rows of older files.
- `0x107 +0x28`, `+0xC0` and `+0xC8`.
- `0x156` object classes 0, 8 and 9, and the flag at `+0x20`.

## [Transaction notes, flags and attachments](transaction-annotations.md)

- Flag colors other than Green.
- Several attachments on one transaction, and image attachments.
- The `0x14f`/`0x150` variants.
- Cloud-only attachments (location ≠ 0).

## [Cache and view-state records](state-records.md)

- The meaning of `0x067` periods and years, the field at `+0x16`, and whether
  banking interest feeds code 251.
- The entry layout of `0x0e9` and the role of its first field.
- Which `0x147` fields besides column ID and width hold state.
- Why internal accounts have no `0x16e` record, and why its refresh time is in
  seconds in some records and milliseconds in others.
- The labels of the `0x05a` field codes, and what the `0x05b` member IDs refer
  to.
- Why the first `0x069` entry of a topic stores some fields with a different
  control type than later entries.
- The `0x116` bytes outside the filter block and the name, and which
  snapshot panels own which records.

## [Sign-in records](sign-in.md)

- Bit 8 of the `0x05c` flags, `+0x165`, and the first 128 bytes of `0x039`.
- The role of `0x187` `+0x04` through `+0x13`, and of its other fields after
  `+0x20`.
- Which `0x04d` token slots belong to which synced resource.
- Whether the `0x062` list is exactly the accounts with cloud sync enabled.
- The `0x0f5` bytes from `+0x4A`.
- Behavior after signing out of the Quicken ID or changing its email.
- Where `0x0f0` stores the married answer, and bits `0x10` and `0x80` of its
  `+0x40` flags.
- Which `0x05d` tag holds which answer.
