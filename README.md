# hirsel.ai/ui_im

Zero-allocation immediate-mode UI, HUD, and menu builder for Hirsel. Emits a flat, little-endian binary draw list (`Bytes`) of clipped quads, indices, and draw commands for a 2D UI render pass.

## Modules

- `ui_im`: Core types (`Rect`, `Color`, `WidgetId`, `Anchor`, `InputState`, `Theme`, `DrawCommand`, `DrawChannel`, `DrawList`, `UiContext`), stable 64-bit FNV-1a ID hashing, frame lifecycle (`begin_frame`, `end_frame`, `hit_test`, `clicked_widget`), and open-addressed persistent widget state.
- `draw`: Packed binary draw-list encoder/decoder, exact axis-aligned scissor clipping with proportional UV interpolation, command batching, explicit layering draw channels (`reserve_channels`, `split_channels`, `set_channel`, `merge_channels`), 2D primitives (`push_quad`, `rect_filled`, `rect_stroke`, `rect_textured`, `progress_bar`, `line_segment`, and the one-quad antialiased `ring` and `circle_filled`), and zero-allocation ASCII number formatters.
- `font`: Signed-distance text (Chris Green, "Improved Alpha-Tested Magnification for Vector Textures and Special Effects", SIGGRAPH 2007) with documented binary metrics and kerning codecs (`SdfKernTable`, `SdfTextStyle`), deterministic pairwise kerning, tracking, and centered tabular digits (`measure_sdf_styled_bytes`, `draw_sdf_styled_bytes`), plus a built-in public-domain 8×8 ASCII bitmap font (`0x20..=0x7E`) and 128×64 RGBA8 atlas generator.
- `layout`: Anchored rectangles, row/column containers, nested scissor clip stack, and persistent vertical scroll regions.
- `widgets`: Labels (bitmap, SDF, and styled SDF), panels, buttons, toggles, sliders, and virtualized row-range calculation.
- `hud`: Generic HUD and menu builders — killfeed, squad list, sortable virtualized scoreboard for any caller-supplied row count, uniform and per-arm crosshairs (`crosshair`, `crosshair_arms`, `validate_crosshair_arms`, `validate_crosshair_arms_config`) that skip zero-sized arms cleanly, compass, theme-derived and styled minimap frames (`minimap_frame`, `minimap_frame_styled`, `MinimapStyle`), settings menu, and debug overlay with frame-time graphs. `hud.minimap_frame` and `hud.minimap_frame_styled` take an optional `MinimapTexture` (texture id and caller tint) and a list of vector `MinimapShape`s (`MinimapRect`, `MinimapLine`) in the markers' coordinates, which they map onto the minimap rect and clip to it.

## Packed Draw-List Binary Format

All multi-byte fields are **little-endian**. Coordinates are in screen-space pixels with origin `(0, 0)` at the top-left corner, `+x` right, `+y` down.

A frame produces three contiguous byte buffers on `DrawList` (`vertices`, `indices`, `commands`) that may be uploaded directly to GPU buffers, or packed into one contiguous `Bytes` blob via `draw.pack_draw_list`.

### 1. Frame Envelope Header (`32` bytes, optional via `draw.pack_draw_list`)

| Offset | Size | Type | Field | Description |
|---:|---:|---|---|---|
| `0` | 4 | `u32` | `magic` | `0x314D4955` (ASCII `"UIM1"`) |
| `4` | 4 | `u32` | `version` | `1` |
| `8` | 4 | `u32` | `index_format` | `1` (`u32` indices) |
| `12` | 4 | `u32` | `vertex_count` | Number of vertices (`vertices` length = `vertex_count * 24`) |
| `16` | 4 | `u32` | `index_count` | Number of indices (`indices` length = `index_count * 4`) |
| `20` | 4 | `u32` | `command_count` | Number of commands (`commands` length = `command_count * 32`) |
| `24` | 4 | `f32` | `viewport_w` | Viewport width in pixels |
| `28` | 4 | `f32` | `viewport_h` | Viewport height in pixels |

Payload immediately following offset `32`:
1. `vertices`: `vertex_count * 24` bytes
2. `indices`: `index_count * 4` bytes
3. `commands`: `command_count * 32` bytes

### 2. Vertex Record (`24` bytes)

| Offset | Size | Type | Field | Description |
|---:|---:|---|---|---|
| `0` | 4 | `f32` | `pos_x` | Screen-space X in pixels |
| `4` | 4 | `f32` | `pos_y` | Screen-space Y in pixels |
| `8` | 4 | `f32` | `uv_x` | Normalized texture U in `[0.0, 1.0]` |
| `12` | 4 | `f32` | `uv_y` | Normalized texture V in `[0.0, 1.0]` |
| `16` | 4 | `u32` | `color` | Packed `RGBA8` (`byte 16 = R`, `17 = G`, `18 = B`, `19 = A`) |
| `20` | 4 | `u32` | `flags` | Bits `0..1`: `pipeline_mode`; bits `2..15`: `0`; bits `16..31`: `u16` unsigned 8.8 fixed-point SDF `screen_px_range` (`0` for non-SDF). Ring quads (mode `3`): bits `2..31` are the radius's `f32` bits `2..31` |

