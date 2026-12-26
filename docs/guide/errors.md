<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# Errors

Every error the deck raises is an `Error` with `kind` `"mp3"`
(`ERROR_KIND`). Filesystem errors from `open`, `save`, `writeFile`,
`openPlaylist` and `savePlaylist` (missing file, no permission) come from
`fs` unchanged, with its kind (`"runtime"`), not `"mp3"`.

```jennifer
try {
    mp3.save(mp3.withTag($track, $tag), $target);
} catch (e) {
    io.printf("%s: %s\n", $e.kind, $e.message);
}
```

The deck throws for:

- an ID3v2 version other than 2, 3 or 4, or negative padding, passed to a
  writer,
- a frame identifier that is not legal in the version being written (a
  four-character id in ID3v2.2, or one ID3v2.2 has no name for),
- a frame or a whole tag too long for its size field,
- no legal frame header at the offset given to `parseFrameHeader`,
- a text encoding outside 0-3 passed to `decodeText` or `encodeText`, and
  text ISO-8859-1 cannot spell passed to `encodeText` with `TEXT_LATIN1`,
- a playlist path with a line break passed to `buildPlaylist` or
  `savePlaylist`,
- `save` on a track parsed from a buffer, which has no source file.

The readers (`parse`, `open`, `readId3v2`, `readId3v1`, `readAudio`,
`parsePlaylist`) do not throw on file content: bytes that are not an MP3 give
a `Track` with nothing present, a truncated tag yields the frames before the
damage, and text that does not decode in its declared encoding falls back to
ISO-8859-1. See [ID3v2](id3v2.md#what-the-reader-tolerates) for the
full list.
