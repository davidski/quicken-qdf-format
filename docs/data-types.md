# Data types

These are the encodings shared by the record pages. A page that uses a
different encoding says so.

| Type        | Width | Encoding                                                                                       |
| ----------- | ----: | ---------------------------------------------------------------------------------------------- |
| `u8`–`u64`  |   1–8 | Unsigned integer, little-endian                                                                |
| `i64` cents |     8 | Signed amount in cents, little-endian                                                          |
| Date        |     4 | Day `u8`, month `u8`, year − 1900 `u16`                                                        |
| share64     |     8 | Share quantity; see [share64](#share64)                                                        |
| Text        |   n/a | Windows-1252, NUL-terminated                                                                   |
| String ID   |     4 | `u32` ID of a [string pool](strings.md) record; `0xFFFFFFFF` means no string                   |
| Handle      |  2, 4 | Catalog handle that joins records, for example an account's `0x080` `+0x00`                    |
| Pointer     |     4 | Page index and slot offset; see [record pointers](record-index.md#record-pointers)             |

## share64

- Bit 63 is always set.
- Bits 62–32 hold the fraction in units of 10⁻⁸.
- Bits 30–0 hold the whole part.
- Bit 31 is the sign in [register rows](transactions.md#shares-share64): set
  means negative. [Lot entries](investment-lots.md) have been seen only with
  positive values.

## Handles and string IDs

A catalog is a record type whose entries other records refer to by handle.
Type `0x080` has one entry for each account and category, with its name and
family (0–1 for [categories](categories.md#category-type), 3–8 for
[accounts](accounts.md#account-families-and-subtypes)). Type `0x07f` holds
tags. "The catalog" on its own means `0x080`.

To resolve a handle, match it against the `+0x00` field of its catalog type.
The widths can differ: some records carry an
account handle as a `u16`, while the catalog stores it as a `u32` (see
[accounts](accounts.md#joining-the-records)).

A string ID is not a handle. Resolve it through the [string pool](strings.md).
