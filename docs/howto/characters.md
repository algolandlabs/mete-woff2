# Only the characters you need {#howto-characters}

Level: beginner. Read first: [the guide](#woff2).

A logo, a clock, a heading in a second typeface: a few characters, and a file
of 5 to 20 KB, [whatever the font](#woff2-limits.few).

## The characters of a text {#howto-characters.text}

```mete
const std := @import("std")
const woff2 := @import("woff2")

fn characters(texts: []str) -> [..]i64 {
	let mut out: [..]i64
	for t in texts {
		for c in t {
			out.append(c as i64)
		}
	}
	out
}

fn main() -> ! {
	let f := std.font.regular()
	let small := try woff2.cut(f, characters(["Salom, dunyo!", "Привет, мир!"]))
	let g := try std.font.parse(small)
	print(g.glyph('ш' as i64) == none)      // true
	print(g.glyph('ы' as i64) == none)      // true
	print(g.glyph('П' as i64) == f.glyph('П' as i64))    // true
}
```

Characters may come twice and in any order. Do not forget the space, and that
a text changes: `İ` and `i` when CSS makes capitals (`text-transform`), quotes
and dashes that an editor puts in.

A character that the font does not have is passed over. To know them, ask
`f.glyph(c)`, which is `none` then.

## Ligatures come by themselves {#howto-characters.ligatures}

With `f` and `i`, the glyph of `fi` is kept, and so is every other form that
these characters can take: small capitals, old digits, a letter's form in a
word of Arabic. You ask for characters only: [how](#internals-reach).

## A script of your own {#howto-characters.script}

Take a slice and add to it. Here Latin letters with those of Turkish, in one
file:

```mete
const std := @import("std")
const woff2 := @import("woff2")

fn main() -> ! {
	let f := std.font.regular()
	let mut chars := woff2.slices(f)[0].chars.clone()
	for c in "ğĞıİşŞ" {
		if not chars.contains(c as i64) {
			chars.append(c as i64)
		}
	}
	chars.sort()
	print(woff2.ranges(chars).contains("U+11e-11f"))    // true
	let g := try std.font.parse(try woff2.cut(f, chars))
	print(g.glyph('ş' as i64) != none)                  // true
}
```

`ranges` wants its characters in order, `cut` does not. Leave these characters
out of the other files' `unicode-range`, or the rule that comes last in the CSS
wins.

## What the licence says {#howto-characters.licence}

A font cut is a font changed. Many licences allow it on a web page, some do
not; the Open Font License allows it, but a font with a Reserved Font Name must
then be called otherwise when you give it on. The font's `name` table, with its
licence, stays in the file.
