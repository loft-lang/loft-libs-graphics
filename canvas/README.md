<!--
Copyright (c) 2026 Jurjen Stellingwerff
SPDX-License-Identifier: LGPL-3.0-or-later
-->

# canvas — a 2D pixel canvas, PNG files and TrueType text for loft

## Install

```sh
loft install canvas
```

## Surface

A `Canvas` is a flat vector of packed `u32` pixels: it needs no window, no driver and no GPU,
so it runs under `loft test`, on every target, and answers questions about pixels.

```loft
use canvas;

cv = canvas::canvas(64, 48, canvas::rgb(20, 20, 30));
cv.fill_rect(8, 8, 20, 12, canvas::rgb(200, 60, 40));
cv.draw_line(0, 0, 63, 47, canvas::rgb(255, 255, 255));
cv.blend_pixel(10, 10, canvas::rgba(0, 0, 255, 128));   // composites; set_pixel replaces
font = canvas::load_font("ui.ttf") ?? return;
cv.draw_text(font, "score 12", 14.0, 2, 30, canvas::rgb(255, 255, 255));
cv.save_png("out.png");
```

- `Canvas` — `canvas(width, height, colour)`; `set_pixel` / `get_pixel` / `clear` /
  `blend_pixel` / `fill_rect` / `hline` / `vline` / `draw_rect` / `draw_line` / `draw_circle` /
  `fill_circle` / `fill_ellipse` / `draw_ellipse` / `draw_bezier` / `draw_aa_line` /
  `fill_triangle` / `fill_polygon` (a `vector<Coord>`); the resamplers `resize_lanczos` /
  `resize_bicubic`; `draw_text(font, …)`; `save_png`.
- Colours — `rgb`, `rgba`, `blend`, and `color_r` / `color_g` / `color_b` / `color_a` for the
  channels.
- `Font` — `load_font`, `measure`, `ascent`, `line_height`, `rasterize` (a `Glyph`'s coverage)
  and `rasterize_text`.

[`graphics`](../graphics/README.md) hands every one of these names on, beside a window that
draws on the GPU: a program that opens a window reaches them as `graphics::Canvas`, and one
that only paints pixels depends on `canvas` alone.

### Colours

A colour is one `u32` packed **0xAARRGGBB**, the same 32 bits on a 64-bit build and under
`--width 32` — build it with `rgba` / `rgb` rather than a hex literal, which leaves the alpha
byte at 0 (fully transparent).  `Canvas.data` is a flat, row-major `vector<u32>`, 4 bytes a
pixel: the pixel at (x, y) is `data[y * width + x]`.  Every solid primitive **stores** its
colour; only `blend_pixel` composites.  Span ends are **exclusive**, and a reversed span draws
nothing.

### Text

Fonts are read and rasterized in loft: a glyph's coverage is fontdue 0.9.3's, byte for byte, so
text looks the same on every target.  A relative path is read against the directory of the
program's main file (`source_dir()`).  A font declares how many records its tables hold; each
count is held to the bytes its table has, and a table whose count does not fit, or whose cmap
segments overlap, reads as empty, so a malformed font loads at once with fewer glyphs mapped
rather than reading past its own bytes.

`draw_text` makes only what falls on the canvas, so neither the size nor the length of a text sets
the memory it takes.  `rasterize` and `rasterize_text` make the whole bitmap, and their last
argument, `max_pixels` (67108864 when not given), is the most they make: a glyph over it answers
as a space does, no coverage and its advance, and a line over it answers its advance alone.

### Native code and targets

None: everything is loft, and PNG files are [`imaging`](../imaging/README.md)'s.  It answers
the same on the interpreter, `--native`, `--native-wasm` and in a page, and its tests pass in a
32-bit program (`width32`).

## Worked examples

The contracts a signature cannot state are demonstrated by running tests:
[tests/worked-examples.loft](tests/worked-examples.loft) — `@GFX-001` the alpha byte a hex
literal forgets, `@GFX-002` store versus composite, `@GFX-003` why `get_pixel`'s 0 is not a
bounds test, `@GFX-004` half-open spans that are never normalised, `@GFX-005` how `save_png`
picks RGB or RGBA off the pixels.

## Provenance

The canvas half of `graphics` up to 0.15, a package of its own since
[@PLN223](https://github.com/loft-lang/plans/issues/223); graphics 0.16 passes it on.
