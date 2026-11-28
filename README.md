# Hissatsu Texture Maker

**Public build — v1.0.0** · by Enhanc3

A Windows desktop editor for hissatsu telops from **INAZUMA ELEVEN Victory Road**.
Build a telop from editable glyph layers, pick a preset style, choose a font,
and export crisp PNGs or SVGs. The PC build is a single self-contained EXE.

---

## Features

### Telop editing

- Multiple independent text parts, reorderable, with per-part visibility.
- Five layer types per part: Outer Glow, Drop Shadow (with solid Extrude mode),
  Outer Border, Inner Fill / Texture and Inner Border.
- Extra outer border ring and arbitrary effect layers.
- Per-part, per-word or per-glyph edit scope.
- Transform controls: size, centre, cap height, Y nudge, max width, tracking,
  kerning, space width, rotation, pivot, skew, scale X/Y, taper top/bottom.
- Randomisation: seed, rotation, offset, skew, scale, hue, saturation, value.
- Global image FX: hue, saturation, value, brightness, contrast, gamma, blur,
  sharpen, unsharp, glitch and chromatic aberration.
- Zero-centred sliders for directional values with negative ranges; Shift for
  fine decimal steps, Ctrl to snap in 10s, or type any value directly.
- Move/Hand tools, canvas guides and zoom controls.

### Presets

- Ten Featured presets: Purple Crunch, Burnt Ember, Misty Turquoise, Dull Snow,
  Muddy lains, Crispy Chip, Engulfed, Rainbow, Singularity and Anime.
- Element styles for Wind, Forest, Fire, Mountain and Void; plus Tactics, Keshin,
  Soul, Mixi Max, Awakening, Mode Change and Bond Transform.
- Hissatsu level-up LV1–LV5 and Keshin level-up LV2/LV3/LV4/LV5/LVMAX.
- Legacy colour styles.
- Style transfer from any preset without changing the text, with persistent
  include/exclude options and source-part selection.
- User presets: save, overwrite, export as `.telop.json` and import.
- Auto-generated rounded-square SVG icons for presets without a dedicated badge.

### Fonts and glyphs

- Built-in fonts including Reggae One and InazumaTelopsLegacy.
- 51 packaged custom fonts in the `Custom fonts` selector.
- Import TTF/OTF/TTC fonts; CFF/OTF outlines and TTC collections are supported.
- Font manager with Download all fonts to a chosen folder.
- Special-glyph palette: Common symbols, Roman numerals, Symbols, V/G/Kami
  Shinka flows, Evolution parts, English level up, Ligatures/letters,
  Superscript, Subscript, Accented letters and Isolated parts.
- Kami Shinka uses JP kanji with romaji labels; each can be added as its own
  correctly styled text layer.

### Rendering

- Live raster preview and optional SVG vector preview.
- CPU worker pool with up to 8 threads for parallel glyph/layer rendering.
- Threads selector: Auto / Off / 1–8, with automatic single-thread fallback.
- Preview scale up to 6×; export scale up to 8×.
- Detail textures upscaled 4× with Lanczos sharpening and bicubic sampling.

### Export

- PNG (full canvas), PNG (fit bounding box), SVG, textures, glyph-layers ZIP,
  sprite sheet, preset JSON and batch telop list.
- Export scale and area are configurable.

### Desktop

- One-file windowed EXE (WebView2 runtime required).
- Exports default to an `exports` folder beside the EXE, created automatically.
- Exports are sorted into `images`, `sprites`, `presets`, `csv`, `textures` and
  `exports` subfolders.
- Custom fonts are embedded in the EXE and also shipped beside it.

---

## Files

| File | Purpose |
| --- | --- |
| `HissatsuTextureMaker_Public.exe` | Standalone PC application |
| `HissatsuTextureMaker_Public.html` | Same app as a standalone HTML file |
| `custom_fonts/` | 51 packaged font files |
| `README.md` | This document |
| `CHANGELOG_v1.0.0.txt` | Feature summary for this version |

---

## Credits

Created by **Enhanc3**. Telop styles and font outlines are reconstructed for
personal, non-commercial use. Game content belongs to its respective owners;
not affiliated with any publisher.
