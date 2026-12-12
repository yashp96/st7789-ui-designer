# ST7789 UI Designer

A single-file, browser-based layout editor for ESP32 projects using
[nopnop2002/esp-idf-st7789](https://github.com/nopnop2002/esp-idf-st7789).

## Open

Double-click `index.html` (or serve the folder with any static server). There is
no build step. The page uses Google Fonts when online and falls back to system
fonts when it is not; everything else works offline.

## Layout and scaling

The page uses a three-column layout (settings | preview | properties) that
collapses to a single column below 1180 px. Side panels keep their full height
and scroll internally, so controls are never clipped; the page itself only
scrolls on narrow screens. The preview canvas scales to fit the centre panel
and can be zoomed manually from 0.5× to 12×.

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
- Extra includes: the **Extra includes** box in the Codegen panel adds one line
  per entry to the top of the generated file, after `<stdio.h>`/`<string.h>` and
  before the FreeRTOS/driver includes. A bare name is wrapped in angle brackets
  (`driver/gpio.h` → `#include <driver/gpio.h>`); a line that already starts with
  `#include` is passed through unchanged. The list is saved with the layout JSON.

## Text widgets: label and value

Text widgets have two content modes, chosen in the properties panel:

- **Label** (default) keeps the literal string. Multiline text is emitted as one
  `lcdDrawString` per line, advancing `y` by the line height.
- **Value** makes the widget driven by a variable you own. The widget's initial
  text is what `draw_ui()` renders at boot; a setter function is emitted so you
  can push new values at runtime.

In value mode the properties panel adds:

- **Buffer size** (4–128, default 16). This is the size of the local buffer the
  setter formats into; strings are truncated to `size - 1` characters and are
  always NUL-terminated.
- **Setter name**. It becomes `ui_set_<name>` and only labels the function — no
  global variable is declared, so it never clashes with a variable of your own
  (it is still de-duplicated against the other value widgets in the layout).
- **Setter value type**: `string` (`const char *`), `int` or `float`.

Generated code for a value widget (FontX example):

```c
// draw_ui(): the widget's initial text, as typed in the designer
lcdDrawString(dev, fx16G, 20, 36, (uint8_t*)"24.6", WHITE);
// ... other widgets ...
lcdDrawFinish(dev); // one flush for the whole screen (no-op without framebuffer support)

// ---- value text setters ----
void ui_set_temp(TFT_t *dev, FontxFile *fx16G, float value) {
    char buf[16];
    static char last[16];
    static uint8_t initialized;

    snprintf(buf, sizeof(buf), "%.1f", value);
    // dirty rect: x=20..169, y=20..35 (150x16 px) — maximum footprint
    if (initialized && strcmp(buf, last) == 0) return;

    // erase the previous value's footprint
    lcdDrawFillRect(dev, 20, 20, 169, 35, rgb565(11, 16, 32));
    lcdDrawString(dev, fx16G, 20, 36, (uint8_t*)buf, WHITE);
    if (lcdIsFrameBuffer(dev)) {
        lcdDrawFinish(dev); // flush the framebuffer after a dynamic update
    }
    snprintf(last, sizeof(last), "%s", buf);
    initialized = 1;
}
```

Call the setter whenever the reading changes; the buffer is local, so it only
has to live for the duration of the draw call:

```c
ui_set_temp(dev, fx16G, sensor_temperature);
```

`string` setters take `const char *value` and copy with `strncpy`; `int` and
`float` setters format with `snprintf` (`%d`, `%.1f`). Because no global buffer
is declared, there is no size mismatch between your variable and the widget and
no state to keep in sync. In bitmap mode the setter calls `<font>_draw_string()`
instead of `lcdDrawString()` and takes no `FontxFile *` parameter.

**Dirty regions and erasing.** Every setter carries a maximum footprint
rectangle computed from the buffer capacity and the font metrics —
`(buffer size − 1) × (glyph width + gap) × scale` in bitmap mode, or
`(buffer size − 1) × 0.6 × font size` in FontX — so a shorter value can never
leave trailing digits. The rectangle is documented above each setter, e.g.
`// dirty rect: x=20..169, y=20..35 (150x16 px) — maximum footprint`. Before
drawing, the setter fills that rectangle with **Erase colour** (defaults to the
screen background; set it to the colour of the panel behind the widget when
text sits on a filled area). The strip is one line high: glyph height × scale
in bitmap mode, baseline offset in FontX. Rotated text (`Font direction` other
than horizontal) skips the erase, because `lcdDrawFillRect` cannot follow a
rotated baseline — for rotated widgets, keep the displayed value width stable
instead.

**No work when nothing changed.** Each setter keeps a `static` copy of the last
formatted string plus an `initialized` flag and returns before touching the
display when the new value is identical. Formatting is bounded (`snprintf` /
`strncpy` against the buffer size), so there is no heap use and no overflow.
Buffers are at least 16 bytes (`Buffer size` is clamped to 16–128), which keeps
the stack frame modest while leaving room for typical sensor strings.

**Flushing.** `draw_ui()` ends with a single `lcdDrawFinish(dev)`; the Full
example no longer calls it again, so there is exactly one full-screen flush.
A setter deliberately does not flush the whole framebuffer. If the project
exposes a partial-refresh helper — for example
`lcd_ui_flush_rect(dev, x1, y1, x2, y2)` declared in `project.h` — enter its
name in the **Partial refresh helper** field of the Codegen panel and it is
called with the dirty rectangle after the draw. The call is emitted only when
configured, so no application-specific helper is assumed; without it the
setter draws and waits for the next full refresh. Separately, in framebuffer
builds the setter ends with:

```c
if (lcdIsFrameBuffer(dev)) {
    lcdDrawFinish(dev); // flush the framebuffer after a dynamic update
}
```

so the change becomes visible immediately; in builds without a framebuffer
`lcdIsFrameBuffer()` returns false and nothing is flushed. The dirty rectangle
is clamped to the configured display size, so its maximum X/Y coordinates never
exceed `width − 1` / `height − 1` (e.g. a widget at x=230 on a 240 px panel
erases x=230..239 only).

**Erase width.** The strip's width is the **Erase width** property, defaulting
to the conservative maximum above; widening it covers longer values, narrowing
it saves erase area but risks leaving a tail if the new value is longer than the
old one. Erase height is always one line, so it never wipes neighbouring rows.
The erase colour should match the panel behind the text; on a plain background
the screen background is correct by default.

Two practical notes: `draw_ui()` still draws the initial literal, so call the
setter once after `draw_ui()` if you want the real variable's value on screen at
startup; and the setters are emitted after `draw_ui()`, so call them from a
function defined later in the file (e.g. `app_main`) or add a prototype.

## Bitmap font mode

Text widgets render with a plain 5×7-style bitmap table by default (see the
font table below). Switch **Rendering → FontX** on a text widget for SPIFFS fonts,
or stay on Bitmap and pick a larger face:

| Font | Glyph grid | Table type | Header |
| --- | --- | --- | --- |
| 5×7 (1×) | 5 × 7 px | `uint8_t [95][5]` | `font5x7.h` (the attached table) |
| 10×14 (2×) | 10 × 14 px | `uint16_t [95][10]` | `font10x14.h` |
| 15×21 (3×) | 15 × 21 px | `uint32_t [95][15]` | `font15x21.h` |

The 10×14 and 15×21 tables are nearest-neighbour enlargements of the same
5×7 design, generated in the page. Each column stores one bit per glyph row
(bit 0 = top row), so a 10×14 column needs 14 bits and a 15×21 column needs
21 — hence the wider integer types.

The generated draw function includes a `font5x7_draw_string()` (or
`font10x14_draw_string()` / `font15x21_draw_string()`) helper that reads
`<array>[ch - FONT5X7_START][col]`, tests the bits, and fills each lit pixel as
a `scale × scale` block with `lcdDrawFillRect()`. Only the fonts actually used
are emitted, and the corresponding `#include` lines are added.

**Header generation:** in bitmap mode the Properties panel has
**View / download header**. It shows the complete C header for the selected
font (macros, guard, table) and can copy or download it, so the generated
`#include "font10x14.h"` always matches the table the helper expects. The
header defines `FONT5X7_WIDTH/HEIGHT/START/COUNT` (or `FONT10X14_*`,
`FONT15X21_*`) and the array `font5x7` / `font10x14` / `font15x21`. The
`font5x7.c` file is not needed; the table lives in the header. This package
also ships `font10x14.h` and `font15x21.h`; the in-page generator produces the
same files, so either route works.

Scale and letter spacing still apply on top of any font; the enlarged fonts
simply let firmware use `scale = 1`.

Note on the supplied header: its `]` row comment ends with a backslash
(`// 92: \`), which splices the following line into the comment. That comments
out the `]` row and shifts every glyph after `]` by one row. The corrected
`font5x7.h` included in this package removes the trailing backslash; if you keep
your own copy, delete that character or change the comment to `// 92: backslash`.

## Layout files

**Export JSON** saves the display settings, code settings and widget list.
**Import JSON** restores them. The format is versioned (`version: 1`).
