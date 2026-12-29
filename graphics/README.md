<!--
Copyright (c) 2026 Jurjen Stellingwerff
SPDX-License-Identifier: LGPL-3.0-or-later
-->

# graphics — windows, drawing on the GPU in passes, and the 2D canvas for loft

## Install

```sh
loft install graphics
```

## Surface

Everything is a value the program holds: a window, a shader, a material or a texture is closed
or deleted when its owner lets it go, and nothing is kept behind a number or a hidden "current"
window.  A draw is `pass.draw(mesh, material)`: everything it depends on is in the pass it is
drawn in and its two arguments.

```loft
w = open_window(800, 600, "game") ?? return;   // Window: the OS window and its device
s = w.shader(VERT, FRAG) ?? return;             // Shader: GLSL, its uniforms read from it
look = s.material();                            // Material: the shader's values, textures, state
look.set_vec4("uColour", 0.9, 0.5, 0.1, 1.0);
tri = w.upload([-0.5f, -0.5f, 0.0f, 0.5f, -0.5f, 0.0f, 0.0f, 0.5f, 0.0f], 3);
while w.poll() {
  for ev in w.events() {
    match ev {
      KeyDown { key, mods, repeat } => press(key),
      _ => {}
    }
  }
  {
    p = w.pass(rgb(20, 20, 30));                 // Pass: cleared, and ended with its block
    p.draw(tri, look);
    p.rect(10.0, 10.0, 200.0, 24.0, rgb(230, 128, 26));
  }
  w.present();
}                                               // the window closes here
```

- `Window` — `open_window` / `open_fullscreen` (and `_native`, `open_window_on(table, …)`),
  `poll`, `events()` (an `Event` per input: keys, text, mouse, wheel, touch, resize),
  `key_down` / `mouse_x` / `mouse_y` / `mouse_buttons`, `width` / `height`, `present`,
  `clear` (a pass of its own), `capture` (the frame as a `Canvas`), `refusals`, `close`.
- `Pass` — `w.pass(colour)` clears the window, `w.pass_keep()` keeps what it holds,
  `w.pass_into(target, colour)` / `w.pass_into_keep(target)` draw into a `Target`.  On it:
  `draw`, `draw_indexed`, `draw_instanced`, `draw_all` (a `GroupMeshes`), `viewport`,
  `scissor` / `no_scissor`, `clear`, and painting at pixel positions — `rect`, `image`,
  `sprite`, `sprite_at`, in call order over whatever the pass holds, so a HUD is never hidden
  behind 3-D (`blending(false)` replaces instead).  A pass ends with its value; one begun while
  another is open ends that one, whose later calls are refused.
- `Material` — `shader.material()`; `set_float` … `set_mat4`, `set_int`, `texture(sampler, t)`,
  and its fields `depth` (`Depth`), `blend` (`Blend::Alpha`, `Blend::Factors { source,
  destination }` with the `BLEND_*` factors), `cull`, `primitive` and `bias` — how far its
  depth moves towards the eye, for a decal drawn with `Depth::Test` over the face it lies on.
  Two materials of one shader share its pipelines and nothing else.
- `Shader` (`w.shader`, `w.shader_of` with sources for other backends), `GpuMesh` (`upload`,
  `quad`, `update`, `indices`, `instance_attrib` with an `InstanceBuffer`), `GroupMeshes` (a
  mesh in groups re-uploaded, and taken out, one at a time).
- `Texture` and `Target` are `gpu`'s own, handed on: `w.texture`, `w.depth_texture`,
  `w.texture_from(canvas)`, `w.load_texture(png)`, `w.text_texture`; `w.framebuffer(colour)`,
  `w.framebuffer_with_depth`, `w.depth_framebuffer` answer a `Target`.  `Sprites` (a sheet of
  sprites, `w.sprites`) is `gpu_paint`'s.
- The canvas half — `Canvas` and its primitives, `resize_lanczos` / `resize_bicubic`,
  `save_png`, `Font` (`load_font`, `measure`, `ascent`, `line_height`, `rasterize`), `rgb` /
  `rgba` — is the [`canvas`](../canvas/README.md) package, which graphics hands on
  (`pub use canvas::*`): `graphics::Canvas` and `use graphics::*;` reach it as before.  A
  program that only paints pixels can depend on `canvas` alone.

