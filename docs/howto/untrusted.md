# Fonts from strangers {#howto-untrusted}

Level: intermediate. Read first: [the guide](#woff2).

A site where people upload fonts gets damaged ones, and some made to do harm.

## Open them with a limit {#howto-untrusted.limit}

```mete
const woff2 := @import("woff2")

fn accept(upload: []u8) -> ?[..]u8 {
	// A font of more than 20 MB is not for a page.
	let font := woff2.decode(upload, 20000000) else |e| {
		print("refused: {woff2.describe(e)}")
		return none
	}
	font
}

fn main() {
	print(accept("not a font".bytes()) == none)
	// refused: not a WOFF2 file
	// true
}
```

`decode` never panics, whatever the bytes are, and what it makes is not larger
than the limit. While it works it holds the packed file, the tables and the
font: count on several times the limit.

## Is it a font? {#howto-untrusted.font}

`decode` puts the tables together again; it does not say that they are good.
`std.font.parse` looks at those that every font needs. Browsers look at more
before they draw with a font.

## Cut and pack {#howto-untrusted.cut}

`cut` and `encode` are safe with damaged TrueType fonts: tables whose places
do not fit are left as they are, and work that would grow without end is
stopped. Give them a limit of size first; the time they take grows with it.

A font with CFF outlines (OTF) is cut by std, and std of Mete 1.0.0-beta.4
panics on some that are damaged, such as one that says it has no glyphs. If
such uploads are possible, cut in a program of its own.
