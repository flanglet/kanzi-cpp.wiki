# Kanzi Bitstream Format Specification

This document specifies the container bitstream format for the Kanzi lossless data compressor. It covers the current public bitstream format (**Version 7**), documents historical differences (**Version 6** and earlier) in [Appendix A](#appendix-a-bitstream-version-history), and marks upcoming **Version 8 (unreleased)** registry additions explicitly.

> [!NOTE]
> This specification defines the container framing, headers, checksums, and codec/transform dispatch interface. Internal payload formats of individual transforms and entropy codecs are out of scope and belong in separate per-codec specifications.

---

## 1. Introduction & Conventions

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** in this document are to be interpreted as described in RFC 2119.

A Kanzi bitstream is an ordered sequence of bits interpreted sequentially from start to end:

- **Bit ordering:** Bits are packed **MSB-first** within each byte. The first bit written occupies bit 7 (`0x80`) of byte 0; the eighth bit written occupies bit 0 (`0x01`) of byte 0.

- **Integer representation:** Unless explicitly stated otherwise, all multi-bit and multi-byte numeric fields are **unsigned** and stored in **Big-Endian** (most-significant bit / byte first) order.

- **Bit-level block framing:** While the Global Header is always byte-aligned (20, 22, 24, or 26 bytes), individual blocks are **bit-packed** on the outer stream. A block's outer framing and payload are NOT required to end on a byte boundary; the next block header (or End of Stream marker) begins immediately at the next bit offset.

- **End-of-stream byte padding:** When the final stream terminates mid-byte after the End of Stream marker, the encoder pads the remaining `1..7` least-significant bits of the final byte with `0` bits.

- **Checksum arithmetic:** All 32-bit checksum operations (`+`, `*`, `^`, `~`, shifts) are **unsigned 32-bit modular arithmetic** ($\bmod\; 2^{32}$). `~x` denotes bitwise NOT (`x ^ 0xFFFFFFFF`).

### 1.3 Stream Structure

A Kanzi bitstream consists of three parts in strict forward order:

```text
+-----------------------+-------------------+-----+-------------------+-------------+----------+
| Global Header         | Block 0           | ... | Block N-1         | EOS Marker  | Zero Pad |
| (standard mode only)  | (0 or more blocks)|     |                   | (8 zero b.) | (0..7 b.)|
+-----------------------+-------------------+-----+-------------------+-------------+----------+
```

- **Standard mode:** Includes the Global Header once at the start of the stream. The header specifies all parameters required to decode subsequent blocks.
- **Headless mode:** Omits the Global Header. The decoder MUST be supplied externally with the stream parameters (`bsVersion`, `entropyType`, `transformType`, `blockSize`, `chkSize`, and optionally `outputSize`). Block framing and decoding are otherwise identical.
- **Empty inputs:** A valid stream MAY contain **zero blocks** (Global Header followed immediately by the End of Stream marker), representing a 0-byte uncompressed payload.

Each block is compressed independently of all other blocks (sharing only the global stream parameters), enabling streaming, parallel encoding/decoding, and independent block verification.

---

## 2. Global Header

Present once at bit offset `0` in standard mode; omitted in headless mode. Total length is `160 + 16 * szMask` bits (20, 22, 24, or 26 bytes), always byte-aligned.

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Magic Number (0x4B414E5A)                  |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  bsVer|chk| entropy |        transformType (bits 47..27)      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                   transformType (bits 26..0)        |         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+         +
|          blockSize >> 4 (28 bits)           |szM|             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+             +
|         outputSize (0, 16, 32, or 48 bits, optional)          |
+                             +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                             |      Padding (15 bits, 0)     | |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+ +
|                  Header Checksum (24 bits)                    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

| Bits | Name | Value / Range | Description |
|---:|---|---|---|
| 32 | `magic` | `0x4B414E5A` | ASCII `'KANZ'` stream identifier. |
| 4 | `bsVersion` | `0..15` | Bitstream format version (`7` for current public release; `8` unreleased). |
| 2 | `chkSize` | `0..2` | Block checksum size: `0` = None, `1` = 32-bit (xxHash32), `2` = 64-bit (xxHash64), `3` = Invalid/Reserved. |
| 5 | `entropyType` | `0..31` | Entropy codec ID ([Section 7.1](#71-entropy-types)). |
| 48 | `transformType` | 8 × 6-bit IDs | Transform pipeline ([Section 4.1](#41-transform-pipeline-encoding) & [Section 7.2](#72-transform-types)). |
| 28 | `blockSizeDiv16` | `64..67108864` | Maximum uncompressed block size divided by 16 (`blockSize = blockSizeDiv16 << 4`, valid range `1024` B to `1 GiB`). |
| 2 | `szMask` | `0..3` | Encoded width selector for `outputSize` ([Section 2.1](#21-output-size-encoding)). |
| `16 * szMask` | `outputSize` | `0, 16, 32, 48` bits | Optional total uncompressed size in bytes (present only if `szMask != 0`). |
| 15 | `padding` | `0` | Reserved for future use. Encoders MUST write `0`; decoders currently ignore these bits. |
| 24 | `headerChecksum` | 24-bit hash | Header integrity checksum ([Section 2.2](#22-header-checksum-calculation)). |

### 2.1 Output Size Encoding

`outputSize` is present only when `szMask != 0`:

| `szMask` | Field Width | Meaning |
|---:|---:|---|
| `0` | 0 bits | Uncompressed size is omitted (unknown, 0 bytes, or $\ge 2^{48}$ bytes). |
| `1` | 16 bits | Uncompressed size in $[1, 2^{16}-1]$ bytes. |
| `2` | 32 bits | Uncompressed size in $[2^{16}, 2^{32}-1]$ bytes. |
| `3` | 48 bits | Uncompressed size in $[2^{32}, 2^{48}-1]$ bytes. |

`outputSize` is advisory (used for pre-sizing buffers and reporting progress). Stream decoding MUST terminate at the End of Stream marker regardless of `outputSize`.

### 2.2 Header Checksum Calculation (Version 7+)

The 24-bit header checksum uses the chained 32-bit unsigned mixing function `mix32`:

```c
uint32_t mix32(uint32_t cksum, uint32_t hash, uint32_t value) {
    cksum ^= hash * (~value);
    cksum  = (cksum << 13) | (cksum >> 19); // 32-bit rotate left by 13
    return cksum * 5u + 0x52DCE729u;
}
```

> [!IMPORTANT]
> The `blockSize` argument passed to `mix32` is the **decoded byte value** (`blockSizeDiv16 << 4`), NOT the raw 28-bit field stored in the header. When `szMask != 0`, `outputSize` is zero-extended to `uint64_t` and both its upper and lower 32-bit halves are mixed (so `(uint32_t)(outputSize >> 32)` is `0` when `szMask` is `1` or `2`).

```c
const uint32_t HASH = 0x1E35A7BDu;
uint32_t seed  = 0x01030507u * (uint32_t)bsVersion;
uint32_t cksum = HASH * seed;

cksum = mix32(cksum, HASH, (uint32_t)chkSize);
cksum = mix32(cksum, HASH, (uint32_t)entropyType);
cksum = mix32(cksum, HASH, (uint32_t)(transformType >> 32));
cksum = mix32(cksum, HASH, (uint32_t)(transformType & 0xFFFFFFFFu));
cksum = mix32(cksum, HASH, (uint32_t)blockSize); // decoded byte size (blockSizeDiv16 << 4)

if (szMask != 0) {
    cksum = mix32(cksum, HASH, (uint32_t)(outputSize >> 32));
    cksum = mix32(cksum, HASH, (uint32_t)(outputSize & 0xFFFFFFFFu));
}

cksum = (cksum >> 23) ^ (cksum >> 3);
uint32_t headerChecksum = cksum & 0xFFFFFFu;
```

*(For Version 6 and earlier checksum calculations, see [Appendix A](#appendix-a-bitstream-version-history).)*

---

## 3. Block Format

After the Global Header (or at bit 0 in headless mode), zero or more blocks follow sequentially until the End of Stream marker.

```text
+-------------+-------------------+--------------------------------------------------------------+
| logSize     | cbs               | Block Body (exact length = cbs bits)                         |
| (5 bits)    | (logSize+3 bits)  | Mode | [SkipFlags] | DataSize | HdrChk | [BlkChk] | Payload|
+-------------+-------------------+--------------------------------------------------------------+
|<--- Outer Block Framing ------->|<------------------- Covered by cbs ------------------------->|
```

### 3.1 Outer Block Framing

| Bits | Name | Description |
|---:|---|---|
| 5 | `logSize` | Bit-width selector $L \in [0, 31]$. `cbs` is encoded in $L + 3 \in [3, 34]$ bits. |
| `L + 3` | `cbs` | Exact length of the **Block Body** in bits (excluding `logSize` and `cbs` itself). If `cbs == 0`, this signals End of Stream. |

**Canonical encoder calculation of `logSize`:**

$$\text{lw} = \begin{cases} 3 & \text{if } \text{cbs} < 8 \\ \lfloor\log_2(\text{cbs})\rfloor + 1 & \text{if } \text{cbs} \ge 8 \end{cases}, \qquad \text{logSize} = \text{lw} - 3$$

Decoders MUST read `L = readBits(5)` and `cbs = readBits(L + 3)` without requiring `L` to be minimal, and MUST treat `cbs == 0` as End of Stream for any `L`.

### 3.2 Block Body Layout (Version 7+)

All header fields inside the Block Body are multiples of 8 bits (written consecutively starting immediately after `cbs`, which may be at any bit offset in the outer stream):

| Bits | Name | Description |
|---:|---|---|
| 8 | `Mode` | Block type, `DataSize` byte length, and skip-flag indicator ([Section 3.3](#33-mode-byte-and-skip-flags)). |
| 0 or 8 | `SkipFlags` | Explicit 8-bit transform skip mask; present only when required by `Mode` ([Section 3.3](#33-mode-byte-and-skip-flags)). |
| `8 * ps` | `DataSize` | Unsigned Big-Endian byte length of the **post-forward-transform / pre-inverse-transform** data, where `ps = 1 + ((Mode >> 5) & 0x03)` bytes (`ps` $\in \{1, 2, 3, 4\}$). |
| 8 | `HeaderChecksum` | 8-bit checksum covering `Mode`, resolved `FinalSkipFlags`, `DataSize`, and `cbs` ([Section 3.4](#34-block-header-checksum-version-7)). *(Version 7+ only.)* |
| `0, 32, 64` | `BlockChecksum` | Optional xxHash32 (`chkSize = 1`) or xxHash64 (`chkSize = 2`) of the **uncompressed** block bytes, seed `0x4B414E5A`. Present on all block types (including copy blocks) whenever `chkSize > 0`. |
| variable | `Payload` | Remaining `cbs - (blockHeaderBytes + checksumBytes) * 8` bits: raw uncompressed bytes (raw copy), raw transformed bytes (transformed copy), or entropy-coded bitstream. |

> [!NOTE]
> `DataSize` is the byte length **after** forward transforms (and therefore the input length to entropy encoding / output length of entropy decoding). The final uncompressed block size is NOT stored explicitly in the block header unless the block is a raw copy block; for transformed blocks, each inverse transform determines its output size from its own internal framing, bounded by `blockSize`.

### 3.3 Mode Byte and Skip Flags

```text
  Bit:    7     6   5     4     3   2   1   0
        +---+---------+-------+---------------+
  Mode: | C | ps - 1  |   F   | InlineSkip0..3|
        +---+---------+-------+---------------+
```

- **Bit 7 (`C` — Copy flag) & Bit 4 (`F` — Flag bit):** Together they classify the block into three types:

| Bit 7 (`C`) | Bit 4 (`F`) | Block Type | Explicit `SkipFlags` Byte? | `FinalSkipFlags` |
|---:|---:|---|:---:|---|
| `0` | `0` | **Entropy-coded** ($\le 4$ transforms) | No | `((Mode << 4) & 0xF0) \| 0x0F` |
| `0` | `1` | **Entropy-coded** ($> 4$ transforms) | Yes (8 bits) | Explicit `SkipFlags` byte |
| `1` | `0` | **Raw Copy** (no transforms, no entropy) | No | **`0x00`** (transforms not applied; used in `HeaderChecksum`) |
| `1` | `1` | **Transformed Copy** *(v7+; transforms, no entropy)* | Yes iff `transformCount > 4` | Explicit byte if `transformCount > 4`, else `((Mode << 4) & 0xF0) \| 0x0F` |

- **Bits 6–5 (`ps - 1`):** Byte length minus 1 of the `DataSize` field (`0` → 1 byte, `1` → 2 bytes, `2` → 3 bytes, `3` → 4 bytes).
- **Bits 3–0 (`InlineSkip0..3`):** When no explicit `SkipFlags` byte is present (and the block is not a Raw Copy), bit 3 corresponds to Transform 0, bit 2 to Transform 1, bit 1 to Transform 2, and bit 0 to Transform 3. A bit value of `1` means the transform is **skipped**; `0` means it was **applied**.
  - For a **Raw Copy** block (`C = 1, F = 0`), decoders ignore bits 3–0 for transform dispatch (no transforms run), **MUST** still include the full `Mode` byte in `HeaderChecksum`, and **MUST** pass `FinalSkipFlags = 0x00` into `HeaderChecksum`.
- **`transformCount` definition:** For Transformed Copy blocks (`C = 1, F = 1`), whether `transformCount > 4` is determined by counting the number of transforms in `transformType` starting from slot 0 up to the first `NONE` (`0`) slot after slot 0 (see [Section 4.1](#41-transform-pipeline-encoding)).

> [!TIP]
> **Encoder usage note (informative):** The reference encoder emits a **Raw Copy** block for very small blocks ($\le 15$ bytes) or incompressible blocks (when block skipping is enabled), and emits a **Transformed Copy** block when entropy coding expands the transformed data or when `postTransformLength >= 1 GiB` (above the binary entropy coder limit).

### 3.4 Block Header Checksum (Version 7+)

The 8-bit `HeaderChecksum` protects the block framing and header independently of the optional `BlockChecksum` and payload. It uses the same `mix32` function from [Section 2.2](#22-header-checksum-calculation-version-7):

```c
const uint32_t HASH = 0x1E35A7BDu;
uint32_t cksum = HASH * 0x01030507u;

cksum = mix32(cksum, HASH, (uint32_t)mode);
cksum = mix32(cksum, HASH, (uint32_t)finalSkipFlags); // 0x00 for Raw Copy!
cksum = mix32(cksum, HASH, (uint32_t)dataSize);
cksum = mix32(cksum, HASH, (uint32_t)(cbs >> 32));
cksum = mix32(cksum, HASH, (uint32_t)(cbs & 0xFFFFFFFFu));

cksum = (cksum >> 23) ^ (cksum >> 3);
uint8_t headerChecksum = (uint8_t)(cksum & 0xFFu);
```

Decoders MUST verify `HeaderChecksum` before allocating payload buffers or decoding the payload.

### 3.5 Block Checksum (`BlockChecksum`)

When `chkSize == 1` (32 bits) or `chkSize == 2` (64 bits), `BlockChecksum` stores the standard **xxHash32** or **xxHash64** digest (by Yann Collet) of the **uncompressed** block bytes using seed `0x4B414E5A`.

---

## 4. Transform & Entropy Payload Interface

### 4.1 Transform Pipeline Encoding (`transformType`)

The 48-bit `transformType` packs up to 8 transform IDs of 6 bits each, **MSB-first**:

```text
Bits:  47..42   41..36   35..30   29..24   23..18   17..12   11..6     5..0
      +--------+--------+--------+--------+--------+--------+--------+--------+
      |  T[0]  |  T[1]  |  T[2]  |  T[3]  |  T[4]  |  T[5]  |  T[6]  |  T[7]  |
      +--------+--------+--------+--------+--------+--------+--------+--------+
```

- **Canonical form:** Non-zero transform IDs MUST be left-aligned in slots `T[0] .. T[k-1]`, with unused trailing slots set to `0` (`NONE`). If no transforms are used, all 48 bits are `0` (`transformCount = 1`, `T[0] = NONE`).
- **Execution order:**
  - **Forward (encoding):** `T[0]` → `T[1]` → ... → `T[k-1]`.
  - **Inverse (decoding):** `T[k-1]` → ... → `T[1]` → `T[0]`.

### 4.2 `FinalSkipFlags` Bit Mapping

`FinalSkipFlags` is an 8-bit mask indexed **MSB-first** matching `T[0] .. T[7]`:

```text
Bit:    7      6      5      4      3      2      1      0
      +------+------+------+------+------+------+------+------+
      | T[0] | T[1] | T[2] | T[3] | T[4] | T[5] | T[6] | T[7] |
      +------+------+------+------+------+------+------+------+
```

- Bit `(7 - i)` set (`1`): Transform `T[i]` was skipped during encoding and MUST be skipped during decoding.
- Bit `(7 - i)` clear (`0`): Transform `T[i]` was applied during encoding and MUST be inverted during decoding.
- If `FinalSkipFlags == 0xFF`, all transforms were skipped and the post-entropy bytes are already the uncompressed block bytes.

### 4.3 Codec/Transform Context Dependencies

Implementers of standalone decoders or headless integrations should note two cross-layer dependencies:

1. **`bsVersion` affects transform wire formats:** Several transforms evolve across bitstream versions (e.g., `BWT` chunk/index framing changed in v6; `DICT`/`TextCodec` added an internal variant header in v7 and new encodings in v8; `LZ`/`LZX` updated internal headers in v6/v7/v8). The decoder MUST propagate `bsVersion` into transform instantiation.
2. **`entropyType` affects certain transforms:** `DICT` (`TextCodec`) in `bsVersion <= 6` and `LZPX` (since v8) select internal codec variants based on the stream's `entropyType`.

### 4.4 Entropy Payload Framing

- **Raw Copy (`C = 1, F = 0`) and Transformed Copy (`C = 1, F = 1`):** `Payload` consists of exactly `DataSize` raw bytes (`8 * DataSize` bits), read verbatim from the block bitstream.
- **Entropy-coded (`C = 0`):** The entropy decoder configured by `entropyType` reads bits starting immediately after `BlockChecksum` (or `HeaderChecksum` when `chkSize == 0`) and emits exactly `DataSize` bytes. If the entropy decoder terminates before consuming all `cbs` bits (e.g. due to internal framing), any unread bits up to the `cbs` boundary belong to this block and MUST be skipped before reading the next block's `logSize`. A decoder MUST fail if entropy decoding attempts to read past the `cbs` bit boundary.

---

## 5. Decoding Procedure & Validation Rules

### 5.1 Header Validation (Standard Mode)

1. Verify `magic == 0x4B414E5A`.
2. Verify `bsVersion` is supported by the decoder (`<= maxSupportedVersion`).
3. Verify `chkSize != 3`.
4. Verify `entropyType` and all 8 slots of `transformType` are known IDs.
5. Decode `blockSize = blockSizeDiv16 << 4` and verify `1024 <= blockSize <= 1073741824` (1 GiB).
6. If `szMask != 0`, read `outputSize` (`16 * szMask` bits).
7. Read and skip 15 padding bits.
8. Read 24-bit `headerChecksum` and verify against [Section 2.2](#22-header-checksum-calculation-version-7).

### 5.2 Per-Block Decoding & Bounds

Repeat until End of Stream:

1. Read `L = readBits(5)` and `cbs = readBits(L + 3)`.
2. If `cbs == 0`, stop (End of Stream).
3. Record `blockStartBit`. Verify `cbs >= 8`.
4. Read `Mode` (8 bits), determine block type and whether an explicit `SkipFlags` byte is present, and compute `blockHeaderBytes = 1 + (hasSkipFlags ? 1 : 0) + ps + 1` (for v7+).
5. Verify `cbs >= blockHeaderBytes * 8`.
6. Read optional `SkipFlags` (8 bits), `DataSize` (`8 * ps` bits), and `HeaderChecksum` (8 bits, v7+).
7. Verify `HeaderChecksum` ([Section 3.4](#34-block-header-checksum-version-7)).
8. Validate `DataSize` and `cbs`:
   - `DataSize` MUST be `> 0`.
   - Let `maxTransformedCopySize = max(blockSize + blockSize / 2, 2048)` and `maxEntropySize = min(maxTransformedCopySize, 1073741824)`.
   - `DataSize` MUST NOT exceed `maxTransformedCopySize` (for Transformed Copy) or `maxEntropySize` (otherwise).
   - Let `checksumBytes = (chkSize == 2) ? 8 : ((chkSize == 1) ? 4 : 0)`.
   - `cbs` MUST be $\ge (\text{blockHeaderBytes} + \text{checksumBytes}) \times 8$ (and $\ge (\text{blockHeaderBytes} + \text{checksumBytes} + \text{DataSize}) \times 8$ for Raw Copy and Transformed Copy).
   - In v7+, $\lceil\text{cbs} / 8\rceil$ MUST NOT exceed `DataSize + blockHeaderBytes + checksumBytes` (since entropy expansion falls back to Transformed Copy).
9. If `chkSize > 0`, read `BlockChecksum` (`32 * chkSize` bits).
10. Decode `Payload` (`DataSize` bytes):
    - **Raw Copy:** Read `DataSize` bytes directly to output.
    - **Transformed Copy:** Read `DataSize` bytes verbatim, then invert active transforms `T[k-1] .. T[0]` where bit `(7 - i)` of `FinalSkipFlags` is `0`.
    - **Entropy-coded:** Entropy-decode `DataSize` bytes (failing if more than `cbs` bits are consumed from `blockStartBit`), advance cursor to `blockStartBit + cbs` if needed, then invert active transforms `T[k-1] .. T[0]`.
11. If `chkSize > 0`, compute xxHash32/64 (seed `0x4B414E5A`) over the decoded block bytes and verify equality with `BlockChecksum`.

---

## 6. End of Stream

Every valid Kanzi bitstream MUST terminate with an empty block header consisting of **8 zero bits** starting at the current bit position:

- `logSize` = `00000` (5 bits)
- `cbs` = `000` (3 bits)

If the stream cursor is not on a byte boundary after these 8 zero bits, the remaining `1..7` least-significant bits of the final byte are zero-padded.

---

## 7. Codec & Transform Registries

### 7.1 Entropy Types (5-bit ID)

| ID | Name | Notes |
|---:|---|---|
| `0` | `NONE` | No entropy coding (raw bytes) |
| `1` | `HUFFMAN` | Canonical Huffman (order 0) |
| `2` | `FPAQ` | Fast PAQ (order 0) |
| `3` | `PAQ` | Obsolete |
| `4` | `RANGE` | Order-0 Range coder |
| `5` | `ANS0` | Asymmetric Numeral Systems (order 0) |
| `6` | `CM` | Context Model |
| `7` | `TPAQ` | Tangelo PAQ |
| `8` | `ANS1` | Asymmetric Numeral Systems (order 1) |
| `9` | `TPAQX` | Tangelo PAQ Extra |
| `10` | `HUFFMAN1` | Canonical Huffman (order 1) — **since version 8 (unreleased)** |
| `11..31` | *Reserved* | Invalid in current versions |

### 7.2 Transform Types (6-bit ID)

| ID | Name | CLI / API Alias | Notes |
|---:|---|---|---|
| `0` | `NONE` | `NONE` | Identity / empty slot |
| `1` | `BWT` | `BWT` | Burrows-Wheeler Transform |
| `2` | `BWTS` | `BWTS` | Bijective BWT (Scott) |
| `3` | `LZ` | `LZ` | Lempel-Ziv |
| `4` | `SNAPPY` | — | Obsolete |
| `5` | `RLT` | `RLT` | Run-Length Transform |
| `6` | `ZRLT` | `ZRLT` | Zero Run-Length Transform |
| `7` | `MTFT` | `MTFT` | Move-To-Front Transform |
| `8` | `RANK` | `RANK` | Rank Transform |
| `9` | `EXE` | `EXE` | Executable (x86/ARM64) branch filter |
| `10` | `DICT` | `TEXT` | Word/dictionary text transform (`TextCodec`) |
| `11` | `ROLZ` | `ROLZ` | Reduced Offset Lempel-Ziv |
| `12` | `ROLZX` | `ROLZX` | ROLZ Extra |
| `13` | `SRT` | `SRT` | Sorted Rank Transform |
| `14` | `LZP` | `LZP` | Lempel-Ziv Predict |
| `15` | `MM` | `MM` / `FSD` | Multimedia / Fixed-Step Delta (`FSDCodec`) |
| `16` | `LZX` | `LZX` | Lempel-Ziv Extra |
| `17` | `UTF` | `UTF` | UTF-8 symbol transform |
| `18` | `PACK` | `PACK` | Alias / byte-packing codec |
| `19` | `DNA` | `DNA` | DNA-specialized Alias codec |
| `20` | `LZF` | `LZF` | Lempel-Ziv Fast — **since version 8 (unreleased)** |
| `21` | `LZPX` | `LZPX` | Lempel-Ziv Predict Extra — **since version 8 (unreleased)** |
| `22` | `FRZRLT` | `FRZRLT` | Fused Rank + Zero Run-Length — **since version 8 (unreleased)** |
| `23..63` | *Reserved* | — | Invalid in current versions |

---

## Appendix A: Bitstream Version History

| Version | Container / Header / Framing Changes |
|---|---|
| **v5 and earlier** | Global Header uses a 1-bit `hasChecksum` flag (32-bit xxHash32 only), omits the 15-bit `padding` field, and uses a 16-bit header checksum with `seed = bsVersion` and XOR-only mixing (`cksum ^= HASH * ~value`, excluding `chkSize`). No block `HeaderChecksum` and no Transformed Copy blocks. |
| **v6** | Expands block checksum flag to 2-bit `chkSize` (supporting 64-bit xxHash64), adds 15-bit `padding`, expands header checksum to 24 bits with `seed = 0x01030507 * bsVersion` and XOR-only mixing (`cksum ^= HASH * ~value`, including `chkSize`). Block Body omits `HeaderChecksum`, and `Mode` bit 7 always means Raw Copy (no Transformed Copy). |
| **v7** *(current public)* | Replaces XOR-only header mixing with chained `mix32` ([Section 2.2](#22-header-checksum-calculation-version-7)); adds 8-bit `HeaderChecksum` to every block ([Section 3.4](#34-block-header-checksum-version-7)); introduces **Transformed Copy** blocks (`Mode` bits `7` and `4` both set) so entropy expansion or $\ge 1$ GiB post-transform blocks bypass entropy coding without losing transforms. |
| **v8** *(unreleased)* | Preserves v7 container framing and checksums; adds `HUFFMAN1` (entropy ID 10), `LZF` (transform ID 20), `LZPX` (transform ID 21), `FRZRLT` (transform ID 22), and updated internal payload encodings for `TextCodec` and `LZCodec`. |

### Version 6 Header Checksum Formula (for legacy decoders)

```c
const uint32_t HASH = 0x1E35A7BDu;
uint32_t cksum = HASH * (0x01030507u * (uint32_t)bsVersion);
cksum ^= HASH * (~(uint32_t)chkSize);
cksum ^= HASH * (~(uint32_t)entropyType);
cksum ^= HASH * (~(uint32_t)(transformType >> 32));
cksum ^= HASH * (~(uint32_t)(transformType & 0xFFFFFFFFu));
cksum ^= HASH * (~(uint32_t)blockSize);
if (szMask != 0) {
    cksum ^= HASH * (~(uint32_t)(outputSize >> 32));
    cksum ^= HASH * (~(uint32_t)(outputSize & 0xFFFFFFFFu));
}
uint32_t headerChecksum = ((cksum >> 23) ^ (cksum >> 3)) & 0xFFFFFFu;
```

---

## Appendix B: Verified Test Vectors (Version 7)

All three vectors below were validated end-to-end against `kanzi -d`.

### Vector 1: Empty Stream (0 bytes, 0 blocks)

- **Parameters:** `bsVersion=7`, `chkSize=0`, `entropy=NONE(0)`, `transform=NONE(0)`, `blockSize=4096` (`blockSizeDiv16=0x100`), `szMask=0`
- **Encoded (21 bytes):**
  ```text
  4b414e5a 70000000 00000000 00020000 009e9bab 00
  ```
- **Breakdown:**
  - Bits `0..31`: `0x4B414E5A` (`'KANZ'`)
  - Bits `32..135`: `bsVer=7`, `chk=0`, `entropy=0`, `transform=0`, `blockSizeDiv16=0x0000100`, `szMask=0`, `padding=0`
  - Bits `136..159`: `headerChecksum = 0x9E9BAB`
  - Bits `160..167`: `0x00` (EOS: `logSize=0`, `cbs=0`)

### Vector 2: Raw Copy Block with 32-bit Block Checksum (`"Hello!"`)

Demonstrates **non-byte-aligned block framing** (12-bit outer header), **Raw Copy `FinalSkipFlags = 0x00`** in `HeaderChecksum`, and **non-byte-aligned EOS** with 4 trailing zero-padding bits.

- **Parameters:** `bsVersion=7`, `chkSize=1` (xxHash32), `entropy=NONE(0)`, `transform=NONE(0)`, `blockSize=4096`, `szMask=1`, `outputSize=6`
- **Plaintext:** `48 65 6c 6c 6f 21` (`"Hello!"`, 6 bytes)
- **Encoded (38 bytes, 300 active bits + 4 zero-pad bits):**
  ```text
  4b414e5a 74000000 00000000 00020080 030000b7 d8902688
  706d3a4c aa2c1486 56c6c6f2 1000
  ```
- **Breakdown:**
  - Bits `0..175` (22 bytes): Global Header (`headerChecksum = 0xB7D890`)
  - Bits `176..180`: `logSize = 4` (`0b00100` → read 7 bits for `cbs`)
  - Bits `181..187`: `cbs = 104` (`0b1101000` = 13 bytes)
  - Bits `188..291` (104 bits, shifted by 4 bits):
    - `Mode = 0x87` (Bit 7 = 1, Bit 4 = 0 → Raw Copy; `ps = 1`)
    - `DataSize = 0x06` (6 bytes)
    - `HeaderChecksum = 0xD3` (computed with `FinalSkipFlags = 0x00`, `cbs = 104`)
    - `BlockChecksum = 0xA4CAA2C1` (xxHash32 of `"Hello!"`, seed `0x4B414E5A`)
    - `Payload = 48 65 6c 6c 6f 21`
  - Bits `292..299`: `0b00000000` (EOS, spanning bytes 36–37)
  - Bits `300..303`: `0b0000` (4 zero-padding bits to complete byte 37)

### Vector 3: Transformed-Copy Block (`"Kanzi bitstream!"`)

Demonstrates a **Transformed Copy** block (`Mode = 0x9F`, `C=1, F=1`, inline skip flags `0xF` → `FinalSkipFlags = 0xFF`) bypassing `HUFFMAN` entropy coding.

- **Parameters:** `bsVersion=7`, `chkSize=1` (xxHash32), `entropy=HUFFMAN(1)`, `transform=RLT(5)` (`transformType = 5 << 42`), `blockSize=4096`, `szMask=1`, `outputSize=16`
- **Plaintext:** `"Kanzi bitstream!"` (16 bytes)
- **Encoded (48 bytes, 381 active bits + 3 zero-pad bits):**
  ```text
  4b414e5a 74228000 00000000 00020080 0800000e ec942dc4
  f880e76b 59bc2a5b 0b73d349 03134ba3 9ba3932b 0b690800
  ```
- **Breakdown:**
  - Bits `0..175` (22 bytes): Global Header (`headerChecksum = 0x0EEC94`)
  - Bits `176..180`: `logSize = 5` (`0b00101` → read 8 bits for `cbs`)
  - Bits `181..188`: `cbs = 184` (`0b10111000` = 23 bytes)
  - Bits `189..372` (184 bits, shifted by 5 bits):
    - `Mode = 0x9F` (Transformed Copy, `ps = 1`, `transformCount = 1 <= 4` → inline skip flags `0xF` → `FinalSkipFlags = 0xFF`)
    - `DataSize = 0x10` (16 bytes)
    - `HeaderChecksum = 0x1C` (computed with `FinalSkipFlags = 0xFF`, `cbs = 184`)
    - `BlockChecksum = 0xED6B3785` (xxHash32 of `"Kanzi bitstream!"`, seed `0x4B414E5A`)
    - `Payload` = 16 raw bytes (`"Kanzi bitstream!"`)
  - Bits `373..380`: `0b00000000` (EOS)
  - Bits `381..383`: `0b000` (3 zero-padding bits)