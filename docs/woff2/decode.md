# `decode` {#woff2-decode}

Level: intermediate. Read first: [the guide](#woff2).

```text
woff2.decode(bytes: []u8, max_size: i64) -> Error![..]u8
```

The font in the WOFF2 file `bytes`, as a TTF or OTF file of at most `max_size`
bytes. Files of any maker are read, and both forms that the format has for
`glyf` with `loca` and for `hmtx`.

```mete
const std := @import("std")
const font := std.font
const woff2 := @import("woff2")

fn main() -> ! {
	let small := try woff2.cut(font.regular(), ['o' as i64, 'k' as i64])
	let back := try font.parse(try woff2.decode(woff2.encode(small), 1000000))
	let k := back.glyph('k' as i64) else 0
	print(font.outline(back, k).svg() == font.outline(font.regular(), k).svg())    // true
}
```

## What comes out {#woff2-decode.out}

- The tables in the order of their names, with check sums made anew.
- Outlines written as short as TrueType can. They draw the same as those the
  maker had, but the bytes may be others: do not compare files, compare
  fonts.
- Metadata and private data are passed over.

## The limit {#woff2-decode.limit}

A small file can hold a large font: 100 KB of WOFF2 may open into many
megabytes. What the tables will need is told in the file and compared with
`max_size` before they are unpacked, and the font once more when it is made.

`max_size` for a font you trust: 50 MB is enough for all but a few of Chinese.

## Errors {#woff2-decode.errors}

See [errors](#woff2-errors). There is no part of a font after an error.
