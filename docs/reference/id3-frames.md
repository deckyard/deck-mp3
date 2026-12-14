<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# ID3v2 frames

## Frame header

| | ID3v2.2 | ID3v2.3 | ID3v2.4 |
|---|---|---|---|
| identifier | 3 bytes | 4 bytes | 4 bytes |
| size | 3 bytes, big-endian | 4 bytes, big-endian | 4 bytes, synchsafe |
| flags | none | 2 bytes | 2 bytes |
| total | 6 | 10 | 10 |

An identifier is upper-case letters and digits only. A NUL where one belongs
starts the padding and ends the frame list; any other illegal identifier also
ends it.

### Plain sizes in ID3v2.4

Several widely used taggers wrote a plain big-endian size into ID3v2.4 frame
headers instead of a synchsafe one. When the two readings differ, the reader
takes the synchsafe one if it ends on a plausible frame boundary - the end of
the tag, the padding, or a legal identifier - otherwise the plain one if that
does, otherwise the synchsafe one. The writer always writes synchsafe.

This keeps those files readable, at a price: a crafted tag can split into
different frames here than in a strict reader. Do not use this deck to vet a
file that a strict parser will read later, or the other way round - a frame
one of them sees can be invisible to the other.

### ID3v2.3 frame flags

Status byte, then format byte.

| Bit | Status | Format |
|---|---|---|
| `0x80` | tag alter preservation | compression (zlib) |
| `0x40` | file alter preservation | encryption |
| `0x20` | read only | grouping |

Extra bytes at the front of the body, in order: a four-byte decompressed size
when compressed, an encryption method byte when encrypted, a group byte when
grouped.

### ID3v2.4 frame flags

| Bit | Status | Format |
|---|---|---|
| `0x40` | tag alter preservation | grouping |
| `0x20` | file alter preservation | |
| `0x10` | read only | |
| `0x08` | | compression (zlib) |
| `0x04` | | encryption |
| `0x02` | | unsynchronisation |
| `0x01` | | data length indicator |

Extra bytes at the front of the body, in order: a group byte, an encryption
method byte, a four-byte synchsafe data length indicator.

ID3v2.4 unsynchronises per frame, and the stated frame size is the size
**after** unsynchronisation. ID3v2.3 unsynchronises the whole tag, and its
frame sizes describe the body with unsynchronisation already undone. The
reader therefore undoes it before splitting frames on ID3v2.3 and earlier,
and per frame body on ID3v2.4 (when either the tag flag or the frame flag
is set).

## Frame bodies

### `TXXX` - user-defined text

```
encoding(1)  description...00  value...
```

### `COMM` and `USLT` - comment, lyrics

```
encoding(1)  language(3)  description...00  text...
```

The language is a three-character ISO-639-2 code, `eng` by convention.

### `APIC` - attached picture

```
encoding(1)  mime-type...00  type(1)  description...00  image...
```

The media type is ISO-8859-1 and ends at the NUL. A type outside printable
ASCII is written as `image/jpeg`, so it can neither fail the write nor end the
field early.

### `PIC` - the ID3v2.2 attached picture

```
encoding(1)  format(3)  type(1)  description...00  image...
```

`format` is a three-character image format - `JPG`, `PNG` - where every later
version stores a media type.

The picture type byte indexes `PICTURE_TYPES`; `3` is the front cover.

## ID3v2.2 to ID3v2.3 frame identifiers

`canonicalFrameId` maps left to right; writing ID3v2.2 maps right to left
and throws for an id not in this table.

| 2.2 | 2.3 | | 2.2 | 2.3 | | 2.2 | 2.3 |
|---|---|---|---|---|---|---|---|
| `TT1` | `TIT1` | | `TOT` | `TOAL` | | `COM` | `COMM` |
| `TT2` | `TIT2` | | `TOA` | `TOPE` | | `ULT` | `USLT` |
| `TT3` | `TIT3` | | `TOL` | `TOLY` | | `PIC` | `APIC` |
| `TP1` | `TPE1` | | `TOR` | `TORY` | | `GEO` | `GEOB` |
| `TP2` | `TPE2` | | `TRC` | `TSRC` | | `CNT` | `PCNT` |
| `TP3` | `TPE3` | | `TKE` | `TKEY` | | `POP` | `POPM` |
| `TP4` | `TPE4` | | `TLA` | `TLAN` | | `UFI` | `UFID` |
| `TAL` | `TALB` | | `TMT` | `TMED` | | `SLT` | `SYLT` |
| `TCM` | `TCOM` | | `TFT` | `TFLT` | | `MCI` | `MCDI` |
| `TXT` | `TEXT` | | `TDY` | `TDLY` | | `WAR` | `WOAR` |
| `TCO` | `TCON` | | `TLE` | `TLEN` | | `WAF` | `WOAF` |
| `TRK` | `TRCK` | | `TBP` | `TBPM` | | `WAS` | `WOAS` |
| `TPA` | `TPOS` | | `TPB` | `TPUB` | | `WCM` | `WCOM` |
| `TYE` | `TYER` | | `TEN` | `TENC` | | `WCP` | `WCOP` |
| `TDA` | `TDAT` | | `TCR` | `TCOP` | | `WPB` | `WPUB` |
| `TIM` | `TIME` | | `TSS` | `TSSE` | | `WXX` | `WXXX` |
| `TRD` | `TRDA` | | `TXX` | `TXXX` | | | |
