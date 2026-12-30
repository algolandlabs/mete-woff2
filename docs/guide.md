# mete-woff2 on one page {#woff2}

Level: beginner.

`woff2` makes the fonts of web pages. It packs a font (TTF, OTF) as WOFF2,
about a third of its size, and cuts it by script, so that a page in Latin
letters does not load the Cyrillic ones. It is written in Mete and uses std
and `mete-brotli`.

## Add it {#woff2.add}

```sh
mete add algolandlabs:mete-woff2
```

The package's name is `woff2`; the repository's is `mete-woff2`.

## Pack a font {#woff2.start}

```mete {.skip}
const std := @import("std")
const woff2 := @import("woff2")

fn main() -> ! {
	let font := try std.fs.read_file("Nunito.ttf")
	try std.fs.write_file("Nunito.woff2", woff2.encode(font))
}
```

## Only the characters you need {#woff2.cut}

```mete
const std := @import("std")
const woff2 := @import("woff2")

fn main() -> ! {
	// (Noto Sans, which std has in it.)
	let f := std.font.regular()
	let mut chars: [..]i64
	for c in "0123456789:" {
		chars.append(c as i64)
	}
	let clock := woff2.encode(try woff2.cut(f, chars))
	print(len(f.bytes()))         // 621572
	print(len(clock) < 25000)     // true
}
```

The letters look and stand as in the whole font: kerning, ligatures, marks and
the axes of a variable font stay.

## By script, for a page {#woff2.slices}

`slices` divides all of a font's characters, and `ranges` writes them for CSS:

```mete
const std := @import("std")
const woff2 := @import("woff2")

fn main() {
	let f := std.font.regular()
	for s in woff2.slices(f)[..2] {
		print("{s.name}: {woff2.ranges(s.chars)[..12]}…")
	}
	// latin: U+20-7e, U+a…
	// latin-ext: U+100-2ba, U…
}
```

A browser loads the file of a slice when the page has a character of it. The
whole way to a page: [fonts for a page](#howto-page).

## Open one {#woff2.decode}

```mete
const std := @import("std")
const woff2 := @import("woff2")

fn main() -> ! {
	let small := try woff2.cut(std.font.regular(), ['A' as i64])
	let packed := woff2.encode(small)
	let back := try woff2.decode(packed, 10000000)    // at most 10 MB
	let f := try std.font.parse(back)
	print(f.glyph('A' as i64) != none)                // true

	let _ := woff2.decode("salom".bytes(), 1000) else |e| {
		print(woff2.describe(e))                      // not a WOFF2 file
		return
	}
}
```

## All there is {#woff2.items}

| Item | Does |
|---|---|
| `encode(bytes, index: 0)` | a font file as WOFF2 |
| `cut(f, chars)` | a font file with only some characters |
| `slices(f)`, `Slice` | a font's characters by script |
| `ranges(chars)` | characters as `unicode-range` has them |
| `decode(bytes, max_size)` | the font in a WOFF2 file, or an `Error` |
| `Error`, `describe(e)` | why it does not open |

`f` is std's `font.Font`, made by `std.font.parse`. `mete doc woff2` lists them
with their signatures.

## Next {#woff2.next}

- [Fonts for a page](#howto-page), [chosen characters](#howto-characters),
  [in a build](#howto-build), [fonts from strangers](#howto-untrusted).
- Exactly what each function does: [encode](#woff2-encode), [cut](#woff2-cut),
  [slices](#woff2-slices), [decode](#woff2-decode).
- [How it works](#internals-overview).
