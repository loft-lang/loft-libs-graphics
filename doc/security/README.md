<!--
Copyright (c) 2026 Jurjen Stellingwerff
SPDX-License-Identifier: LGPL-3.0-or-later
-->
# Security write-ups

Each finding fixed in this repository is written up here once its fix has been installable
for a week ([SECURITY.md](https://github.com/loft-lang/loft/blob/main/SECURITY.md)): what was
wrong, who could reach it and how, the cause, the cure, and the tests that guard it.  Each of
those tests names its write-up.  `sec#N` is the number a finding had while it was private;
the reviews below cite findings by it.

| sec# | Write-up | Published issue |
|---|---|---|
| 26 | [`imaging`: a PNG's stated size decided how much memory the decode took](2026-11-imaging-png-pixel-budget.md) | [loft-libs-graphics#136](https://github.com/loft-lang/loft-libs-graphics/issues/136) |
| 32 | [`graphics`: a TrueType composite glyph that fans out kept the rasteriser busy for hours](2026-11-graphics-composite-glyph-fanout.md) | [loft-libs-graphics#137](https://github.com/loft-lang/loft-libs-graphics/issues/137) |
| 48 | [`gpu_gl`, `gpu_vulkan`: input-method text over 63 bytes was read past a stack buffer on X11](2026-11-x11-input-method-text-overread.md) | [loft-libs-graphics#138](https://github.com/loft-lang/loft-libs-graphics/issues/138) |
| 83 | [`imaging`: a PNG's data was inflated without a limit](2026-12-imaging-png-inflate-bound.md) | — |
