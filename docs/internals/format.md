# The file format {#internals-format}

Level: advanced. Read first: [how it is built](#internals-overview).

W3C's "WOFF File Format 2.0", as `encode` writes it and `decode` reads it. The
numbers in brackets are its sections, and the comments in the code have them
too.

## The file {#internals-format.file}

```text
48 bytes    header
            directory: an entry for each table
            the tables, one after another, as one Brotli stream
            zeros up to a multiple of 4
```

The header:

| At | Bytes | Holds |
|---|---|---|
| 0 | 4 | `wOF2` |
| 4 | 4 | what the font file begins with: 0x00010000, `OTTO` |
| 8 | 4 | the length of the file |
| 12 | 2 | how many tables |
| 16 | 4 | the size of the font it was |
| 20 | 4 | the length of the Brotli stream |
| 24 | 4 | the font's version, 1.0 |
| 28 | 20 | places of metadata and private data: zeros |

## An entry {#internals-format.entry}

| Part | Is |
|---|---|
| a byte | 6 bits: the table's number in the list of 63 known names (`sfnt.KNOWN`), 63 for another; 2 bits: its form, `way` |
| 4 bytes | the name, when the number is 63 |
| `base128` | the size in the font |
| `base128` | the size in the stream, when the form is another than the font's |

For `glyf` and `loca` form 0 is the one taken apart and 3 the plain one; for
all others 0 is plain, and `hmtx` has a form 1 (4.1).

## Two ways to write a number {#internals-format.numbers}

`base128`: seven bits in a byte, the highest first, and the top bit in all but
the last. No zeros in front.

`short` (the standard's `255UInt16`), for numbers that are mostly small:

| Number | Written |
|---|---|
| 0 to 252 | one byte |
| 253 to 505 | 255, then the number less 253 |
| 506 to 761 | 254, then the number less 506 |
| larger | 253, then two bytes |

Some numbers can be written in more than one way, and a reader takes all.

## The size it tells {#internals-format.size}

"The size of the font it was" is said to be a hint, but readers make room by it,
and the one in browsers refuses a font that comes out larger. It does come out
larger than some font files: a reader begins each glyph at a multiple of 4,
where fonts may use 2. So `encode` does what the reader will do: it puts the
outlines together with `outlines_of` and tells the sizes of that. If they are
too long for a `loca` of 16 bits, it says that the `loca` is the long one, in
the stream and in `head`.

## Widths {#internals-format.hmtx}

`hmtx` has a width and the space at the left for each glyph. In nearly all
fonts that space is the least x of the outline, which the reader knows.
`spaceless` leaves it out (5.4), apart for the glyphs with a width of their own
and for the rest, whose width is that of the last one. A glyph with no outline
counts as 0. With one glyph that is different, all of its part are written.
