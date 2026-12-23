# Record index

This page describes how records are stored on `.QDF` pages and how to locate
them. Page framing and the page header are in
[container](container.md#paged-datastore-qdf). Integers are little-endian.

## Page kinds

| Kind | Contents                                                                            |
| ---: | ----------------------------------------------------------------------------------- |
|    1 | The free-page list: `u32` page numbers (entry width 4), empty in every file seen    |
|    3 | The type directory (see [below](#type-directory-kind-3))                            |
|    4 | Free space in kind-6 pages, or a table (width 8 at `+0x10`, `u16` count at `+0x14`) |
|    5 | Blob directory: one kind-6 blob pointer per type                                    |
|    6 | Blobs (for example, color-scheme names) and the `0x010` ID allocator                |
|    7 | Free-slot lists                                                                     |
|    8 | Index leaves                                                                        |
|    9 | Slot pages, which hold the records                                                  |

The kind-1 chain is not listed in the type directory. Its length and head page
are stored in the page-0 payload at `+0x60` and `+0x64`, and the type
directory's own pair is at `+0x68` and `+0x6C`. Files seen hold one empty
kind-1 page, so the pair is `(1, 1)`.

## Slots

On slot pages (flags 0, kind not 7 or 8) the area from payload `+0x10` is a
chain of slots:

|  Offset | Width | Meaning                               |
| ------: | ----: | ------------------------------------- |
| `+0x00` |     2 | Tag                                   |
| `+0x02` |     2 | Body length                           |
| `+0x04` |     4 | Link to a continuation slot; 0 = none |
| `+0x08` |   n/a | Body, padded to 8-byte alignment      |

- A zero tag ends the chain.
- Tag `0xFFFF` marks a free slot.
- Tag `0x8000 | T` holds a record of type `T`. Type `0x0f7` is tag `0x80F7`.

The leaf entry's `length` is the stored length of the record. For a record in
one slot, the slot's body length equals it. A record larger than one slot (for
example type `0x09d`) continues at the slot its link points to, until `length`
bytes are read. The leaf length and slot length agreed on every record in every
file seen.

The stored length can differ from the type's item size in the
[directory](directory.md):

- **Equal:** most types. Examples are `0x0f7` (211 bytes), `0x0f8` (360),
  `0x125` (44), `0x096` (50), `0x0a3` and `0x080`. Trailing zeros are stored.
- **Shorter:** some types are stored shorter than their item size, such as
  `0x067` (26 to 158 of 282 bytes), `0x05b` (14 of 18), `0x05d`, `0x09d`,
  `0x0ac`, `0x0c6` and `0x0cd`.
  List-valued types store only the entries they hold, such as `0x0b3`
  (`8 + 77 × lines` bytes, see [split lines](transactions.md#split-lines-0x0b3))
  and `0x0f9`.
- **Longer:** for variable-length types the item size is only a base or
  minimum. Records of `0x113` (note text), `0x120`, `0x14b`, `0x0e9`, `0x0eb`,
  `0x0ef`, `0x0f3`, `0x0f4`, `0x069` and `0x097` were seen longer than their
  item size.

A reader takes `length` bytes, following links, and pads a shorter record with
zeros up to the item size. It never cuts a record down to the item size. A
writer should store the types it adds at full size.
[Saved reports](saved-reports.md#storage) (`0x120`) keep their trailing zeros,
stored up to their own full size.

## Record pointers

A pointer is a `u32`:

```text
pointer = page | (slot_offset - 16) << 20
```

The low 20 bits are the page index. The high 12 bits are the slot header's
offset in the payload, minus 16.

No pointer names page 0. Page 0 holds the file's control fields, such as the
page count at `+0x18`, and no slots. In every file seen, no leaf, free-list or
blob entry points to it.

## Index leaves (kind 8)

Each record type has one chain of leaves. There is no interior level.

|  Offset | Width | Meaning                                |
| ------: | ----: | -------------------------------------- |
| `+0x00` |     4 | Physical page index                    |
| `+0x04` |     2 | Page kind, `8`                         |
| `+0x06` |     2 | Flags: `1` on the chain head, else `0` |
| `+0x08` |     4 | Next leaf in the chain; `0` ends it    |
| `+0x0C` |     4 | Zero                                   |
| `+0x10` |     4 | Entry width: 12, 14 or 8               |
| `+0x14` |     2 | Entry count                            |
| `+0x16` |   n/a | Entries, packed at the entry width     |

Entry forms:

| Width | Fields                                             |
| ----: | -------------------------------------------------- |
|    12 | `u32 pointer`, `u32 length`, `u32 id`              |
|    14 | `u32 pointer`, `u32 length`, `u32 id`, `u16 seq`   |
|     8 | `u32 pointer`, `u32 id` (unverified, not observed) |

- `id` is the record ID. `length` is the record length, used to follow
  multi-slot records.
- The leaf does not store the record type. The tag of the slot the pointer
  reaches does.
- Entries ascend by `(id, seq)` along a chain.
- Variable-length types such as `0x120` use 12-byte entries, and `length` is
  the full record size.
- 14-byte entries occur on associated record types (`0x0b3`, `0x128`, `0x0cd`,
  `0x10a`, `0x0e7`, `0x0f9`, `0x100`, `0x101`). `seq` 0 is the current record.
  - The `0x0f9` associated record uses `seq` ≥ 1 to continue an investment lot
    list. See [investment lots](investment-lots.md).
  - The `0x0b3` and `0x10a` associated records use `seq` ≥ 1 to continue a
    split list. Sequence 0 holds lines 1 to 10, and each later sequence holds
    the next lines. The sequence also appears in the record body at `+0x04`.
  - The `0x128` records use `seq` 1 for the splits that continue in `0x0b3`.
    Past its 8-byte header, a `0x128` record is all zero.
  - The meaning of sequences on `0x0cd`
    ([web pages](accounts.md#web-pages-0x0cd)) is unknown.

To find a type's chain, look at kind-8 heads (flags `1`) and check the slot
tag reached by an entry. Once the tag identifies the type, follow the next
leaf at payload offset `+0x08` until it is zero.

### Worked example: index entry to register row

All bytes and IDs in this example are invented. Offsets are hexadecimal.

1. **Read the index entry.** In this kind-8 head, the entry width is 12 bytes.
   The first entry starts at payload offset `+0x16`.

   | Offset from entry start | Bytes         | Value                   |
   | ----------------------- | ------------- | ----------------------- |
   | `+0x00`                 | `03 00 80 02` | Pointer `0x02800003`    |
   | `+0x04`                 | `d3 00 00 00` | Record length 211 bytes |
   | `+0x08`                 | `29 23 00 00` | Record ID 9001          |

2. **Find the slot header.** The pointer's low 20 bits give page 3. Add
   `0x10` to the high 12 bits (`0x28`) to get payload offset `+0x38`.
   Page 3 starts at `3 × 0x1010 = 0x3030` within the `.QDF` stream.
   Its payload starts `0x20` bytes into the page. Only page 0 has its payload
   at `0x280`, and no pointer names page 0.
   The slot header is therefore at stream offset
   `0x3030 + 0x20 + 0x38 = 0x3088`.

3. **Identify the record type.** The tag bytes `f7 80` at the start of the
   slot header give `0x80F7`. Clearing the high bit gives type `0x0f7`,
   so this is the register chain. The eight-byte slot header ends where the
   [register body](transactions.md#register-row-0x0f7) starts, at stream
   offset `0x3090`.

4. **Read and resolve the fields.** The offsets below are relative to the
   register body's start.

   | Offset from body start | Bytes         | Value                   |
   | ---------------------- | ------------- | ----------------------- |
   | `+0x00`                | `29 23 00 00` | Register reference 9001 |
   | `+0x04`                | `2a 23`       | Account handle 9002     |
   | `+0x63`                | `11 00 00 00` | Payee string ID 17      |

   Match account handle 9002 to the four-byte catalog handle at `+0x00` in
   a [type-`0x080` account entry](accounts.md#joining-the-records). In the
   [type-`0x000` string pool](strings.md#records), use leaf record ID 17
   to find the payee record. Its text begins at offset `+0x0A` from that
   string record's body and could contain `Example Stationery`.

## Allocation pages (kinds 3, 4, 5, 7)

These pages share the leaf header layout: flags at `+0x06`, next at `+0x08`,
width 8 at `+0x10` and a `u16` count at `+0x14`. Entries start at `+0x16`,
8 bytes each, so entry i of a page is at `+0x16 + 8 × i`. A full page holds
507 entries. These pages map space, not record IDs.

- **Kind 7:** `(pointer, bytes)` entries pointing at free (`0xFFFF`) slots.
  A free slot's length field counts only the space after its 8-byte header,
  and the entry's byte count equals that length. A free run therefore ends at
  the slot's offset + 8 + length. A free slot that starts at `+0x10` and
  covers the rest of a page has length 4,056.
- **Kind 4:** free space in kind-6 pages.
- **Kind 5:** blob directory. The entry for type t is at `+0x16 + 8*t`: a `u32`
  slot pointer and a `u32` total length. A zero pointer means none. The slot
  it points to is tagged with type t. This is how per-file blobs such as the
  [file header](#file-header-0x001) are found. Some types with a blob also have
  ordinary indexed records.
- **Kind 3:** the [type directory](#type-directory-kind-3).

### Type directory (kind 3)

The kind-3 pages form one chain: an array of `(u32 chain length, u32 head
page)` entries, 507 per page, which locates every chain in the file. Entry n
is on page `n ÷ 507` of the chain (counting from 0, integer division), at
payload offset `+0x16 + 8 × (n mod 507)`. Every file seen has two kind-3
pages, both with count 507, so the array has 1,014 entries. The head page has
flags 3 and the second page flags 2. Flag 2 marks an array in which every
position is an entry, empty or not.

For example, the leaf chain of type `0x0f7` is entry `4 + 2 × 0xF7 = 498`, on
the first page at `+0x16 + 8 × 498 = +0xFA6`. The leaf chain of type `0x113`
is entry 554, which is entry 47 of the second page, at `+0x18E`.

|    Entry | Chain                                 |
| -------: | ------------------------------------- |
|        0 | Unused, `(0, 0)` in every file seen   |
|        1 | Kind-4 chain (blob free space)        |
|        2 | Kind-5 blob directory                 |
| `3 + 2t` | Kind-7 free list of record type `t`   |
| `4 + 2t` | Kind-8 leaf chain of record type `t`  |

The chain length is the number of pages in that chain. Pages added to a chain
later can sit anywhere in the stream, so only this directory finds them.

Entry 0 is not the free-page list. That list is the kind-1 chain described
above. A page joins it only when an allocation fails part way. Deleting a
record, a leaf, a split line or a type never frees a page, so the list is empty
in a normal file. A file rebuilt by file validation also starts with an empty
list. A new page is taken from the list first, and otherwise the
page count in page 0 grows by one.

A reader can walk each type's chain from the type directory or scan every
kind-8 page. Both give the same set in every file seen, because a delete leaves
an empty leaf in its chain. If the free-page list is ever not empty, use the
chain walk, since a freed page keeps its old kind and contents.

### Growing chains

- Leaf pages hold at most `4,058 / entry width` entries: 338 at width 12 and
  289 at width 14. Leaves are linked through `+0x08`, and keys ascend along the
  chain. Empty leaves can stay in a chain.
- A key above every existing key goes at the end of the last non-empty leaf.
  When that leaf is full, a new leaf page is appended to the chain.
- An insert into a full leaf in the middle splits it. A new page is linked
  after the full leaf, which keeps half its capacity and passes the rest to the
  new page.
- A new free run is listed on the first free-list page with room. A new
  kind-7 page is appended only when every page in the chain is full.
- A slot is taken from the first free run, in chain order, that is large
  enough. An exact fit removes the run's entry.
- New pages are numbered by the page count, which is then raised. Each new
  page raises its chain's length in the type directory.

### Next keys

The kind-6 blob of type `0x00d`, found through the kind-5 directory, holds a
`u32` next key for each record type at blob `+0x02 + 4*t`. The key is one more
than the highest key in use. A new record of type t takes that key, and the
value is incremented.

### Adding a record

A record added in existing free space follows this pattern:

1. Take and increment the type's next key.
2. Take `8 + round8(length)` bytes from the front of a free run listed on a
   kind-7 page, where `round8` rounds up to a multiple of 8. A new `0xFFFF`
   header covers the remainder. Its length field is the old length minus
   `8 + round8(length)`.
3. Advance that kind-7 entry's pointer and reduce its byte count by the same
   amount.
4. Add `(pointer, length, key, 0)` to the type's leaf in key order and
   increment the leaf's count.

A freed slot of exactly the record's size can be reused instead. Its
`0xFFFF` header is overwritten and its kind-7 entry removed.

### Adding a page

When no free run is large enough, a page can be appended to the end of the
`.QDF` stream. The free-page list is empty in every file seen, so a writer can
append without consulting it. A writer should refuse a file whose free-page
list is not empty.

- The page is an ordinary kind-9 slot page: its index at `+0x00`, kind 9,
  flags 0.
- Its first slot at `+0x10` holds the record. One `0xFFFF` free slot follows,
  covering the rest of the payload.
- That free slot is appended to the type's kind-7 list, and the page count in
  page 0 (`+0x18`) is raised by one.
- No other allocation structure changes.
- In the compound file, the `.QDF` stream grows by one 4,112-byte page,
  extending its sector chain in the FAT.

### Deleting a record

Deleting a record frees its slot:

1. Remove its entry from the type's leaf. Later entries move down one place,
   the vacated tail is zeroed and the leaf count drops by one. An emptied leaf
   stays in its chain.
2. Turn the slot into a free slot: header `0xFFFF`, length the body length
   rounded up to 8, link 0, body zeroed.
3. Append `(pointer, length)` to the type's kind-7 list, on the first page
   with room.

Free slots next to each other are not merged. A later record of exactly that
rounded size can reuse the slot (see [adding a record](#adding-a-record)).

## Link and ID records

In these records, a 48-bit value is a `u32` followed by a `u16` high word. Its
unit is milliseconds since 1970-01-01 UTC.

### Identity links (`0x096`, 50 bytes)

|  Offset | Width | Meaning                                                                            |
| ------: | ----: | ---------------------------------------------------------------------------------- |
| `+0x00` |     4 | Own record key                                                                     |
| `+0x04` |     4 | Key of the target record                                                           |
| `+0x08` |     2 | Target record type, such as `0x0f7`, `0x106`, `0x0a3`, `0x080`, `0x0f2` or `0x146` |
| `+0x0A` |     6 | Modification stamp, 48-bit                                                         |
| `+0x10` |    18 | Zero                                                                               |
| `+0x22` |     6 | Identity group ID, 48-bit                                                          |
| `+0x28` |     2 | Zero                                                                               |
| `+0x2A` |     6 | Identity group ID again, equal to `+0x22`                                          |
| `+0x30` |     2 | Zero                                                                               |

Links with the same group ID belong together. The group ID is the time the
linked record was saved, in whole seconds, so its millisecond part is always
000. It is not drawn from `0x010`. Records saved in the same second share a
group. The two sides of a typed transfer usually do, but they can be saved a
second apart. Related rows need not share a group. A split and its
counterpart rows, for example, can be in groups a few seconds apart.

Memorized and scheduled links share the group of their register row on
purpose. For example, a schedule's link shares a group with the `0x0f7` link
of a register transaction entered from that schedule.

A stamp at `+0x0A` on a newly saved record is at or above its group ID. Older
records can hold stamps below their group. `0x010` `+0x00` holds the
highest stamp in the file. Stamps are not always consecutive, because other
records draw from `0x010` too. The next stamp is probably the larger of the
last stamp plus 1 and the current time (unverified).

### ID allocator (`0x010`, 16 bytes)

One record on a kind-6 page, not in any leaf chain.

|  Offset | Width | Meaning                                                              |
| ------: | ----: | -------------------------------------------------------------------- |
| `+0x00` |     6 | Last-issued ID, 48-bit. Equals the highest `0x096` stamp in the file |
| `+0x08` |     4 | Unknown                                                              |
| `+0x0C` |     4 | Zero                                                                 |

### File header (`0x001`)

One record on a kind-6 page, not in any leaf chain. It is found through kind-5
directory entry 1. Its body holds the
[investment-type table](securities.md#investment-type-table) at `+0x36`.
From `+0x18` the header holds one u16 per account handle group: the next
free handle ordinal of group g (the handle's high byte) at `+0x18 + 2g`. For
example, a file with banking handles 1 and 2 and one card `0x300` has 3 at
`+0x18` and 1 at `+0x1E`. Quicken's Validate reports a stale slot as "fixed
some database header records". At `+0x25A` the header holds a u16 (3 in
every file seen), then the data file's full path without its extension,
NUL-terminated ASCII, in a field that ends at `+0x35C`. Quicken rewrites the
path with the file's current location whenever it saves the file. Other header
fields are unknown.

### Type-0 header blob

The type-0 blob is 26 bytes long and is found through the kind-5 directory
entry for type 0. It is not a string-pool record.

|  Offset | Width | Meaning                                                      |
| ------: | ----: | ------------------------------------------------------------ |
| `+0x00` |     4 | `0x00002FDC`, meaning unknown                                |
| `+0x04` |     4 | Data version, `0x01600001` in files seen                     |
| `+0x08` |     4 | Second version word, 1                                       |
| `+0x0C` |     4 | 1, meaning unknown                                           |
| `+0x10` |    10 | Zero                                                         |

Quicken refuses a file whose data version is 0 or above `0x01600001`. Files
seen with build 27.1.69.53 carry exactly that value.

Data versions below `0x00080001` are accepted as they are. Any other data
version must be one of the values below, paired with the second version word
shown, or Quicken refuses the file.

| Data version                                    | Second word | Release                 |
| ----------------------------------------------- | ----------: | ----------------------- |
| `0x00080001`                                    |      `0x11` | Before 2006             |
| `0x00080002`                                    |           2 | Before 2006             |
| `0x00080003`, `0x00080005`                      |           1 | Before 2006             |
| `0x00080004`                                    |           3 | Before 2006             |
| `0x00090001`                                    |       `0xF` | Before 2006             |
| `0x00090002`                                    |           1 | Before 2006             |
| `0x00090003`                                    |           2 | Before 2006             |
| `0x000A0001`                                    |           9 | Before 2006             |
| `0x000B0001`                                    |           8 | Before 2006             |
| `0x000C0001`                                    |           2 | 2006                    |
| `0x00D00001`                                    |           2 | 2007                    |
| `0x00E00001` to `0x01600001`, step `0x00100000` |           1 | 2008 to 2016 (inferred) |

The release years for `0x00E00001` and later are inferred by counting one value
per yearly release: 2010 is `0x01000001` and 2016 is `0x01600001`. Later
releases are reported to keep `0x01600001`. To make a file acceptable to an
older release, a tool must set both words to a pair from this table.

### Index digest (`0x0fa`, 56 bytes)

This record holds the digest that validates the
[`.IDX` cache](container.md#cache-digest). Quicken writes it whenever it saves
the index, so a saved file normally has one. Quicken removes it while it
checks the cache as the file opens, so it is absent only while a file is open.
A file with no digest, or a zero one, is also valid. Quicken then rebuilds
`.IDX` from the register rows.

|  Offset | Width | Meaning                                                                   |
| ------: | ----: | ------------------------------------------------------------------------- |
| `+0x00` |     4 | Own record ID                                                             |
| `+0x04` |     4 | Indexed record type, `0x0f7` for the register index (`.IDX`)              |
| `+0x08` |    16 | MD5 of the index sections (see [cache digest](container.md#cache-digest)) |
| `+0x18` |    32 | Zero                                                                      |

### Record ID remap (`0x0a2`, 14 bytes)

Written when Validate gives a record a new ID, so that references to the old
ID can be resolved. Status: **confirmed**.

|  Offset | Width | Meaning           |
| ------: | ----: | ----------------- |
| `+0x00` |     4 | Own record ID     |
| `+0x04` |     2 | Record type       |
| `+0x06` |     4 | Old record ID     |
| `+0x0A` |     4 | New record ID     |

Files seen hold remaps of type `0x0f1` records whose new IDs are `0x106`
family keys.

### File version history (`0x14a`, 64 bytes)

One record per day on which Quicken opened the file with a different data
version or edition than the file had. The date is a secondary key, and records
ascend by date. Status: **confirmed**.

|  Offset | Width | Meaning                                     |
| ------: | ----: | ------------------------------------------- |
| `+0x00` |     4 | Own record ID                               |
| `+0x04` |     4 | Date of the change, a [date](data-types.md) |
| `+0x08` |     2 | Earlier major data version                  |
| `+0x0A` |     2 | Earlier edition code                        |
| `+0x0C` |     2 | New major data version, 14 in files seen    |
| `+0x0E` |     2 | New edition code                            |
| `+0x10` |    48 | Zero                                        |

A second change on the same day updates `+0x0C` and `+0x0E` of that day's
record. The minor data version is not stored, so a minor upgrade leaves a
record with equal major versions and editions. The names of the edition codes
are not known.

## Type table

Each type has an item size, a parent type and its own leaf chain.

- The records of an associated record type carry the record ID of their parent
  record. For example, the ID of a `0x113` record, which is also its `+0x00`
  field, is the ref of its `0x0f7` record.
- There is at most one current (`seq` 0) associated record per parent record.
- Sizes and parents per type are in [directory](directory.md). Tag fields in
  type `0x07f` are listed in [tags](tags.md).

| Parent  | Associated record types                                                        |
| ------- | ------------------------------------------------------------------------------ |
| `0x0f7` | `0x0b1`–`0x0b6`, `0x0f8`, `0x0f9`, `0x113`, `0x123`, `0x127`, `0x128`, `0x14e` |
| `0x134` | `0x135`–`0x13b`, `0x150`                                                       |
| `0x0a3` | `0x0a4`–`0x0ae`, `0x0cd`, `0x0e5`, `0x0e7`, `0x147`, `0x148`                   |
| `0x106` | `0x079`, `0x0f1`, `0x107`–`0x10f`, `0x12c`, `0x12e`                            |
| `0x0fc` | `0x0c2`, `0x0fd`–`0x105`, `0x121`, `0x12b`, `0x12d`, `0x158`, `0x175`          |
| `0x0f2` | `0x0f3`                                                                        |
| `0x0b7` | `0x0b8`–`0x0be`, `0x14f`                                                       |
| `0x0c6` | `0x0ee`                                                                        |

### Family counterparts

The register, unaccepted, `0x134`, schedule and memorized families are built
from the same parts. Types in one row have the same item size and the same
position in their family. Sizes and membership are **confirmed**. That the
types in a row play the same role is **probable**.

| `0x0f7` | `0x0b7` | `0x134` | `0x0fc` | `0x106` | Item size | Role                            |
| ------- | ------- | ------- | ------- | ------- | --------: | ------------------------------- |
| `0x0f7` | `0x0b7` | `0x134` | `0x0fc` | `0x106` |       211 | Row                             |
| `0x0f8` | `0x0b8` | `0x135` | `0x0fd` | `0x107` |       360 | Companion body                  |
| `0x0b1` | `0x0b9` | `0x136` | `0x0fe` | `0x108` |        78 | Business extension              |
| `0x0b2` | `0x0ba` | `0x137` | `0x0ff` | `0x109` |        16 | Sync or source tag              |
| `0x0b3` | `0x0bb` | `0x138` | `0x100` | `0x10a` |       778 | Split lines                     |
| `0x0b4` | `0x0bc` | `0x139` | `0x101` | `0x10b` |       308 | Split-line business extension   |
| `0x0b5` | `0x0bd` | `0x13a` | `0x102` | `0x10c` |       188 | Payment                         |
| `0x0b6` | `0x0be` | `0x13b` | `0x103` | `0x10d` |       110 | Finance charge                  |
| `0x0f9` |         |         | `0x104` | `0x10e` |       248 | Investment lots                 |
| `0x128` |         |         | `0x12b` | `0x12c` |     2,546 | Split miscellaneous information |
| `0x127` |         |         | `0x12d` | `0x12e` |       256 | Register associated record      |
| `0x14e` | `0x14f` | `0x150` |         |         |           | Attachment list                 |

`0x105` (280 bytes) and `0x10f` (190 bytes) have no register counterpart.
`0x0fe` and `0x101` hold data carried over from an older format, see
[converted schedules](scheduled-transactions.md#converted-schedules-0x0fe-0x101).

Sizes and parents were observed with build 27.1.69.53. Whether they differ
in other builds is unverified.

## Open questions

See [open questions](open-questions.md#record-index).