### 3. Index Record (`4` bytes)

- `u32` little-endian vertex index.
- Every quad emits 4 vertices (`top-left`, `top-right`, `bottom-right`, `bottom-left`) and 6 indices (`base+0, base+1, base+2, base+0, base+2, base+3`).

### 4. Draw Command Record (`32` bytes)

| Offset | Size | Type | Field | Description |
|---:|---:|---|---|---|
| `0` | 4 | `u32` | `first_index` | Start offset into the index buffer (in indices, not bytes) |
| `4` | 4 | `u32` | `index_count` | Number of indices to draw |
| `8` | 4 | `u32` | `texture_id` | `0` = solid white pixel, `1` = built-in 8×8 bitmap font atlas, `>= 2` = caller texture/SDF atlas |
| `12` | 4 | `u32` | `pipeline_mode` | `0` = solid/textured, `1` = SDF text, `2` = bitmap text, `3` = ring |
| `16` | 4 | `f32` | `clip_x` | Scissor rectangle left (pixels) |
| `20` | 4 | `f32` | `clip_y` | Scissor rectangle top (pixels) |
| `24` | 4 | `f32` | `clip_w` | Scissor rectangle width (pixels, `>= 0`) |
| `28` | 4 | `f32` | `clip_h` | Scissor rectangle height (pixels, `>= 0`) |

Consecutive quads sharing `(texture_id, pipeline_mode, clip)` are automatically coalesced into one draw command. Every emitted vertex is guaranteed to lie inside its command's scissor rectangle.

### 4b. Draw Channels

`draw.split_channels(mut ctx, count)` splits subsequent draw calls into `count` ordered layering channels (`0 .. count - 1`). Call `draw.set_channel(mut ctx, ch)` to route geometry to a specific channel (for example, drawing foreground content on channel `1` to measure its height, then drawing a content-sized background panel on channel `0`). `draw.merge_channels(mut ctx)` (also called automatically by `ui_im.end_frame`) merges all channels into `ctx.draw_list` in ascending channel order and coalesces compatible adjacent commands across channel boundaries. Call `draw.reserve_channels(mut ctx, max_channels, index_cap, cmd_cap)` before a frame loop to keep channel splitting and merging under `bound bytes 0`.

### 5. Ring quads (`pipeline_mode = 3`)

`draw.ring(mut ctx, center, inner_r, outer_r, inner_color, outer_color)` emits one quad, the square `center ± (outer_r + 1)` clipped like `rect_filled`. Its `uv` is the vertex offset from `center` in pixels. Vertices 0 and 2 carry `inner_color` and `inner_r`, vertices 1 and 3 `outer_color` and `outer_r`. At a pixel centre's distance `d = length(uv)` the shader blends linearly from `inner_color` at `inner_r` to `outer_color` at `outer_r` in RGBA8 space, like interpolated vertex colours. It scales alpha by `clamp(0.5 + outer_r - d, 0, 1) * clamp(0.5 + d - inner_r, 0, 1)`, and the inner factor is 1 when `inner_r` is 0. `draw.circle_filled(mut ctx, center, r, color)` is `ring` with `inner_r = 0`. `hirsel.ai/gfx` 1.2.0 `shaders/ui_im.slang` implements the vertex and pixel stages, and `common.slang`'s `ui_ring` is the pixel function for UI fragment shaders that pair with its `vs_ui`.

## SDF Font Metrics Binary Format

Use the separate [font_atlas](font_atlas/README.md) package to generate an R8 texture, metrics and kerning from local TrueType files at build time.

Caller-supplied signed-distance font atlases follow Chris Green (SIGGRAPH 2007): the atlas stores normalized signed distance where `0.5` is the glyph edge and `distance_range` is the full spread in atlas texels. In the fragment shader, decode `px_range = f32(flags >> 16) / 256.0`, compute `w = 0.5 / max(px_range, 1.0)`, and evaluate `alpha = smoothstep(0.5 - w, 0.5 + w, sample_sd)`.

### Header (`44` bytes, little-endian)

| Offset | Size | Type | Field |
|---:|---:|---|---|
| `0` | 4 | `u32` | `magic` (`0x31464453`, ASCII `"SDF1"`) |
| `4` | 4 | `u32` | `version` (`1`) |
| `8` | 4 | `u32` | `glyph_count` |
| `12` | 4 | `u32` | `reserved` (`0`) |
| `16` | 4 | `f32` | `atlas_width` |
| `20` | 4 | `f32` | `atlas_height` |
| `24` | 4 | `f32` | `em_size` |
| `28` | 4 | `f32` | `line_height` (em-units) |
| `32` | 4 | `f32` | `ascent` (em-units) |
| `36` | 4 | `f32` | `descent` (em-units) |
| `40` | 4 | `f32` | `distance_range` (atlas texels) |

