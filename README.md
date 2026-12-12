# ST7789 UI Designer

A single-file, browser-based layout editor for ESP32 projects using
[nopnop2002/esp-idf-st7789](https://github.com/nopnop2002/esp-idf-st7789).

## Open

Double-click `index.html` (or serve the folder with any static server). There is
no build step. The page uses Google Fonts when online and falls back to system
fonts when it is not; everything else works offline.

## Typical workflow

1. Pick a display preset (or enter a custom width/height and LCD offsets).
2. Add widgets from the left panel, drag them into place, and edit them in the
   Properties panel.
3. Use **Copy C code** for the draw function, or switch to the **Full example**
   tab for init + font loading.
4. Paste the generated code into an ESP-IDF project that already includes the
   `st7789` component, then call the draw function after `lcdInit()`.

## Generated code notes

- The draw function uses `lcdFillScreen`, `lcdDrawFillRect`, `lcdDrawRect`,
  `lcdDrawLine`, `lcdDrawCircle`, `lcdDrawFillCircle`, `lcdDrawRoundRect`,
  `lcdDrawTriangle`, `lcdDrawArrow`, `lcdDrawFillArrow`, `lcdDrawPixel` and
  `lcdDrawString`.
- FontX glyphs are bottom-anchored in the library: a text widget at `Y` is
  emitted as `lcdDrawString(..., Y + baseline offset, ...)`. The offset defaults
  to 16 px for `ILGH16XB`, 24 px for `ILGH24XB` and 32 px for `ILGH32XB`; adjust
  it if you use a different FontX file.
- The default font path is `/fonts/ILGH16XB.FNT`, matching the repository's
  SPIFFS layout. If you mount SPIFFS at `/spiffs`, use e.g.
  `/spiffs/fonts/ILGH16XB.FNT`.
- `lcdDrawLine` is always 1 px on the device; the line-width slider only affects
  the on-screen preview.
- Arrow-head geometry follows the library implementation, where the base of the
  head sits at the start of the segment.
- Preview text uses a monospace approximation; the device renders the actual
  FontX glyphs.

## Layout files

**Export JSON** saves the display settings, code settings and widget list.
**Import JSON** restores them. The format is versioned (`version: 1`).
