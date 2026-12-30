# `cut` {#woff2-cut}

Level: intermediate. Read first: [chosen characters](#howto-characters).

```text
woff2.cut(f: font.Font, chars: []i64) -> font.FontError![..]u8
```

A font file, TTF or OTF as `f` was, that shows `chars` as `f` does and no other
character. It is not packed: give it to [`encode`](#woff2-encode).

`chars` may be in any order, with some twice; those that `f` does not have are
passed over. With none at all the font is still whole, and shows nothing.

## Glyphs keep their numbers {#woff2-cut.numbers}

A glyph that is not needed is emptied, not taken out. So `glyph_count` is the
same, and a number of a glyph means the same in both:

```mete
const std := @import("std")
const font := std.font
const woff2 := @import("woff2")

fn main() -> ! {
	let f := font.regular()
	let g := try font.parse(try woff2.cut(f, ['V' as i64, 'A' as i64]))
	print(g.glyph_count == f.glyph_count)                            // true
	print(g.glyph('A' as i64) == f.glyph('A' as i64))                // true
	print(g.glyph('B' as i64) == none)                               // true
	print(font.measure(g, "AVA", 16.0) == font.measure(f, "AVA", 16.0))    // true
}
```

An empty glyph costs nearly nothing once packed.

## What stays {#woff2-cut.stays}

- The glyphs of the characters, and every glyph that substitutions (GSUB) can
  make of them: ligatures, small capitals, forms by place and by language.
- The parts of composite glyphs.
- Kerning and the places of marks, for these glyphs.
- Hints, the axes of a variable font and their variations.
- Names, licence, measures of the line.

## What goes {#woff2-cut.goes}

- The other outlines, their widths and variations.
- Names of glyphs (`post`).
- Tables of no use on a page: a signature, bitmaps and sizes in pixels for old
  screens, those of font editors.
- Variation sequences (format 14 of `cmap`), which choose another form of a
  character by one that follows it.

## Fonts kept whole {#woff2-cut.whole}

Where glyphs are made of glyphs in ways not followed here, all glyphs stay, and
only the characters are cut: layers of colour (`COLR`), `SVG`, mathematics
(`MATH`), Apple's and Graphite's own shaping (`morx`, `Silf`). Pictures in a
font (`sbix`, `CBDT`) stay all as well.

## Errors {#woff2-cut.errors}

`font.FontError`, for a font whose outlines are damaged: `Broken("loca", …)`
when they lie over one another, and what std says of CFF outlines.
