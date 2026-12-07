# `graphics`: a TrueType composite glyph that fans out kept the rasteriser busy for hours

## What was wrong

A TrueType composite glyph is built from component glyphs, and a component may itself be a composite. The outline walk capped the nesting at 32 levels but not the number of components, so a glyph that names the same component twice at every level names 2^30 outlines within the cap. A generated 1.4 KB font built that way (each of glyphs 1..31 is two copies of the next) kept `rasterize('A', 16)` busy past a 60-second deadline; left alone it ran for hours.

## Who could reach it and how

Anyone who supplies a font file that a loft program loads with `graphics::load_font` and then draws text with (`rasterize`, `rasterize_text`, or a package that draws text through them).

## Cause in the code

`graphics/src/graphics.loft` (`tt_outline`) recursed into every component of a composite glyph, stopping only when `depth` reached 32. The total number of outlines one glyph enters was not counted.

## Cure

`graphics/src/graphics.loft` counts the outlines one glyph enters, its components and theirs included, and stops at `TT_OUTLINE_BUDGET` (256); real composites (an accented letter, a ligature) enter a handful. The count passes down the recursion as a `&integer` started at 0 in `raster_glyph`, so the `Outliner` record that other packages read keeps its layout. A glyph past the budget draws the part walked so far.

Fixed in `loft-libs-graphics` commit `1cca065f97` (PR #126), published as `graphics` `0.14.4` (`tag: graphics-v0.14.4`, `2026-11-24`).

## Tests that guard it

- `graphics/tests/font_composite_budget.loft` — `test_a_composite_that_fans_out_is_walked_within_a_budget`: loads the fixture `graphics/tests/fonts/composite-fanout.ttf` (the 1.4 KB fan-out font above), rasterises `'A'` at 16 and checks that a non-empty glyph comes back. With the budget the call answers in about 0.35 s; without it the same call ran past a 60-second deadline.
