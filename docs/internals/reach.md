# Which glyphs a text may show {#internals-reach}

Level: advanced. Read first: [cut](#woff2-cut), [how it is built](#internals-overview).

A character has a glyph by `cmap`, but a text may show others: GSUB, the table
of substitutions, makes `fi` of `f` and `i`, or another form of a letter in
Arabic. `reached` finds all that may come of some glyphs.

## Until nothing is new {#internals-reach.rounds}

`Reach.keep` begins with the glyphs of the characters and glyph 0, which is
shown for what is missing. Then every subtable of GSUB is asked what it makes
of glyphs that are kept, and that is kept too. This goes on in rounds until one
adds nothing, for a ligature may be made of what another substitution made.

| Kind of lookup | Adds |
|---|---|
| 1, one for one | the other glyph |
| 2, one for several; 3, one of several | all of them |
| 4, ligatures | the ligature, when all its parts are kept |
| 5, 6, by context | nothing: the lookups they name are in the list by themselves |
| 7, another kind farther away | what that kind does |
| 8, from the end | the other glyph |

Every substitution is taken as possible: neither the feature (small capitals
that the page never asks for) nor the context is looked at. The cost is some
glyphs that are never shown.

Then the parts of composite glyphs are added (`parts`), and parts of parts.

## A font made to take long {#internals-reach.steps}

The table's lists say their lengths, and lists may lie over one another, so a
few kilobytes can ask for years of work. `steps` counts what is read. When
30 million are gone, all glyphs are kept, which is always right.
