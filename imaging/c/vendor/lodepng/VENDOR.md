# lodepng, vendored

- Source: https://github.com/lvandeve/lodepng, commit `62aea78e516f0a0aed6844281f27a405f32cdf46`
  (2026-12-31).
- License: zlib (`LICENSE`, unchanged).
- Files: `lodepng.h` unchanged; `lodepng.c` is upstream's `lodepng.cpp` renamed, which lodepng
  documents as the way to build it as C.
- Changed in `lodepng.c`: a failed allocation is reported, as error 83 (`LodePNGBitWriter.error`,
  `bpmnode_sort`, `addLengthDistance`).
- SHA-256 of the upstream files: `lodepng.cpp`
  `7947e464fb5f1a9d4d0ae3ae56980397edc2bf60026b752c084ba4f328bb3867`, `lodepng.h`
  `dbf2d06c2a5e10d224fff778dc05ad7d30211eca0c300e59109de8e09fecb1d8`.
- Built through `../../imaging_png.c`, which sets `LODEPNG_NO_COMPILE_DISK` and
  `LODEPNG_NO_COMPILE_CPP` and includes `lodepng.c`: no file I/O and no C++, so the same source
  builds for the host, the C backend and both wasm targets.
