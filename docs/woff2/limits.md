# Limits, sizes, speed {#woff2-limits}

Level: intermediate. Read first: [encode](#woff2-encode), [cut](#woff2-cut).

## How small {#woff2-limits.size}

Bytes. The last column is fontTools 4.69, which packs with the official Brotli
at its best.

| Font | File | WOFF2 | fontTools |
|---|---|---|---|
| Nunito, 1,050 glyphs | 125,528 | 41,888 | 42,020 |
| DM Sans, variable, 486 glyphs | 238,984 | 88,936 | 88,384 |
| Miriam Libre, CFF, 465 glyphs | 64,252 | 33,644 | 33,608 |
| Noto Sans, 3,884 glyphs | 621,572 | 225,656 | 215,404 |
| Arial, 3,381 glyphs | 773,236 | 338,316 | 320,156 |

So it is as small for fonts of a hundred kilobytes or two, the size that a page
loads, and 5 to 6 % larger for large ones. That is Brotli's part: the tables
handed to it are the same.

By script:

| Font | `latin` | `latin-ext` | `cyrillic` |
|---|---|---|---|
| Nunito | 19,292 | 18,616 | 13,264 |
| DM Sans | 75,152 | 42,620 | |
| Noto Sans | 42,860 | 109,376 | 27,052 |

A variable font is cut less: its kerning and what the axes share is most of
it.

## A few characters {#woff2-limits.few}

The digits and a colon, 11 characters:

| Font | WOFF2 | Most of it |
|---|---|---|
| Nunito | 6,004 | kerning, outlines |
| Miriam Libre | 8,824 | outlines |
| DM Sans, variable | 17,368 | variations |
| Noto Sans | 20,956 | kerning and marks 7 KB, substitutions 5 KB, outlines 4 KB, hints 2 KB |

What does not shrink with the characters is the shape of the tables: their
lists of features, classes and glyphs stay. For a line of text in a large font
it is more than the letters.

## How fast {#woff2-limits.speed}

One core of an Apple M2 Pro, a release build.

| | Time |
|---|---|
| `encode`, Nunito whole | 0.6 s |
| `encode`, Noto Sans whole | 4.6 s |
| `cut` and `encode`, a slice of Nunito | 0.1 to 0.4 s |
| `slices` | 5 to 30 ms |

Nearly all of it is Brotli. `mete run --release tests/tool.mete -- slices FONT
OUTDIR` measures your font.

## Limits {#woff2-limits.limits}

- A font is held in memory whole, several times over.
- `cut` looks at the tables of substitutions and of kerning for a set number of
  steps, far more than any real font takes. Past it the font is taken for one
  made to waste time: every glyph stays, or the kerning stays as it was.

## Not here {#woff2-limits.not}

- WOFF 1. Every browser that people use reads WOFF2.
- Collections (`.ttc`) as WOFF2; one face of a collection can be packed.
- Metadata and private data in the file.
- Glyphs taken out and numbered anew, and features taken out, as `pyftsubset`
  does. For [a few characters](#woff2-limits.few) of a large font its files are
  smaller.
- Making a variable font a fixed one: std does, `std.font.instance`.
