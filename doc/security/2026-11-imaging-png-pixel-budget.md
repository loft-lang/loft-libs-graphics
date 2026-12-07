# `imaging`: a PNG's stated size decided how much memory the decode took

## What was wrong

A PNG names its own width and height in its header, and `png()` decoded whatever size the file stated. A few kilobytes of file can state billions of pixels: an 8 KB PNG stating 8000 x 8000 (1-bit grey) took 790 MB at its peak in a compiled program, held three times over — the decoder's RGBA buffer, the copy of it into a vector, and the `Image` built from that.

## Who could reach it and how

Anyone who supplies an image file that a loft program opens with `imaging`'s `file(path).png()`.

## Cause in the code

`imaging/c/imaging_png.c` (`ip_decode`) handed the bytes straight to lodepng's `lodepng_decode32`, which sizes its output buffer from the stated width and height. `imaging/src/imaging.loft` (`load_png`) then copied that buffer into a `vector<u8>` sized for it and appended one `Pixel` per pixel to the `Image`. Nothing compared the stated size with anything before the memory was taken.

## Cure

`imaging/c/imaging_png.c` reads the stated size with `lodepng_inspect` first (`ip_within`) and refuses the file, before anything is allocated for its pixels, when width x height is over a budget, either dimension is zero, or the budget is not positive. `png()` gains a `max_pixels` parameter whose default is 67,108,864 pixels (8192 x 8192); a file over the budget answers `null`, as any file that does not decode does. The README says so. An image inside the budget still costs its three copies; that is the library's shape, not something a file can push past the budget.

Fixed in `loft-libs-graphics` commit `1cca065f97` (PR #126), published as `imaging` `0.5.6` (`tag: imaging-v0.5.6`, `2026-11-24`).

## Tests that guard it

- `imaging/tests/worked-examples.loft` — `test_a_decode_has_a_pixel_budget` (`@IMG-006`): the 8 KB fixture `imaging/tests/fixture-declares-8193x8192.png`, one pixel column past the default budget, answers `null`; an ordinary image loads, loads again with a budget of exactly its size, is refused with one pixel less, and a budget of 0 admits nothing. Without the fix the fixture decodes and the first assertion fails.
