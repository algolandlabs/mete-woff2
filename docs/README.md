# mete-woff2: the documentation {#woff2-docs}

`woff2` writes and reads web fonts (WOFF2) in Mete, and cuts a font by
characters. It uses std and `mete-brotli`. The pages are written as those of
Mete are (its `docs/README.md`): sections have ids, and every `mete` block
without `.skip` is a program that `mete doc --test` runs.

## The pages {#woff2-docs.pages}

| Page | Read it when |
|---|---|
| [guide.md](guide.md) | you want all of it on one page, short |
| [howto/page.md](howto/page.md) | you serve a font to a web page, by script |
| [howto/characters.md](howto/characters.md) | you know which characters you need: a logo, digits, one language |
| [howto/build.md](howto/build.md) | a build makes the fonts: names, cores, what to keep |
| [howto/untrusted.md](howto/untrusted.md) | the font was given by a stranger |
| [woff2/encode.md](woff2/encode.md) | `encode`: exactly what it does |
| [woff2/cut.md](woff2/cut.md) | `cut`: what stays in the font and what goes |
| [woff2/slices.md](woff2/slices.md) | `slices`, `ranges`: which characters go where |
| [woff2/decode.md](woff2/decode.md) | `decode`: exactly what it does |
| [woff2/errors.md](woff2/errors.md) | a font or a file does not open |
| [woff2/limits.md](woff2/limits.md) | sizes, speed, and what is not here |
| [internals/overview.md](internals/overview.md) | you want to know how it is built |
| [internals/format.md](internals/format.md) | you want the file format, as the code names it |
| [internals/outlines.md](internals/outlines.md) | how outlines are taken apart and put together |
| [internals/reach.md](internals/reach.md) | how the glyphs a text may show are found |
| [internals/tables.md](internals/tables.md) | what `cut` does with each table |
| [internals/kerning.md](internals/kerning.md) | how kerning and marks are cut |
| [internals/testing.md](internals/testing.md) | you change anything |

## Checking {#woff2-docs.check}

    mete doc --check docs                          # ids, links, the list of the book
    TMPDIR=$PWD/tests/docs mete doc --test docs    # every block of the pages

`mete doc` runs a block in a temporary folder; `TMPDIR` puts that beside
`tests/docs/mete.toml`, where `@import("woff2")` is found.
