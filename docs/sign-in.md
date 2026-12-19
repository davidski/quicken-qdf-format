# Sign-in records

A data file stores the subscriber's Quicken ID, and separately the logins
saved for online banking. The same email address can appear in both, so
records are classified by where they sit, not by value.

## Quicken ID

The Quicken ID is the sign-in email. A numeric Quicken Cloud user ID
(`qcsUserId`, a decimal number that fits 64 bits) is stored with it.

| Where                                  | Field                                                                                        | Encoding                                          |
| -------------------------------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| `KMS/KUN` stream                       | Whole stream                                                                                 | Email, ASCII, no terminator or length             |
| `KMS/KRBDP` stream                     | `qcsUserId`                                                                                  | Decimal ASCII inside the stream's header metadata |
| Type `0x05c`, kind-6 slot, 1,024 bytes | `+0x000` email; `+0x105` `qcsUserId`; `+0x169` second email copy                             | NUL-padded ASCII                                  |
| Type `0x04d`, kind-6 slot, 4,056 bytes | `+0x020` email; `+0x125` `qcsUserId`; 48-bit millisecond timestamps from `+0x13C`            | NUL-padded ASCII; u64 little-endian               |
| Type `0x062`, kind-6 slot, 126 bytes   | u32 length at `+0x09`, email at `+0x0D`; u32 count at `+0x2C`, then a list of u16 item types | Length-prefixed ASCII                             |

Each kind-6 type has one record per file (unverified). These records are not
in a leaf chain (see [record index](record-index.md)). Older files have only
the `KMS` streams and the first half of `0x05c` (unverified).

## Online-login rows (`0x0f5`)

One 209-byte row per saved institution login.

|  Offset | Width | Meaning                                                                    |
| ------: | ----: | -------------------------------------------------------------------------- |
| `+0x00` |     4 | Row key                                                                    |
| `+0x04` |     4 | [Financial institution ID (BID)](accounts.md#financial-institution-id-bid) |
| `+0x08` |    33 | Login name, NUL-padded                                                     |
| `+0x29` |    33 | Realm name, NUL-padded (unverified width)                                  |
| `+0x4A` |   n/a | Opaque; not documented                                                     |

`.QEL` holds the same BID and login pairs as text, in the form `040F` + BID +
login.

## Telling them apart

- Quicken ID: the `KMS` streams and types `0x05c`, `0x04d` and `0x062`.
  Types `0x05c` and `0x04d` hold `qcsUserId` beside the email.
- Institution login: `0x0f5` rows and `.QEL` entries. They carry a BID and
  never `qcsUserId`.
- Neither: a [string pool](strings.md) entry equal to the email is user text,
  such as a payee.

See [open questions](open-questions.md#sign-in-records).
