# `encode` {#woff2-encode}

Level: intermediate. Read first: [the guide](#woff2).

```text
woff2.encode(bytes: []u8, index: i64 = 0) -> [..]u8
```

`bytes` is a font file: TrueType (`.ttf`), CFF outlines (`.otf`), or a
collection (`.ttc`), of which face `index` is taken. The result is a WOFF2 file
of that font.

It is empty when `bytes` is no font that `std.font.parse_at` reads, or has no
face `index`. To know why, parse it yourself first:

```mete
const std := @import("std")
const woff2 := @import("woff2")

fn main() {
	let bytes := "no font".bytes()
	print(len(woff2.encode(bytes)))         // 0
	let _ := std.font.parse(bytes) else |e| {
		print(std.font.describe(e))         // not a TrueType or OpenType font
		return
	}
}
```

## What is the same {#woff2-encode.same}

A reader makes a font of it that draws the same: every table byte for byte, but
for these.

| Table | Is changed |
|---|---|
| `glyf`, `loca` | the same points, contours, boxes and instructions, written in the way every WOFF2 reader writes them |
| `head` | the bit that tells of it, the check sum, and the kind of `loca` when it had to be the long one |
| `DSIG` | left out: a signature is of the file as it was |

If the outlines are not as the format can take apart (damaged ones), they are
packed as they are.

## What a file has {#woff2-encode.file}

No metadata and no private data, the two parts that WOFF2 leaves to the
maker. The same font gives the same bytes on every machine.

It is packed by `mete-brotli`'s slow writer, on one core. How small and how
fast: [limits](#woff2-limits.speed).