### Glyph Record (`40` bytes each, sorted ascending by `codepoint`)

| Offset | Size | Type | Field |
|---:|---:|---|---|
| `0` | 4 | `u32` | `codepoint` (Unicode scalar value) |
| `4` | 4 | `f32` | `u0` |
| `8` | 4 | `f32` | `v0` |
| `12` | 4 | `f32` | `u1` |
| `16` | 4 | `f32` | `v1` |
| `20` | 4 | `f32` | `bearing_x` (em-units) |
| `24` | 4 | `f32` | `bearing_y` (em-units) |
| `28` | 4 | `f32` | `width` (em-units) |
| `32` | 4 | `f32` | `height` (em-units) |
| `36` | 4 | `f32` | `advance` (em-units) |

### SDF Kerning Table (`"KRN1"`) & Tabular Digits

`font.encode_kern_table` / `font.decode_kern_table` encode a 16-byte little-endian header (`magic = 0x314E524B` `"KRN1"`, `version = 1`, `pair_count`, `0`) followed by `pair_count` sorted 12-byte records (`left: u32`, `right: u32`, `delta_em: f32`). `font.decode_kern_pairs_packed16` also decodes compact 8-byte `(left << 16 | right): u32, delta_em: f32` tables. `font.measure_sdf_styled_bytes` and `font.draw_sdf_styled_bytes` apply pairwise kerning, em tracking, and optional `tabular_digits` (uniform ASCII digit `'0'..'9'` advance centered inside each digit's cell with digit kerning suppressed).

The SDF1 decoder prepares the widest positive ASCII digit advance once per face. With `font.sdf_tabular_style(size)`, missing digits still occupy that width. The default is 0.5 em if no digit has a positive advance. Set `style.tabular_advance_em` to a finite positive value for a custom cell. A caller using the face default can leave the field at zero.

Both kerning decoders and `font.new_kern_table(pairs)` sort the pairs and keep the last occurrence of each key. ASCII lookups use a presence mask and a starting index for each group of 64 right-hand scalars. A table containing ASCII pairs reserves 256 such blocks (4 KiB of payload). Other scalars use full-width binary search. Measuring and drawing allocate nothing with a pre-sized context.

When constructing `SdfFontMetrics` directly, use `glyphs: font.sdf_glyph_table(take glyphs)` with records sorted by codepoint. For an already sorted pair list, `font.sorted_kern_table(take pairs)` preserves the records as supplied, including duplicates. A repeated key disables the index so lookup selects the same record as binary search. Read the records through `font.sdf_glyphs(metrics)` and `font.kern_pairs(table)`. To change them, replace the whole glyph table or kerning table so its derived data changes with it. The wire formats contain only the original records and headers.

## Built-in 8×8 Bitmap Font Atlas

`font.bitmap_atlas_rgba8(mut out)` writes a `128×64` RGBA8 texture (`32,768` bytes) containing the 95 printable ASCII glyphs (`0x20..=0x7E`) arranged in a `16` column × `6` row grid of `8×8` cells (`index = byte - 0x20`). Upload it once as `TEXTURE_BITMAP_FONT` (`1`).

Sample `PIPELINE_BITMAP_TEXT` with nearest minification and magnification,
clamp-to-edge addressing and mip level zero. The UVs cover the full 8×8 tile.
Use integer framebuffer origins at native scale and 2× so each output pixel
samples exactly one bitmap texel. SDF and other textures keep their own samplers.

## Zero-Allocation Per Frame

Preallocate `UiContext` via `ui_im.new_context(...)` (or `ui_im.reserve_context(...)`), preallocate caller scratch buffers (`scratch_order: List[u32]` for `hud.scoreboard`, `packed_out: Bytes` for `draw.pack_draw_list`), and pass borrowed `Bytes` slices for labels. After one warm-up frame, full HUD and scoreboard frames run under `bound bytes 0`.

## Native widget input

Pass key-down edges for Tab and Enter. Call `begin_frame_with_shift` with Shift
sampled at the Tab edge for reverse traversal. Buttons, toggles, and sliders
participate in clipped draw order. Tab wraps, and focus moves to the first
remaining control if the focused control disappears. Enter activates buttons
and toggles. Left and Right change a focused slider by one percent of its range.

A pointer release activates the widget that owned the press if it is still
topmost at the release point. Releasing outside it, losing the pressed control,
or pressing Escape cancels the action. Read `clicked_widget` after
`end_frame` for the activation from that frame. Button and toggle return
values deliver the completed activation on the next frame, after all overlap
and clipping are known. Supply stable, distinct widget IDs across frames.
