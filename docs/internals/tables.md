# What `cut` does with each table {#internals-tables}

Level: advanced. Read first: [cut](#woff2-cut), [reach](#internals-reach).

| Table | Is |
|---|---|
| `cmap` | written anew, for the characters asked for |
| `glyf`, `loca` | the kept outlines, the others empty; `loca` of 32 bits |
| `CFF ` | cut by std, which empties glyphs in the same way |
| `gvar` | the variations of the kept glyphs |
| `GPOS` | [zeros for what is of others](#internals-kerning) |
| `hmtx` | width and space 0 for the others |
| `post` | version 3: no names of glyphs |
| `head` | says that `loca` is the long one |
| `DSIG`, `hdmx`, `VDMX`, `LTSH`, `PCLT`, `EBDT`, `EBLC`, `EBSC`, `FFTM`, `TTFA`, `meta` | left out |
| all others | as they are: `GSUB`, `GDEF`, `name`, `OS/2`, `HVAR`, `kern`, hints |

`GSUB` stays whole: it may speak of glyphs that are empty now, and none of them
can come up.

## Why numbers stay {#internals-tables.numbers}

To take glyphs out, every table that names glyphs would have to be written
anew: each of the many forms of GSUB, GPOS, GDEF, HVAR, and tables not known
here would be lost. With the numbers as they were, they are right as they are.
What it costs is the empty glyphs: 4 bytes in `loca` and 4 in `hmtx`, runs of
the same that Brotli makes nearly nothing of. In WOFF2 `loca` is not even
there.

## `cmap` {#internals-tables.cmap}

`runs` joins characters that follow each other and have glyphs that do. They
are written in format 4, which all readers know, and in format 12 as well when
a character is above U+FFFE. Format 4 tells its length in 16 bits, so it has
room for about 8,000 runs; with more there is format 12 alone.

## `hmtx` {#internals-tables.hmtx}

The last glyph with a width of its own gives its width to all after it, so that
one stays though its glyph may be empty.

## The file {#internals-tables.file}

`sfnt.file` puts the tables in the order of their names, each at a multiple of
4, with the check sums of each and of all. It is used for `decode` too.
