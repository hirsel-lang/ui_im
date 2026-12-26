# hirsel.ai/font_atlas

Generate an R8 texture and binary tables for `ui_im.font` in pure Hirsel. The [ui_text.sdf](https://github.com/hirsel-lang/ui/tree/23d053e3497eb34ff66c271b638b1a4a187930b9/ui_text) library owns TrueType shaping, rasterization, ink spacing and packing. GPU clients that want raw placements, glyph metrics and kerning can use it directly. This adapter encodes the tables and writes the Hirsel asset. Only the generated data and the `ui_im.font` decoders are needed at runtime.

## Generate a Hirsel asset

From the repository root, build the tool into a directory containing your fonts. The example uses the static Inter 4.1 files from `extras/ttf`. Supply the fonts locally and retain their license with the distributed asset.

```sh
hirsel build font_atlas/generate --release -o "$FONT_DIR/generate"
cd "$FONT_DIR"
./generate type_atlas.hirsel medium Inter-Medium.ttf bold Inter-Bold.ttf
```

The first argument names the output. Each subsequent pair gives a lowercase face name and a path relative to the working directory. Include the output in the same Hirsel module as the code that decodes the tables.

```hirsel
let metrics = ui_im.font.decode_sdf_metrics(medium_metrics_bytes(), texture_id)?
let pairs = ui_im.font.decode_kern_pairs_packed16(medium_kerning_bytes())?
let pixels = type_atlas_r8()
```

Upload the pixels once at `TYPE_ATLAS_WIDTH` by `TYPE_ATLAS_HEIGHT`. Use the same texture ID for every face. The generated constants also expose cap and x heights in em, such as `MEDIUM_CAP_HEIGHT_EM` and `BOLD_X_HEIGHT_EM`.

## Use the library

Bind `hirsel.ai/font_atlas@0` from the `font_atlas` directory of this repository in an asset builder. Pass an ordered `List[Bytes]` of font files to `font_atlas.build(take fonts, options)`. The returned atlas contains `width`, `height`, `r8` and `faces` in input order. Each face supplies `metrics` (SDF1), `kerning` (packed16), heights and a source SHA-256. To embed the result, call `font_atlas.hirsel_source(atlas, names)`.

`font_atlas.defaults()` returns `ui_text.sdf.Options` with printable ASCII plus `°·×–—…←↑→↓`, 48 texels per em, 8× oversampling on each axis, a full distance range of 12 texels, a minimum ink gap of 0.03 em and 1024-wide shelves. Each scalar must shape to one available glyph. The tabular option enables `tnum` and checks uniform digit advances. The packed16 adapter requires sorted, unique BMP scalars. The shared baker accepts the full Unicode scalar range.
