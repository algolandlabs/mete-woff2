# How it is built {#internals-overview}

Level: advanced. Read first: [encode](#woff2-encode), [cut](#woff2-cut).

## The way of a font {#internals-overview.way}

```text
slices    Font ── all_chars ── by ranges ── [Slice]

cut       Font + characters ── reach ── which glyphs are kept
                 for each table: as it is, cut, or left out
                 sfnt.file ── a font file

encode    font file ── taken_apart ── streams of outlines
                    ── outlines_of ── the sizes a reader will have
                    ── spaceless ──── the widths
                 all tables ── brotli ── the file

decode    the file ── directory ── brotli ── tables
                 outlines_of, widths ── sfnt.file ── a font file
```

## The files {#internals-overview.files}

| File | Holds | Page |
|---|---|---|
| `lib.mete` | what the package gives: names of the items below | |
| `encode.mete` | a font as WOFF2 | [format](#internals-format), [outlines](#internals-outlines) |
| `decode.mete` | WOFF2 as a font; `Error`, `describe` | the same |
| `cut.mete` | a font with some characters: what is done with each table | [tables](#internals-tables) |
| `reach.mete` | the glyphs that some characters may come to show | [reach](#internals-reach) |
| `kerning.mete` | GPOS without what it says of other glyphs | [kerning](#internals-kerning) |
| `slices.mete` | characters by script | [slices](#woff2-slices) |
| `sfnt.mete` | a font file's tables, read and put together; numbers and names of the format | |
| `tests/tool.mete` | the package on files: slices, check, fuzz | [testing](#internals-testing.tool) |

The font itself is read by std (`std.font`), and Brotli is `mete-brotli`.

## Two rules {#internals-overview.rules}

- **Nothing read from a font is trusted.** `std.font.read` gives 0 outside the
  bytes; before a piece is copied, `fits` is asked. A table with a part that is
  not where it says stays as it was. Loops that a font sets the length of
  count their steps.
- **Rather too much than too little.** A glyph too many costs some bytes, one
  too few is a hole in a word. Where a rule is not followed to its end, the
  glyph stays.

## Words used in the code {#internals-overview.names}

| In the code | Means |
|---|---|
| keep | for each glyph, whether it stays |
| told | a length or a flag that the font gives |
| whole | the size of the font a reader will make; or a font that keeps every glyph |
| way | which of a table's forms in WOFF2 |
| left | the least x of each glyph: the space at its left |
| wide | how many glyphs have a width of their own in `hmtx` |
| box | the least and greatest x and y of a glyph |
