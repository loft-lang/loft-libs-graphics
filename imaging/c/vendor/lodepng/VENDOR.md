# lodepng, vendored

- Source: https://github.com/lvandeve/lodepng, commit `18105343a86deef4c9f0a2d4892a4573257f11eb`
  (2026-12-07).
- License: zlib (`LICENSE`, unchanged).
- Files: `lodepng.h` unchanged; `lodepng.c` is upstream's `lodepng.cpp` renamed, which lodepng
  documents as the way to build it as C.  No other change.
- SHA-256 of the upstream files: `lodepng.cpp`
  `e57210f585149d639533ed2d5f816400b3924544c244c641eed9adace1db4220`, `lodepng.h`
  `0af6855efe5ae33fabc342c1a5dc7866c39be5e23b69518c9a2cc9155db0808a`.
- Built through `../../imaging_png.c`, which sets `LODEPNG_NO_COMPILE_DISK` and
  `LODEPNG_NO_COMPILE_CPP` and includes `lodepng.c`: no file I/O and no C++, so the same source
  builds for the host, the C backend and both wasm targets.
