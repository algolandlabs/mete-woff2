# Fonts for a web page {#howto-page}

Level: beginner. Read first: [the guide](#woff2).

One file for each script, and a rule in CSS that says which characters it has.
The browser loads what the page needs.

## The program {#howto-page.program}

```mete {.skip}
const std := @import("std")
const fs := std.fs
const woff2 := @import("woff2")

fn main() -> ! {
	let f := try std.font.parse(try fs.read_file("Nunito.ttf"))
	let mut css := ""
	for s in woff2.slices(f) {
		let file := "nunito-{s.name}.woff2"
		try fs.write_file("public/{file}", woff2.encode(try woff2.cut(f, s.chars)))
		css = """
			{css}@font-face \{
				font-family: Nunito;
				font-display: swap;
				src: url(/{file}) format("woff2");
				unicode-range: {woff2.ranges(s.chars)};
			\}

			"""
	}
	try fs.write_file("public/fonts.css", css.bytes())
}
```

For Nunito (126 KB, 1,050 glyphs) this makes:

| Slice | Characters | File |
|---|---|---|
| the whole font as one WOFF2 | 938 | 41.9 KB |
| `latin` | 234 | 19.3 KB |
| `latin-ext` | 327 | 18.6 KB |
| `cyrillic` | 124 | 13.3 KB |
| `cyrillic-ext` | 115 | 14.4 KB |
| `vietnamese` | 110 | 9.3 KB |
| `rest` | 62 | 8.5 KB |

A page in English or Uzbek loads 19 KB, one in Russian 13 KB more. The files
together are larger than the whole: each has the tables that all need.

## Load the first one early {#howto-page.preload}

A browser finds out that it needs a font when it has the CSS and the page's
text. Tell it before, for the script the page is in, and no other:

```html
<link rel="preload" href="/nunito-latin.woff2" as="font" type="font/woff2" crossorigin>
```

`crossorigin` is needed even for a file of the same site.

## Several weights {#howto-page.weights}

Each weight is a font file of its own: do the same for each, with
`font-weight` in the rule. A variable font is one file for all of them; give
the range:

```css
@font-face {
	font-family: "DM Sans";
	font-weight: 100 1000;
	src: url(/dm-sans-latin.woff2) format("woff2");
	unicode-range: …;
}
```

Which axes it has: `std.font.axes(f)`. If the page uses one weight only, make a
font of it first: `std.font.instance(f, ["wght"], [400.0])` gives a font that
does not vary, for DM Sans about a third as large.

## Across two files {#howto-page.across}

A browser shapes the letters of each file apart. Between a letter of `latin`
and one of `latin-ext` there is no kerning, and no ligature. Google Fonts'
slices are the same in this. Where it matters, in a large heading, cut a file
of just [its characters](#howto-characters).

The alphabets of Uzbek, Kazakh, Kyrgyz and Tajik are whole in `cyrillic`, and
the `ʻ` and `ʼ` of Uzbek are in `latin`: no word of these is of two files.
