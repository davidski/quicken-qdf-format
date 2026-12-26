# Envelope encryption

The `.QDF` page stream uses envelope encryption: a per-file 32-byte data key encrypts the pages, and
that data key is itself encrypted (wrapped) and stored in the file at page 0. The wrapping key comes
from a 20-byte *primitive*: for a password-protected file the primitive is derived from the
password; for a file with no user password it is a fixed constant.

Integers are little-endian.

## Container

A `.QDF` data file on disk is a Microsoft Compound File (OLE/CFB); the paged store is its `.QDF`
stream (see [container](container.md)). Extract that stream first. The steps below operate on it.

Each page is `0x1010` (4112) bytes. Page 0's payload starts at `0x280`; every other page's payload
starts at `0x20`. Offsets below are from the start of page 0 unless noted.

## Page 0 header

| Offset   | Width | Meaning                                                   |
| -------- | ----: | --------------------------------------------------------- |
| `+0x08`  |   256 | Unidentified block, derived from the data key (see below) |
| `+0x108` |    40 | Wrapped data key: the 32-byte data key, RC2-CBC encrypted |

The 256-byte block at `+0x08` is deterministic from the data key (identical across saves that share
a key, different when the key differs) and is `0x100` bytes long. Its contents are not identified.
One possibility is a key-recovery backdoor: it is exactly the size of a 2048-bit RSA block, and RSA
public keys are embedded in the application, so the block may be the data key wrapped to such a key.
This is unconfirmed — the wrap could not be reproduced and the block was not tied to a specific key.

## The 20-byte primitive

The primitive is split into an 8-byte password and a 12-byte salt that feed the unwrap below.

**File with no user password.** The primitive is a fixed constant (not stored in the data file):

```text
primitive = 9bb8a0dade82e25e ac5ffb148eab7f4c9fbd4c30   (20 bytes)
```

**User-defined-password-protected file.** The primitive is computed from the password:

```text
h = SHA1(password)              password as ASCII bytes, no NUL terminator -> 20-byte digest
h[0..9] = 00                    zero the first 10 bytes (a zero salt); keep h[10..19]
repeat 1272 times: h = SHA1(h)  iterate SHA-1 over the whole 20-byte value
primitive = h                   20 bytes
```

No per-file salt is stored; the password is the only per-file input. The no-password constant is the
precomputed equivalent of this step, so both cases join at the unwrap below.

## Unwrapping the data key

```text
PWD  = primitive[0:8]                    (8 bytes)
SALT = primitive[8:20]                   (12 bytes)
DK   = MD5^1000(SALT || PWD)             iterate MD5 1000 times; input to the 1st MD5 is SALT||PWD,
                                         output of the 1000th MD5 is DK (16 bytes)
RC2 key = DK[0:8]   RC2 IV = DK[8:16]

data key (32 bytes) = RC2-CBC-decrypt(RC2 key, RC2 IV, page0[0x108 : 0x108+40])
                      then strip PKCS#5 padding (the last 8 bytes are 0x08)
```

RC2 runs in CBC mode with an **80-bit effective key length** (the RC2 "effective key bits"
parameter = 80, with the 8-byte key above). RC2 is used only for this key wrap, never for the pages.

## Page body cipher

Each page's body is AES-256-CBC. For every page:

1. **Descramble** (all pages *except* page 0). For `o` in `14, 12, 10, 8, 6, 4, 2, 0` (in that
   order): let `j = u32_le(page, o) mod 0xFDF`, then `page[0x30 + j] ^= page[0x31 + j]`.
2. **material** = the first `0x20` (32) bytes of the (descrambled) page.
3. **Per-page key.** Start from the 32-byte data key and transform it in place:
   ```text
   mk = data_key                          # 32 bytes, mutable copy
   for i in 0..31:  mk[i] = mk[i] XOR i    # XOR each byte with its index
   for j in 0..7:                          # four 8-byte lanes, each offset by material[0:8]
       mk[j]      = mk[j]      XOR  material[j]
       mk[j + 8]  = mk[j + 8]  XOR ((material[j] + 1) mod 256)
       mk[j + 16] = mk[j + 16] XOR ((material[j] + 2) mod 256)
       mk[j + 24] = mk[j + 24] XOR ((material[j] + 3) mod 256)
   ```
   The index XOR is applied first, then the lane XOR. Each `+1/+2/+3` is a per-byte add modulo 256.
4. **Decrypt.** `body = AES-256-CBC-decrypt(key = mk, iv = material[0:16], ciphertext)` where the
   ciphertext is `page[0x20 : 0x20 + 0xFF0]` (4080 bytes). The decrypted page is
   `material (32 bytes) || body (4080 bytes)`.

Page 0 differs only in geometry and skips the descramble: its first `0x260` bytes are the cleartext
header, its `material` is the 32 bytes at `0x260`, and its ciphertext is the `0xD90` bytes at
`0x280`. The descramble in step 1 is not applied; the key-mix and AES-CBC steps are the same.

