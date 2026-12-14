# Investment lots

Quicken stores explicit sell-to-lot matches when a sale uses specific
identification. It does not store a separate table of open lots, remaining
shares, or per-lot cost basis; those are based on the acquisition transactions
and are calculated as needed.

## Lot assignments (`0x0f9`)

Type `0x0f9` is a 248-byte sidecar of the acquisition transaction in `0x0f7`.
Its key is the acquisition register reference and a sequence number. A
`0x0f7` acquisition record has lot assignments when the `u32` at `+95` has bit
`0x10000` set.

| Offset | Width | Meaning |
| --- | --- | --- |
| `+0` | `u32` | Acquisition register reference (`0x0f7` reference) |
| `+4` | `u16` | Sequence number; `0` is the first record |
| `+6` | `u16` | Number of entries, from 0 to 10 |
| `+8` | 10 × 24 bytes | Lot-close entries |

Sequence numbers `1` and higher continue the acquisition's list when it has
more than 10 closes. Each entry has this layout:

| Entry offset | Width | Meaning |
| --- | --- | --- |
| `+0` | 4 bytes | Closing date: day `u8`, month `u8`, year `u16` relative to 1900 |
| `+4` | `u32` | Closing register reference (`Sold`, `SoldX`, or `Removed`) |
| `+8` | `u64` | Shares closed, in the acquisition lot's terms |
| `+16` | `u64` | The same shares in the closing transaction's terms |

The share values use the share64 encoding: bit 63 is set, bits 62–32 hold the
fraction scaled by 10⁸, and bits 31–0 hold whole shares. Bit 31 is the sign
bit in register rows ([transactions](transactions.md#shares-share64)); lot
entries were only seen with positive values. The two share fields
can differ when a stock split occurs between acquisition and close.

## Average cost

Byte `0xB4`, bit 5 of a `0x0f2` [security](securities.md) record appears to indicate that the
security uses average cost. This interpretation is probable, not confirmed.
The setting is per security.

Stored `0x0f9` entries describe explicit lot choices. Other closing
transactions have no persisted lot assignment; their lot treatment is not
represented by this sidecar.
