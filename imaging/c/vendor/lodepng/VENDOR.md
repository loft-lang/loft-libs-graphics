# lodepng, vendored

- Source: https://github.com/lvandeve/lodepng, commit `8a5a082d227601b58d8216d94bc26cca1632c990`
  (2026-12-31).
- License: zlib (`LICENSE`, unchanged).
- Files: `lodepng.h` unchanged; `lodepng.c` is upstream's `lodepng.cpp` renamed, which lodepng
  documents as the way to build it as C.
- Changed in `lodepng.c`: a failed allocation is reported, as error 83 (`LodePNGBitWriter.error`,
  `bpmnode_sort`, `addLengthDistance`).
- SHA-256 of the upstream files: `lodepng.cpp`
  `3cd64e55d7757527ae482df3cc3d284dff084142a961f34909550aba9c168863`, `lodepng.h`
  `5f556951498a1b4d4eb7c9ae0c43d5cff3743155369627c6ecaff8f87a607fcd`.
- Built through `../../imaging_png.c`, which sets `LODEPNG_NO_COMPILE_DISK` and
  `LODEPNG_NO_COMPILE_CPP` and includes `lodepng.c`: no file I/O and no C++, so the same source
  builds for the host, the C backend and both wasm targets.
