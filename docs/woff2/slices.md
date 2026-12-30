# `slices` and `ranges` {#woff2-slices}

Level: intermediate. Read first: [fonts for a page](#howto-page).

## `slices` {#woff2-slices.slices}

```text
woff2.slices(f: font.Font) -> [..]Slice
```

All the characters of `f` by script. A `Slice` has a `name` and its `chars`, in
order. No character is lost: what is in no script is in the last slice,
`rest`.

| Name | Holds |
|---|---|
| `latin` | the languages of western Europe, and Uzbek; digits, punctuation, €, ™, arrows |
| `latin-ext` | the other Latin letters: Polish, Turkish, Czech, phonetics; signs of money |
| `cyrillic` | Russian, Ukrainian, Belarusian, Bulgarian, Serbian, Uzbek, Kazakh, Kyrgyz, Tajik; № |
| `cyrillic-ext` | the other Cyrillic letters |
| `greek`, `greek-ext` | Greek; its letters with old accents |
| `vietnamese` | what Vietnamese has beside `latin` |
| `hebrew`, `arabic`, `devanagari` | these scripts, with the signs that join and part letters |
| `rest` | everything else |

```mete
const std := @import("std")
const woff2 := @import("woff2")

fn main() {
	for s in woff2.slices(std.font.regular()) {
		if s.name == "cyrillic" {
			print(s.chars.contains('ў' as i64))    // true
			print(s.chars.contains('A' as i64))    // false
		}
	}
}
```

- They come in the order of the table. A slice is there when the font has 12
  or more characters that belong to it alone; the few of another script that a
  font borrows, a `μ`, go to `rest`.
- A mark that several scripts put on their letters (U+0301) is in each of
  them. The rule that comes last in the CSS then wins, which does no harm:
  every file that has it draws it.
- The ranges are about those of Google Fonts. `cyrillic` has the letters of the
  languages of Central Asia, which are in `cyrillic-ext` there.
- Chinese, Japanese and Korean are not divided: their thousands of characters
  are all in `rest`. Such a font wants [slices of your
  own](#howto-characters), by how often a character is used.

## `ranges` {#woff2-slices.ranges}

```text
woff2.ranges(chars: []i64) -> str
```

`chars`, which must be in order and each there once, as `unicode-range` wants
them:

```mete
const woff2 := @import("woff2")

fn main() {
	print(woff2.ranges([0x20, 0x21, 0x22, 0x2bb]))    // U+20-22, U+2bb
}
```

It names what the font has and no more. So a browser does not load a file for a
character that is not in it, and takes the next font of `font-family`.
