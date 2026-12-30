# Testing {#internals-testing}

Level: advanced. Read first: [how it is built](#internals-overview).

```sh
mete test                                      # all tests, some seconds
mete fmt --check .
mete doc --check docs
TMPDIR=$PWD/tests/docs mete doc --test docs    # the programs in these pages
mete doc --undocumented .                      # every pub item has a comment
```

The tests use the font that std has in it, Noto Sans, cut to a few letters: a
debug build takes long to pack a whole one. A mistake that is mended gets a
test that failed before.

## The tool {#internals-testing.tool}

`tests/tool.mete`, from the package's root. No fonts are in the repository;
take some of your own, TrueType, CFF and variable ones.

```sh
mete run --release tests/tool.mete -- check FONT...
mete run --release tests/tool.mete -- fuzz 1 FONT...
mete run --release tests/tool.mete -- slices FONT OUTDIR
```

`check` packs each font, opens it, and compares the outline and the width of
every glyph, and the size with the one that the file tells. Then it cuts every
slice and compares the outline of each of its characters, and 200 texts of its
letters set by std. It ends with 1 at the first difference.

`fuzz` changes bytes in the tables of the fonts, mostly where their lists are
told, and cuts what still is a font; and it changes WOFF2 files, in the
directory and in what is packed, and opens them. It looks for a panic, and
tells the longest cut: more than some tenths of a second is a loop that a font
sets the length of. The number is the seed. Fonts of about a hundred
kilobytes take some tens of seconds.

`slices` writes the files and what each weighs and takes.

## Against others {#internals-testing.others}

After a change of a writer, ask readers that are not ours. None of them is
needed to use the package.

| Program | Shows |
|---|---|
| `ots-sanitize`, OpenType Sanitizer | whether a browser takes the font: Chrome and Firefox check fonts with it. Try the WOFF2 files and the cut fonts |
| fontTools | the tables and outlines of a WOFF2 file, to compare with the font's; WOFF2 files to try `decode` with, `hmtx` packed too |
| HarfBuzz (`hb-shape`) | the same texts set with the font and with a slice |

In a text of letters with marks, HarfBuzz may choose another way to the same
picture: where the font has a letter with two marks as one glyph and the slice
does not, it puts the marks on. Compare texts whose letters, joined and taken
apart, are all in the slice.
