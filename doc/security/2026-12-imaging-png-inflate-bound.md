# `imaging`: a PNG's data was inflated without a limit

## What was wrong

A PNG states its width and height, and its pixels are stored compressed. `png()` held the stated size to a budget, but then unpacked the data in full before comparing it with that size. A 1 MB file that states one pixel could hold data that unpacks to 1 GiB: `png()` made the gigabyte, saw that it did not fit, and answered `null`.

## Who could reach it and how

Anyone who supplies an image file that a loft program opens with `imaging`'s `file(path).png()`. The result was memory and time spent on a small file, enough to end a program that has little memory. The unpacked data did not reach the program.

## Cause in the code

`ip_decode` in `imaging/c/imaging_png.c` left the decoder's own limit on unpacked data (lodepng's `max_output_size`) at 0, which means no limit. The pixel budget described in [2026-11-imaging-png-pixel-budget.md](2026-11-imaging-png-pixel-budget.md) looks at the header only.

## Cure

`ip_decode` computes how many bytes the image in the header takes unpacked (`ip_data_size`: a filter byte for each row, rows filled up to whole bytes, and the seven passes of an interlaced image) and gives the decoder that number as its limit. Data that would unpack further stops there and the file answers `null`, as any file that does not decode does. 140 ordinary PNGs of every colour type and depth decoded to the same bytes as before.

Fixed in `loft-libs-graphics` commit `90edf0ddcb` (PR #149), published as `imaging` `0.6.2` (`tag: imaging-v0.6.2`, `2026-12-10`).

## Tests that guard it

- `imaging/tests/16-inflate-bound.loft` — `test_a_one_pixel_png_inflating_to_a_gigabyte_answers_at_once` — a file of 1 MB that states one pixel answers `null` within 250 ms; the old code took more than a second.
- `imaging/tests/16-inflate-bound.loft` — `test_the_same_block_cut_to_one_pixel_decodes` — the control: a file with one pixel's data decodes.
