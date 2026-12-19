# Data types

Encodings shared by the record pages. A page that deviates says so.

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
  means negative. [Lot entries](investment-lots.md) were only seen positive.

## Handles and string IDs

A handle names a record in a catalog type and is matched against that
type's `+0x00` field. Widths differ: some records carry an account handle as
`u16` and the catalog stores it as `u32` (see
[accounts](accounts.md#joining-the-records)). A string ID is not a handle.
Resolve it through the string pool.