Under `use graphics;` alone a variant is qualified as `graphics::Depth.Test`, and one with
fields by its own name: `graphics::Factors { source: …, destination: … }`.

The 3-D maths, meshes and scenes are the [`mesh3d`](https://github.com/loft-lang/loft-libs-assets/tree/main/mesh3d)
package and glTF output is [`glb`](https://github.com/loft-lang/loft-libs-assets/tree/main/glb);
a program that wants them imports them itself (`use mesh3d::*;`, `use glb::*;`).

A guide: [docs/01-getting-started.loft](docs/01-getting-started.loft).

### Colours and the canvas

A colour is one `u32` packed **0xAARRGGBB**, the same 32 bits on a 64-bit build and under
`--width 32` — build it with `rgba` / `rgb` rather than a hex literal, which leaves the alpha
byte at 0 (fully transparent).  `Canvas.data` is a flat, row-major `vector<u32>`, 4 bytes a
pixel: the pixel at (x, y) is `data[y * width + x]`.  Every solid
primitive **stores** its colour; only `blend_pixel` composites.  Span ends are **exclusive**,
and a reversed span draws nothing.

### Text

Fonts are read and rasterized in loft: a glyph's coverage is fontdue 0.9.3's, byte for byte
(what graphics 0.9 drew with), so text looks the same on every target.

### Native code and targets

No native part of its own.  The canvas, fonts and text are loft; a window and everything drawn
in it go through [`gpu`](../gpu/README.md), on its OpenGL backend
([`gpu_gl`](../gpu_gl/README.md): OpenGL 3.3 on Linux and macOS, OpenGL ES 3 on Android, WebGL2
in a page).  Which machines open a window, and how each is tested, is that backend's to say.
Without a window — `--native-wasm`, Windows, a machine with no display — `open_window` answers
null, and the canvas, fonts and PNG output answer as everywhere.  In a page,
`browser/check.sh` draws every scene the desktop tests check and reads the input back, in
headless Chrome; the repository's `browser` workflow runs it.

A shader is GLSL 3.30 with its uniforms declared one by one, each on a line of its own:
`float`, `vec2`, `vec3`, `vec4`, `mat4`, `int`, `sampler2D`, and arrays of `vec3` and `vec4`.
Anything else (a `mat3`, a struct, a uniform with a value of its own) is refused by name when
the shader is made, and `w.shader(…)` answers null.

**On macOS** a window lives on the main thread, as AppKit requires.  The interpreter and the C
backend run the program there; a `--native` program runs on its own big-stack thread, and its
window work is sent to the main thread, which loft's native `main` keeps in its run loop (a loft
from 2026-10-31 on — an older one is told so, and `open_window` answers null).  The drawable is
in points, as the window's size is: on a Retina screen the frame is scaled up, not drawn at the
screen's pixel density.

**On Android** the window is the screen, whatever size `open_window` asks for: read it with
`width()` and `height()`.  Each finger is a `TouchBegin` / `TouchMove` / `TouchEnd` with its
pointer id, and the first is also mouse button 1, so a program written for the mouse works on a
touch screen.  While the app is in the background the window has nothing to draw on, and `poll`
waits until it is back, where a rotation arrives as a `Resize`; Back ends the app, and `poll`
then answers false.  It needs a loft whose C backend builds Android apps.

**The suite** opens a window wherever one is expected and fails when none opens: `DISPLAY` says
so on X11 (`xvfb-run -a -s '-noreset -screen 0 800x600x24'`), and on a Mac, where nothing in the
environment says whether a window server is reachable, `GRAPHICS_TEST_WINDOW=1` does.

### Other backends

`open_window` draws through OpenGL, and a shader given as GLSL (`shader`) is all it needs.
A program that also runs on Vulkan (and on Metal, once it carries that source) opens with
`open_window_native` — the backend the machine has, as `gpu_host` orders them — and gives
each shader its text for the backends that do not read GLSL:

```loft
// SPIR-V of VERT with FRAG (vertex), as graphics hands them on, written by gpu_vulkan/spirv.py: do not edit.
const VERT_SPV: text = `…`;
// SPIR-V of VERT with FRAG (fragment), as graphics hands them on, written by gpu_vulkan/spirv.py: do not edit.
const FRAG_SPV: text = `…`;

w = graphics::open_window_native(800, 600, "game") ?? return;
s = w.shader_of(VERT, FRAG, [gpu::source("spirv", VERT_SPV, FRAG_SPV)]) ?? return;
```

The GLSL stays the shader a program writes and reads: it names the uniforms, and
`gpu_vulkan/spirv.py FILE.loft` writes the two constants from it (`--check` in a CI run says
when one is behind).  Three things hold for such a shader, which OpenGL alone does not ask:

- **Its inputs are numbered in the order of the locations it wrote.**  So a mesh's per-copy
  inputs (`instance_attrib`) are declared at locations in the order of their offsets in a
  record, after the per-vertex ones.
- **A mesh gives every input the shader reads.**  OpenGL reads a missing one as zero; the
  others refuse the pipeline.  Draw a mesh without per-copy records with a shader that
  declares none.
- **A source is for one pair of stages.**  The block's layout comes from both stages'
  uniforms together, so a vertex stage reused with another fragment stage is marked again.

`GPU_HOST=gpu_vulkan` in the environment makes `open_window` open there, to run a program on
another backend without changing it.  `open_window_on(table, …)` opens through a table the
program names: `gpu_record::table()` runs every call with no display and writes it down
(`tests/recorded.loft`).  `w.backend()` names the backend, `w.refusals()` lists what it
refused.

Painting on a pass and sprite sheets are `gpu_paint`'s, whose shaders carry GLSL, SPIR-V and
Metal sources, so they draw on every backend `open_window_native` opens.  So does `Pass.clear`,
graphics' one shader of its own (a quad over the target, writing the far depth without a test).
A backend that refuses it leaves a line in `w.refusals()`.

## Moving from 0.15

0.16 is a declared break (`api_compatible_with = "0.16.0"`): a draw is `pass.draw(mesh,
material)`.  The window no longer holds a render state that calls switch: how a draw tests
depth, blends, culls and which shape its vertices make is its material's, the uniform values
are the material's too, and the frame is drawn in passes that end with their value.  A pass
cannot be left open or forgotten, and two draws with different state cannot leak it into each
other.

```toml
graphics = ">=0.16.0"     # loft.toml; then delete loft.lock and run `loft install`
```

In the table `w` is the `Window`, `s` a `Shader`, `look` a `Material` (`s.material()`), `m` a
`GpuMesh`, `t` a `Texture`, `p` a `Pass`.

| 0.15 | 0.16 |
|---|---|
| `w.clear(c);` … draws … `w.swap();` | `{ p = w.pass(c);` … draws … `}` `w.present();` |
| `w.enable(GL_DEPTH_TEST)`, `w.disable(…)`, `w.depth_write(on)` | `look.depth = Depth::TestWrite` (the start), `Depth::Test`, `Depth::Write`, `Depth::Off` |
| `w.blend(BLEND_SRC_ALPHA, BLEND_ONE_MINUS_SRC_ALPHA)` | `look.blend = Blend::Alpha`, or `Blend::Factors { source: …, destination: … }` |
| `w.cull(face)` | `look.cull = Cull::Back` / `Cull::Front` |
| `s.set_float(name, v)` … `s.set_mat4`, `s.set_int` | the same on a material: each material of a shader keeps its own values |
| `m.draw(w, s, t)` | `look.texture("uTex", t);` once, then `p.draw(m, look)`: a texture is named by its sampler |
| `m.draw_mode(w, s, DRAW_LINES)` | `look.primitive = Primitive::Lines;` `p.draw(m, look)` |
| `m.draw_indexed(w, s, mode)`, `m.draw_instanced(w, s, records, copies)` | `p.draw_indexed(m, look)`, `p.draw_instanced(m, look, records, copies)` |
| `group_meshes(stride, mode)`, `set.draw_all(w, s)` | `group_meshes(stride)`, `p.draw_all(set, look)` |
| `w.render_to(fb)` … `w.render_to_window()` | `{ p = w.pass_into(target, colour);` … `}`; `w.pass_into_keep(target)` keeps what it holds |
| `w.viewport(…)`, `w.scissor(…)` | `p.viewport(…)`, `p.scissor(…)`, `p.no_scissor()` |
| `painter = w.painter();` `painter.rect(w, …)`, `.image(w, t, …)`, `.sprite(w, sheet, …)` | `p.rect(…)`, `p.image(t, …)`, `p.sprite(sheet, …)` |
| `sheet.draw(w, mvp, index)` | `p.sprite_at(sheet, mvp, index)` |
| `graphics::Texture`, `graphics::Framebuffer` | `gpu::Texture` and `gpu::Target`, handed on as `graphics::Texture` and `graphics::Target` |
| `w.enabled(cap)`, `w.ready()`, `w.settled()`, `w.drawn()` | none: a pass begins from its material's state |
| `GL_*`, `DRAW_*` | `Depth`, `Blend`, `Cull`, `Primitive`; `BLEND_*` stays, for `Blend::Factors` |

**The canvas is a package of its own.**  `Canvas`, `Font`, `Glyph`, the colour helpers and the
primitives are [`canvas`](../canvas/README.md); graphics hands them on, so a program that uses
them through graphics changes nothing.  A library that only paints pixels (`drawing`, `text2d`)
depends on `canvas` and no longer on the window code.

**A decal** lies on a face without fighting it for the depth: a material with `depth =
Depth::Test`, a blend and `bias = 1` is drawn after the face, and wins wherever the face is
not hidden by something nearer (`gpu`'s `State.bias`).

## Moving from 0.14

0.15 is a declared break (`api_compatible_with = "0.15.0"`): every colour is a `u32`.  `rgba`,
`rgb`, `get_pixel` and `blend` answer one; every call that takes a colour (`canvas`,
`set_pixel`, `clear`, `blend_pixel`, the lines, rectangles, circles, ellipses, curves,
triangles and polygons, `draw_text`, `Window.clear`, `text_texture`) takes one; `color_r`,
`color_g`, `color_b` and `color_a` read one and answer the channel as an `integer`.  A colour
held in an `integer` or an `i64` still passes, unchanged, when it lies in 0 ..= 0xFFFFFFFF;
one outside reads 0 (loft's checked narrowing into a `u32`), where 0.14 kept its low 32 bits.
A literal needs no `l` any more where a `u32` is expected:

```loft
sky: u32 = 0xFF336699;       // was: sky: i64 = 0xFF336699l;
w.clear(0xFF000000);         // was: w.clear(0xFF000000l);
```

## Moving from 0.13

0.14 is a declared break (`api_compatible_with = "0.14.0"`).  The window draws through `gpu`
and holds its own state in loft — what `enable`, `blend`, `cull`, `viewport` and `scissor`
said, and the frame being drawn — where 0.13 kept it out of sight in C.  So a call that reads or
changes that state has the window in its hand, and nothing that changes is `const`:

```toml
graphics = ">=0.14.0"     # loft.toml; then delete loft.lock and run `loft install`
```

In the table `w` is the `Window`, `s` a `Shader`, `m` a `GpuMesh`, `t` a `Texture`, `p` a
`Painter`.

| 0.13 | 0.14 |
|---|---|
| `fn f(w: const Window, …)` that draws, clears or switches | `fn f(w: Window, …)` |
| `fn f(s: const Shader, …)` that calls `s.set_*` | `fn f(s: Shader, …)`: a shader's uniform values are its own state |
| `m.draw(s)`, `m.draw_mode(s, mode)`, `m.draw_indexed(s, mode)` | `m.draw(w, s)`, `m.draw_mode(w, s, mode)`, `m.draw_indexed(w, s, mode)` |
| `t.bind(0);` `s.set_int("uTex", 0);` `m.draw(s)` | `m.draw(w, s, t)`; a second texture follows it.  A draw is given the textures its shader samples, in the order the shader declares its samplers |
| `m.indices(list)` | `m.indices(w, list)` |
| `m.instance_attrib(records, location, components, stride, offset)` | `m.instance_attrib(location, components, offset)`: the layout of a record, declared once |
| `m.draw_instanced(s, copies)` | `m.draw_instanced(w, s, records, copies)`; a fifth argument is the float the first record starts at |
| `set.draw_all(s)` | `set.draw_all(w, s)` |
| `p.rect(x, …)`, `p.image(t, x, …)`, `p.sprite(sheet, x, …)` | `p.rect(w, x, …)`, `p.image(w, t, x, …)`, `p.sprite(w, sheet, x, …)` |
| `sheet.draw(mvp, index)` | `sheet.draw(w, mvp, index)` |
| `fb = w.framebuffer();` `fb.attach(colour);` `fb.attach(depth)` | `w.framebuffer(colour)`, `w.framebuffer_with_depth(colour, depth)`, `w.depth_framebuffer(depth)` |
| A framebuffer that dies while drawn into: the window is drawn into again | Say so: `w.render_to_window()` |
| `w.capture()` while drawing into a framebuffer | It reads the window and ends the drawing into the framebuffer: `w.render_to(fb)` again to go on |
| `w.point_size(n)` | The vertex shader writes `gl_PointSize` |
| `w.line_width(n)`, `w.finish()` | None |

Unchanged: `open_window`, `poll`, `events`, `key_down`, the mouse, `clear`, `swap`, `enable`,
`disable`, `blend`, `cull`, `depth_write`, `viewport`, `scissor`, `w.shader`, `w.upload`,
`w.quad`, the textures' own calls, `render_to`, `w.painter`, `w.sprites`, and the whole canvas
and text half.

**Why a draw names its window.**  A mesh cannot find its window by itself: a window put into a
record is copied, and anything that named the one it was made from would go on naming that.  So
the state is passed in the open, as `gpu` passes its device.

## Moving from 0.11

0.12 is a declared break (`api_compatible_with = "0.12.0"`) and needs a loft whose `u32` holds
all 32 bits.  `Canvas.data` is a `vector<u32>` and `Glyph.coverage` a `vector<u8>`, so a
canvas takes half the memory and a glyph an eighth.  Reading a pixel is unchanged: it widens to
`integer`.  A program that WRITES `data` directly, or passes it where a `vector<integer>` is
expected, changes:

```loft
d = &cv.data;
d[i] = rgba(r, g, b, a) & 4294967295;   // was: d[i] = rgba(r, g, b, a);
```

The mask says the colour fits in 32 bits; `set_pixel` and every drawing call do it for you.

## Moving from 0.9

Every release from 0.5.0 to 0.9.12 is deprecated: its native part is a Rust crate, which loft
no longer builds.  A program whose `loft.toml` or `loft.lock` holds one of them does not
install, and `loft install` says so.  It moves by asking for the current line and resolving
again:

```toml
graphics = ">=0.16.0"     # loft.toml; then delete loft.lock and run `loft install`
```

That crosses five declared breaks: 0.10 (below), 0.12, 0.14, 0.15 and 0.16 (the sections
above).  The tables below give each 0.9 call its 0.13 form; the sections above then take it to
0.16.

**What changed in 0.10.**  0.9 kept one hidden window and gave out numbers: a shader, a mesh,
a texture and a font were each an `integer`, and `gl_delete_*` freed them.  From 0.10 each is a
value the program holds (`Window`, `Shader`, `GpuMesh`, `Texture`, `Framebuffer`, `Font`,
`Painter`, `Sprites`, `GroupMeshes`), every call is a method on the value it acts on, and a
value is freed when its owner lets it go.  A call that could fail answers null instead of 0 or
false: `open_window(…) ?? return`.

In the tables `w` is the `Window`, `s` a `Shader`, `m` a `GpuMesh`, `t` a `Texture`, `fb` a
`Framebuffer`, `p` a `Painter`, `f` a `Font`, `cv` a `Canvas`.

| 0.9, the window and its input | 0.13 |
|---|---|
| `gl_create_window(width, height, title)` → `boolean` | `open_window(width, height, title)` → `Window?` |
| `gl_create_fullscreen_window(title)` | `open_fullscreen(title)` → `Window?` |
| `gl_destroy_window()` | `w.close()`, or let `w` go |
| `gl_poll_events()` | `w.poll()` |
| `gl_next_event()` and `gl_event_key()`, `gl_event_x()` … | `for ev in w.events() { match ev { KeyDown { key, mods, repeat } => …, _ => {} } }` |
| `gl_key_pressed(key)` | `w.key_down(key)` |
| `gl_mouse_x()`, `gl_mouse_y()`, `gl_mouse_button()` | `w.mouse_x()`, `w.mouse_y()`, `w.mouse_buttons()` |
| `gl_mouse_wheel()` | the `Wheel { delta, x, y }` event |
| `gl_window_width()`, `gl_window_height()` | `w.width()`, `w.height()` |
| `gl_clear(color)`, `gl_swap_buffers()`, `gl_finish()` | `w.clear(color)`, `w.swap()`, `w.finish()` |
| `gl_screenshot(width, height, path)` | `w.capture().save_png(path)`, before `w.swap()` |
| `gl_set_fullscreen(on)` | none: a window is opened windowed or over the whole screen |

| 0.9, the render state | 0.13 |
|---|---|
| `gl_enable(cap)`, `gl_disable(cap)` | `w.enable(cap)`, `w.disable(cap)`; `w.enabled(cap)` reads it |
| `gl_blend_func(src, dst)` | `w.blend(src, dst)` |
| `gl_cull_face(face)`, `gl_depth_mask(write)` | `w.cull(face)`, `w.depth_write(write)` |
| `gl_viewport(x, y, w, h)`, `gl_scissor(x, y, w, h)` | `w.viewport(x, y, width, height)`, `w.scissor(x, y, width, height)` |
| `gl_line_width(width)`, `gl_point_size(size)` | `w.line_width(width)`, `w.point_size(size)` |

| 0.9, shaders and meshes | 0.13 |
|---|---|
| `gl_create_shader(vertex, fragment)` → `integer` | `w.shader(vertex, fragment)` → `Shader?` |
| `gl_use_shader(program)` | none: a draw names its shader, and `set_*` reaches the shader it is called on |
| `gl_set_uniform_float(program, name, v)` and `_int`, `_vec2`, `_vec3`, `_vec4`, `_mat4` | `s.set_float(name, v)`, `s.set_int`, `s.set_vec2`, `s.set_vec3`, `s.set_vec4`, `s.set_mat4` |
| `gl_upload_vertices(data, stride)` → `integer` | `w.upload(data, stride)` → `GpuMesh` |
| `gl_draw(vao, count)` | `m.draw(s)`: every vertex of the mesh |
| `gl_draw_mode(vao, count, mode)` | `m.draw_mode(s, mode)` |
| `gl_upload_indices(vao, list)` + `gl_draw_elements(vao, count, mode)` | `m.indices(list)` + `m.draw_indexed(s, mode)` |
| `gl_update_buffer(vbo, data)` | `m.update(data)` |
| `gl_upload_instance_buffer(data)` | `w.instances(data)` → `InstanceBuffer`; `update(data)` on it |
| `gl_instance_attrib(vao, ivbo, location, components, stride, offset)` | `m.instance_attrib(instances, location, components, stride, offset)` |
| `gl_draw_instanced(vao, count, copies)` | `m.draw_instanced(s, copies)` |
| `gl_draw_fullscreen_quad()` | `q = w.quad();` once, then `q.draw(s)` |
| `gl_delete_shader`, `gl_delete_vao` | none: the value is freed when its owner lets it go |
| `group_vbos_new(stride, mode)` | `group_meshes(stride, mode)` → `GroupMeshes` |
| `group_vbos_upsert(set, key, verts, …)` | `set.upsert(w, key, verts, min_x, min_z, max_x, max_z)` |
| `group_vbos_draw_all(set)`, `group_vbos_destroy(set)` | `set.draw_all(s)`; let `set` go |

| 0.9, textures and framebuffers | 0.13 |
|---|---|
| `gl_upload_canvas(cv.data, cv.width, cv.height)` → `integer` | `w.texture_from(cv)` → `Texture` |
| `gl_load_texture(path)` | `w.load_texture(path)` → `Texture?` |
| `gl_create_color_texture(width, height)`, `gl_create_depth_texture(width, height)` | `w.texture(width, height)`, `w.depth_texture(width, height)` |
| `gl_texture_subimage(tex, x, y, w, h, data)` | `t.put(x, y, cv)` |
| `gl_texture_filter(tex, nearest)`, `gl_generate_mipmap(tex)` | `t.filter(nearest)`, `t.mipmaps()` |
| `gl_bind_texture(tex, unit)` | `t.bind(unit)` |
| `gl_create_framebuffer()` | `w.framebuffer()` → `Framebuffer` |
| `gl_framebuffer_texture(fbo, attachment, tex)` | `fb.attach(t)`: a depth texture becomes the depth buffer, a colour texture the colour |
| `gl_bind_framebuffer(fbo)`, `gl_bind_framebuffer(0)` | `w.render_to(fb)`, `w.render_to_window()` |
| `gl_delete_texture`, `gl_delete_framebuffer` | none: the value is freed when its owner lets it go |

| 0.9, the painter, sprites and text | 0.13 |
|---|---|
| `create_painter_2d(screen_w, screen_h)` → `Painter2D` | `w.painter()` → `Painter?`, sized to the window; `p.resize(width, height)` after a `Resize` |
| `draw_rect_at(painter, x, y, w, h, r, g, b, a)` | `p.rect(x, y, w, h, r, g, b, a)` |
| `draw_texture_at(painter, tex, x, y, w, h)` | `p.image(t, x, y, w, h)` |
| `create_sprite_sheet(atlas, cols, rows, painter_vao(painter))` | `w.sprites(atlas, cols, rows)` → `Sprites?` |
| `draw_sprite_at(sheet, painter, x, y, w, h, index)` | `p.sprite(sheet, x, y, w, h, index)` |
| `draw_sprite(sheet, mvp, index)` | `sheet.draw(mvp, index)` |
| `gl_load_font(path)` → `integer`, 0 when it fails | `load_font(path)` → `Font?` |
| `gl_measure_text(font, content, size)` | `f.measure(content, size)` |
| `gl_text_height(font, size)`, `gl_font_ascent(font, size)` | `f.line_height(size)`, `f.ascent(size)` |
| `create_text_texture(font, content, size, color)` → `integer` | `w.text_texture(f, content, size, color)` → `Texture` |
| `draw_text(cv, font, content, size, x, y, color)` | `cv.draw_text(f, content, size, x, y, color)` |

**What left graphics.**  Sound (`audio_*`, `sfx_*`) is the `audio` package.  The scene renderer
(`Renderer`, `create_renderer`, `upload_scene`, `render_frame`, `render_loop` and its PBR and
shadow shaders) is gone with the `scene` module: meshes and scenes are
[`mesh3d`](https://github.com/loft-lang/loft-libs-assets/tree/main/mesh3d), and a program
draws them with its own shader.

**A path is the program's.**  `load_font` and `load_texture` read a relative path against the
directory of the program's main file (`source_dir()`), as 0.9 did.

## Worked examples

The contracts a signature cannot state are demonstrated by running tests
(@PLN141), in the canvas package: [canvas/tests/worked-examples.loft](../canvas/tests/worked-examples.loft) —
`@GFX-001` the alpha byte a hex literal forgets, `@GFX-002` store versus
composite, `@GFX-003` why `get_pixel`'s 0 is not a bounds test, `@GFX-004`
half-open spans that are never normalised, `@GFX-005` how `save_png` picks RGB
or RGBA off the pixels.

## Provenance

Part of the loft-libs-graphics chunk — loft's
[library extraction plan](https://github.com/loft-lang/loft/blob/main/doc/claude/lib_plans/12-library-extraction/README.md).
0.10's object API and C shim: [@PLN208](https://github.com/loft-lang/plans/issues/208).
0.16's passes and materials, and the canvas split: [@PLN223](https://github.com/loft-lang/plans/issues/223).
