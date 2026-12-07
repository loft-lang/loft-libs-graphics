# `gpu_gl`, `gpu_vulkan`: input-method text over 63 bytes was read past a stack buffer on X11

## What was wrong

On Linux under X11, the key handler of both GPU backends looked up a key press's text with `Xutf8LookupString` into a 64-byte stack buffer and ignored the status the call returned. When an input method commits more than 63 bytes, Xlib answers `XBufferOverflow`: it writes nothing and returns the length the text needs. The handler then pushed that many bytes from the 64-byte buffer into the program's text-event queue, reading past the end of the buffer — up to the full committed length, which an input method decides — and delivering the stack contents to the program as typed text.

## Who could reach it and how

The X input method attached to a loft program's window on X11, or any process that can make that input method commit text into the window: typically something running in the same desktop session. Only programs that open a window through `gpu_gl` or `gpu_vulkan` (directly, or through a package that opens its window with them) on Linux/X11 have this handler.

## Cause in the code

The same code sat in two places: `gq_key` in `gpu_gl/c/gl_base.h` and `gv_x_key` in `gpu_vulkan/c/x11_host.h`. Each called `Xutf8LookupString(ic, e, buf, sizeof buf - 1, &sym, &status)`, then passed `buf` and the returned length `n` to the text-push function without checking `status`.

## Cure

Both handlers check `status`. On `XBufferOverflow` they allocate a buffer of the length Xlib asked for, look the text up again into it, and push from that buffer; if the second lookup still overflows, the text is dropped and the key press is still reported. The allocated buffer is freed before the handler returns.

Fixed in `loft-libs-graphics` commit `1cca065f97` (PR #126), published as `gpu_gl` `0.3.6` (`tag: gpu_gl-v0.3.6`, `2026-11-24`) and `gpu_vulkan` `0.2.4` (`tag: gpu_vulkan-v0.2.4`, `2026-11-24`). The C checks below landed on `main` in `1a283f6dfc` (PR #128), which also runs them under AddressSanitizer in `.github/workflows/sanitize.yml`.

## Tests that guard it

No `loft test` can reach this handler: it needs an X server with an input method that commits more than 63 bytes. The handlers are checked in C instead, against a stub `Xutf8LookupString` that answers `XBufferOverflow` as Xlib documents it, and both checks run under AddressSanitizer and UBSan in the "The X11 key text checks under AddressSanitizer" step of `.github/workflows/sanitize.yml` (on every push to `main` and every pull request that touches `gpu/`, `gpu_gl/`, `gpu_vulkan/`, `asan/` or the workflow).

- `gpu_gl/tests/x11_key_text.c` — `main` driving the real `gq_key`: committed text of 1, 62, 63, 64, 101 and 4999 bytes must reach the queue whole as one Text event after the KeyDown; an input method that overflows the second lookup too is asked exactly twice and its text is dropped with the key still reported. With the fix reversed, ASan reports a stack-buffer-overflow read in the 101-byte cell, and without ASan the 64-, 101- and 4999-byte cells and the never-fits cell fail.
- `gpu_vulkan/tests/x11_key_text.c` — the same checks against the real `gv_x_key`, with the same result when the fix is reversed.
