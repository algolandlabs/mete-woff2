# mete-woff2

Web fonts (WOFF2) written in Mete, and a font cut by scripts, so that a page
loads only the letters it shows.

```mete
const woff2 := @import("woff2")

let f := try std.font.parse(bytes)
for s in woff2.slices(f) {                          // latin, cyrillic, ...
	let file := woff2.encode(try woff2.cut(f, s.chars))
	// @font-face { src: url(...); unicode-range: {woff2.ranges(s.chars)} }
}
```

No character is lost: what is in no script is the slice `rest`. A cut font
keeps its kerning, ligatures and the axes of a variable font: each glyph keeps
its number, and those not needed are empty (`cut.mete`, `reach.mete`,
`kerning.mete`).

| Font | File | Whole WOFF2 | latin | cyrillic |
|---|---|---|---|---|
| Noto Sans | 622 KB | 227 KB | 43 KB | 28 KB |
| Nunito | 126 KB | 43 KB | 19 KB | 13 KB |
| DM Sans (variable) | 239 KB | 90 KB | 74 KB | - |

A word whose letters are of two slices has no kerning between them: a browser
shapes each file's letters apart (so do Google's fonts).

## Checks

```sh
mete test
mete build --release tests/tool.mete -o out/tool
cp FONT.ttf out/; out/tool out/FONT.ttf out/FONT    # its slices beside it
python3 tests/page.py                                # then open out/check.html
```

The page draws each slice's letters with the font's file and with the slice,
and compares the pixels: 2574 of 2576 texts of four fonts are the same (the
two: Noto Sans's marks alone, with no letter under them).
