# Kerning and marks {#internals-kerning}

Level: advanced. Read first: [the tables](#internals-tables).

GPOS says how glyphs stand by each other, and in a font with good kerning it is
as large as the outlines. `kerning.cut` puts zeros in the place of all it says
of glyphs that are not kept. Nothing moves, so no offset in the table changes;
zeros pack to nearly nothing.

## What is cut {#internals-kerning.what}

| Kind of lookup | Form | What becomes zeros |
|---|---|---|
| 2, pairs | 1, by glyph | the pairs with a glyph that is not kept |
| 2, pairs | 2, by class | the rows and columns of classes with no kept glyph |
| 4, 5, 6: marks on letters, ligatures, marks | 1 | the points of letters and ligatures that are not kept; the marks' put to 0, 0 |
| 3, letters joined at points | 1 | nothing |
| 9, another kind farther away | | what that kind does |
| 1, 7, 8 | | nothing: they are small |

A list of pairs is searched by halves, so it cannot have zeros in the middle:
`pack` moves the kept pairs together and lowers their number. The room left
behind is zeros.

Class 0 is that of every glyph that is not named, and counts as kept.

## Shared parts {#internals-kerning.shared}

Tools that make fonts let several places point to one part, a list of pairs or
a point, also from different subtables. So nothing is changed while the table
is read:

- `sets` has every list of pairs, and whether any first glyph that uses it is
  kept. They are packed at the end.
- `mark` notes each piece as used by a kept glyph (`live`) or by another
  (`dead`). At the end the dead pieces become zeros where they are not live.

Without this, a subtable that has no kept glyph would take the kerning of
another one along.

## Points of marks {#internals-kerning.points}

A letter that is not kept gets 0 for the place of its point, which means none.
A mark must have one, so for a mark only the coordinates become zeros, and the
number of the point's form stays. A form 0 would be an error, and a browser that
checks the table would refuse the font.

## When it does not fit {#internals-kerning.fits}

A part outside the table, or a list with another size of pairs at the same
place, sets `fits` to false, and so does a table that takes more than 30
million `steps`. Then the table is given back as it was: larger, and right.
