# Errors {#woff2-errors}

Level: beginner. Read first: [the guide](#woff2).

## Of `decode` {#woff2-errors.decode}

| `woff2.Error` | When | What to do |
|---|---|---|
| `NotWoff2` | the file does not begin with `wOF2` | it may be a TTF, OTF or WOFF 1 |
| `Corrupt(why)` | something the format does not allow | the file is damaged: get it again |
| `TooLarge` | the font would be larger than `max_size` | refuse it, or ask with a larger limit |
| `Unsupported(what)` | a collection of fonts in one WOFF2 | hardly any page has one |

`describe(e)` makes a line of it for the user:

```mete
const woff2 := @import("woff2")

fn main() {
	print(woff2.describe(woff2.Error.NotWoff2))    // not a WOFF2 file
	print(woff2.describe(woff2.Error.TooLarge))    // the font is larger than the limit
}
```

`why` is for a person; do not compare it in a program, its words may change.

| `why` | What was read |
|---|---|
| `its length is not the one it tells` | the file was cut, or has something after it |
| `the directory` | a size or a name in the list of tables |
| `` `glyf` is there twice `` | a table that comes again |
| `` `loca` is not after its `glyf` `` | or is written in another way than it |
| `` `hmtx` is written in an unknown way `` | a table in a form that the format does not have |
| `the tables end too soon`, `the tables are shorter than they should be` | the packed part |
| what `mete-brotli` says | the packed part is no Brotli |
| `glyph 12`, `glyph 12 has no box`, `glyph 12 is empty and has a box` | an outline |
| `the outlines end too soon`, `the outlines are too long for a short loca` | the outlines all together |
| `` `hmtx` ``, `` `hmtx` needs outlines that are not there `` | the widths |

## Of `encode` {#woff2-errors.encode}

An empty result: the bytes are no font. `std.font.parse` says why.

## Of `cut` {#woff2-errors.cut}

std's `font.FontError`, with `std.font.describe` for a line:
[when](#woff2-cut.errors).
