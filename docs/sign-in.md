# Sign-in records

A data file stores the subscriber's Quicken ID and, separately, the logins
saved for online banking. The same email address can appear in both, so
classify a record by where it is stored, not by its value.

## Quicken ID

The Quicken ID is the sign-in email. A numeric Quicken Cloud user ID
(`qcsUserId`, a decimal number that fits 64 bits) is stored with it.

| Where                                  | Fields                                                                                                                                                                   | Encoding                                          |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------- |
| `KMS/KUN` stream                       | Whole stream                                                                                                                                                             | Email, ASCII, no terminator or length             |
| `KMS/KRBDP` stream                     | `qcsUserId`                                                                                                                                                              | Decimal ASCII inside the stream's header metadata |
| Type `0x05c`, kind-6 slot, 1,024 bytes | `+0x000` email, `+0x101` sign-in flags, `+0x105` `qcsUserId`, `+0x169` second email copy, `+0x26A` u64 last active dataset ID                                            | NUL-padded ASCII, u64 little-endian               |
| Type `0x04d`, kind-6 slot, 4,096 bytes | `+0x020` email, `+0x125` `qcsUserId`, `+0x12D` u64 cloud dataset ID, sync times from `+0x018` and `+0x13C`                                                               | NUL-padded ASCII, u64 little-endian               |
| Type `0x062`, kind-6 slot, 126 bytes   | u32 length at `+0x09`, email at `+0x0D`. u32 count at `+0x2C`, then a list of u16 account IDs (`0x0a3` `+0x04` handles) of accounts with cloud sync enabled (unverified) | Length-prefixed ASCII                             |
| Type `0x039`, kind-6 slot, 204 bytes   | `+0x84` u64 cloud login ID, `+0x8C` 36-character GUID string of that login                                                                                               | ASCII GUID, u64 little-endian                     |

Each kind-6 type has one record per file (unverified). These records are not
in a leaf chain (see [record index](record-index.md)). Older files have only
the `KMS` streams and the first half of `0x05c` (unverified).

### Type `0x04d` fields

|              Offset | Width | Meaning                                                             |
| ------------------: | ----: | ------------------------------------------------------------------- |
|            `+0x000` |     4 | Flags                                                               |
|            `+0x014` |     4 | Earliest date, as a [date](data-types.md)                           |
|            `+0x018` |     8 | Last sync time, Unix seconds                                        |
|            `+0x125` |     8 | `qcsUserId`                                                         |
|            `+0x12D` |     8 | Cloud dataset ID                                                    |
|            `+0x13A` |     2 | Last read configuration version                                     |
|            `+0x13C` |     8 | Sync completed time, Unix milliseconds                              |
| `+0x402 + 0x40 × i` |    16 | Token and count for sync resource *i* (token: server time, Unix ms) |

### Cloud IDs

The cloud dataset ID, the cloud login ID in `0x039`, the last active dataset
ID and the institution login IDs in `0x187` are 64-bit values from one family.
Bits 8–23 take a small set of shared values, so they look like a server field
and not a per-object field. The last active dataset ID in `0x05c` can differ
from the cloud dataset ID in `0x04d`.

## Online-login rows (`0x0f5`)

One 209-byte row per saved institution login.

|  Offset | Width | Meaning                                                                    |
| ------: | ----: | -------------------------------------------------------------------------- |
| `+0x00` |     4 | Row key                                                                    |
| `+0x04` |     4 | [Financial institution ID (BID)](accounts.md#financial-institution-id-bid) |
| `+0x08` |    33 | Login name, NUL-padded                                                     |
| `+0x29` |    33 | Realm name, NUL-padded (unverified width)                                  |
| `+0x4A` |   n/a | Opaque, not documented                                                     |

`.QEL` data-sync tokens (type `0x40F`) of institution and user scope carry
the same BID and login as text. See [container](container.md#data-sync-tokens-type-0x40f).

## Institution login items (`0x187`)

One 2,040-byte item per saved cloud institution login. Many items are
superseded, so a BID can have many items.

|  Offset | Width | Meaning                                                                                           |
| ------: | ----: | ------------------------------------------------------------------------------------------------- |
| `+0x04` |    16 | Changes between saves. Role unknown                                                               |
| `+0x14` |    20 | Cloud sync ID: u16 3, u16 `0x10` (institution login), 8 zero bytes, u64 cloud login ID at `+0x20` |
| `+0x34` |     4 | [BID](accounts.md#financial-institution-id-bid)                                                   |

The cloud login ID is assigned by the server. It does not increase with the
item key.

## Telling them apart

- Quicken ID: the `KMS` streams and types `0x05c`, `0x04d` and `0x062`.
  Types `0x05c` and `0x04d` hold `qcsUserId` beside the email.
- Institution login: `0x0f5` rows and `.QEL` `0x40F` tokens. They carry a BID
  and never `qcsUserId`.
- Neither: a [string pool](strings.md) entry equal to the email is user text,
  such as a payee.

## Profile names (`0x0f0`)

Type `0x0f0` is one 5,312-byte record (key 1) that holds the names entered in
Quicken's profile setup. Each is NUL-padded ASCII, and the fields start
`0x28` bytes apart.

|  Offset | Meaning                           |
| ------: | --------------------------------- |
| `+0x48` | First name                        |
| `+0x70` | Last name                         |
| `+0xC8` | Spouse's first name (unverified)  |
| `+0xF0` | Spouse's last name (unverified)   |

Byte `+0x40` changes when the first investment or credit card account is
created. Its meaning is unknown.

## Files without a Quicken ID

A file in which the `0x05c` and `0x04d` email and ID fields are all zero
opens without errors and passes Quicken's Validate. Quicken does not fill them
in when it opens the file, and it clears the `0x04d` flags at `+0x000` on the
first save.

## Open questions

See [open questions](open-questions.md#sign-in-records).
