# Outlines {#internals-outlines}

Level: advanced. Read first: [the format](#internals-format).

`glyf` is most of a TrueType font. In it a glyph has its counts, flags and
coordinates side by side. Brotli packs better what is alike, so WOFF2 puts all
counts together, all flags, and so on (5.1).

## The streams {#internals-outlines.streams}

| Stream | Holds, for each glyph in order |
|---|---|
| `contours` | the number of contours; 0xffff for a composite glyph, 0 for an empty one |
| `points` | how many points each contour has |
| `flags` | a byte for each point: what its step looks like, and whether it is on the curve |
| `glyphs` | the coordinates of the steps, and the length of the instructions |
| `composites` | the parts of composite glyphs, as they are in the font |
| `box_bits`, `boxes` | a bit for each glyph that has a box written, then those boxes |
| `instructions` | the instructions of all |
| `overlaps` | a bit for each glyph whose contours may overlap; only when some do |

A simple glyph's box is written only when it is not the one around its points,
a composite glyph's always.

## Steps {#internals-outlines.steps}

A point is a step from the one before, with a flag that says how many bytes it
takes and holds the signs and the highest bits (5.2). `point` in `encode.mete`
takes the first line that fits; `step` in `decode.mete` reads them.

| Flag, without the top bit | dx | dy | Bytes |
|---|---|---|---|
| 0 to 9 | 0 | up to 1279 | 1 |
| 10 to 19 | up to 1279 | 0 | 1 |
| 20 to 83 | 1 to 64 | 1 to 64 | 1 |
| 84 to 119 | 1 to 768 | 1 to 768 | 2 |
| 120 to 123 | up to 4095 | up to 4095 | 3 |
| 124 to 127 | up to 65535 | up to 65535 | 4 |

The top bit is set for a point that is not on the curve.

## Taken apart {#internals-outlines.apart}

`taken_apart` goes over the glyphs, `simple` and `composite` over one. If one of
them does not fit in its place, has points that go backwards or a contour of
none, the answer is `none`, and the tables are packed as they are, all of
them: the format has no way to do it for some glyphs.

A glyph with a head and no contours, which some editors write, is an empty one.
A reader expects nothing more of it, so nothing more is written.

## Put together {#internals-outlines.together}

`outlines_of` gives `glyf` and the places of the glyphs. `Points.write` writes
flags and coordinates as short as TrueType can: a step of 0 in no bytes, up to
255 in one, else in two, and flags that are the same in a row once with their
number.

`Cursor` is a place in a stream with its end. Past the end it gives zeros and
sets `bad`, and the glyph's reader looks at `bad` once, after the glyph. What a
glyph says of its size is compared with what is left before anything is made
of it: a point takes a byte of `flags` at least.
