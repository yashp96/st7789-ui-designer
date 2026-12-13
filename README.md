# ST7789 UI Designer

A single-file, browser-based layout editor for ESP32 projects using
[nopnop2002/esp-idf-st7789](https://github.com/nopnop2002/esp-idf-st7789).

## Disclaimer
This utility is purely made with help of AI.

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

- **Buffer size** (16–128, default 16). This is the size of the local buffer the
  setter formats into; strings are truncated to `size - 1` characters and are
  always NUL-terminated. The 16-byte floor keeps the stack frame small while
  leaving room for typical sensor strings.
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
    static char last[16] = "000000";

    snprintf(buf, sizeof(buf), "%.1f", value);
    if (strcmp(buf, last) == 0) return;
    // footprint: strlen(last) x 16 px (max 150 px wide)

    if (20 < 240) {
        int ew = (int)strlen(last) * 10;
        if (ew > 240 - 20) ew = 240 - 20;
        if (ew > 0) lcdDrawFillRect(dev, 20, 20, 20 + ew - 1, 35, rgb565(11, 16, 32));
    }
    lcdDrawString(dev, fx16G, 20, 36, (uint8_t*)buf, WHITE);
    if (lcdIsFrameBuffer(dev)) {
        lcdDrawFinish(dev); // flush the framebuffer after a dynamic update
    }
    snprintf(last, sizeof(last), "%s", buf);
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

**Erasing the old value.** The setter erases exactly the footprint of the
previously rendered value: `strlen(last) × one character advance` wide and one
line high — glyph height × scale in bitmap mode, baseline offset in FontX.
Because the width follows the previous string, a shorter reading always clears
the longer one and a longer reading draws over blank space, so no trailing
digits remain and the strip never extends past the text that was there. The
setter records the widget's initial text (the literal `draw_ui()` renders) as
`last`, so the first call erases that initial rendering too; there is nothing
to erase only when the initial text is empty. The strip is filled
with **Erase colour**, which defaults to the screen background; set it to the
panel colour when text sits on a filled area. Rotated text (`Font direction`
other than horizontal) skips the erase, because `lcdDrawFillRect` cannot follow
a rotated baseline — for rotated widgets, keep the displayed value width stable
instead. The per-setter comment records the bound, e.g.
`// footprint: strlen(last) x 16 px (max 150 px wide)`.

**Background.** A **Background** checkbox in value mode (and on labels) fills
the widget's cell behind the text. Labels fill exactly their text width; value
widgets fill a stable maximum-width cell so a changing value does not resize the
panel. The fill is emitted in `draw_ui()` before the glyphs and, in the setter,
before the new value is drawn, after the erase strip; the fill covers that strip,
so the erased area never shows as a lighter patch. The colour is
the **Background colour** picker; text is drawn on top of it.

**No work when nothing changed.** Each setter keeps a `static` copy of the last
formatted string and returns before touching the display when the new value
is identical — including on the first call, when it already matches the
initial text. Formatting is bounded (`snprintf` /
`strncpy` against the buffer size), so there is no heap use and no overflow.
Buffers are at least 16 bytes (`Buffer size` is clamped to 16–128), which keeps
the stack frame modest while leaving room for typical sensor strings.

**Flushing.** `draw_ui()` ends with a single `lcdDrawFinish(dev)`; the Full
example no longer calls it again, so there is exactly one full-screen flush.
A setter flushes only through a partial-refresh helper (e.g.
`lcd_ui_flush_rect(dev, x1, y1, x2, y2)` from `project.h`, entered in the
**Partial refresh helper** field) or, in framebuffer builds, via the trailing
guard:

```c
if (lcdIsFrameBuffer(dev)) {
    lcdDrawFinish(dev); // flush the framebuffer after a dynamic update
}
```

In builds without a framebuffer `lcdIsFrameBuffer()` returns false and nothing
is flushed. The erase rectangle is clamped to the configured display size, so
its coordinates never exceed `width − 1` / `height − 1` (a widget at x=230 on a
240 px panel erases x=230..239 only).

Two practical notes: `draw_ui()` still draws the initial literal, so call the
setter once after `draw_ui()` if you want the real variable's value on screen at
startup; and the setters are emitted after `draw_ui()`, so call them from a
function defined later in the file (e.g. `app_main`) or add a prototype.

## Progress bars

A progress bar is a single integer-driven widget. Its **Default value** slider
(plus **Min** and **Max** fields, defaulting to 0 and 100) sets what
`draw_ui()` renders at boot. The bar always fills from the left edge: the fill
rectangle is inset by one pixel inside the border, and its width is
`round((x2 − x1 − 1) × (value − min) / (max − min))`, clamped to `0 … x2 − x1 − 1`.
The background, fill and border colours are configurable.

The generated code also emits one setter per visible bar, named
`ui_set_<setter name>` (the name defaults to a slugified widget name and is
de-duplicated across bars and value text widgets):

```c
void ui_set_batt(TFT_t *dev, int value) {
    if (value < 0) value = 0;
    if (value > 100) value = 100;
    int32_t bar_w = (int32_t)(214) * ((int32_t)value - 0) / 100;
    if (bar_w < 0) bar_w = 0;
    if (bar_w > 214) bar_w = 214;
    // dirty rect: x=12..227, y=176..194 (216x19 px)
    lcdDrawFillRect(dev, 12, 176, 227, 194, rgb565(17, 24, 39));
    if (bar_w > 0)
        lcdDrawFillRect(dev, 13, 177, 12 + bar_w, 193, rgb565(34, 197, 94));
    lcdDrawRect(dev, 12, 176, 227, 194, rgb565(100, 116, 139));
    if (lcdIsFrameBuffer(dev)) {
        lcdDrawFinish(dev); // flush the framebuffer after a dynamic update
    }
}
```

The setter takes an `int`, clamps it to `min..max`, recomputes the fill width
with `int32_t` arithmetic (so values below `min` cannot underflow), repaints the
bar’s background, fill and border, and flushes only in framebuffer builds. It
is not an incremental diff: the whole bar cell is redrawn, which is cheap and
guarantees no stale fill remains when the value shrinks. Call it whenever the
reading changes, e.g. `ui_set_batt(dev, battery_percent)`; `draw_ui()` already
shows the default value, so a startup call is optional. If a **Partial refresh
helper** is configured in Codegen, the setter also calls it with the bar’s
bounding rectangle before flushing.

## Circular gauges

A circular gauge is an arc of configurable radius, drawn with a track and an
overlaid value arc. The Properties panel exposes the center, radius, ring
thickness, start and end angles, default value, min/max, setter name, and separate
track/fill colours.
Angles are degrees clockwise from 3 o'clock; the sweep is `end − start`, and a
full circle is drawn when the two angles are equal. A negative sweep is wrapped
by adding 360°.

`draw_ui()` draws the full track arc and then the default value arc. Each visible
gauge also gets a setter:

```c
void ui_set_gauge_1(TFT_t *dev, int value) {
    if (value < 0) value = 0;
    if (value > 100) value = 100;
    ui_gauge_arc(dev, 120, 120, 40, -135.0f, 135.0f, rgb565(30, 41, 59), 240, 240, 6);
    float frac = (float)((int32_t)value - 0) / (float)100;
    if (frac > 0.0f)
        ui_gauge_arc(dev, 120, 120, 40, -135.0f, -135.0f + 270.0f * frac,
                     rgb565(34, 197, 94), 240, 240, 6);
    if (lcdIsFrameBuffer(dev)) {
        lcdDrawFinish(dev);
    }
}
```

The driver has no arc primitive, so the generated code includes a small
`ui_gauge_arc()` helper that approximates the arc with `lcdDrawLine()` segments
(60 per full turn) using `cosf()`/`sinf()` from `<math.h>`. The helper takes a
final `thick` argument: a ring of thickness *t* is stroked as *t* concentric
one-pixel rings, so the band grows inward from the configured radius. Thickness
is a 1–16 px integer (clamped to the radius), which keeps the repaint cost of
the setter bounded. Segment endpoints are clamped to the display bounds, so a
gauge placed partly off-canvas cannot produce wrapped `uint16_t` line coordinates. The helper is emitted only when at
least one gauge exists; ESP-IDF links the math library normally. The setter
redraws track and fill, so the arc shrinks cleanly when the value drops, and
optionally calls the configured partial-refresh helper with the gauge’s bounding
box.

On the canvas, click the drawn ring — not the empty centre — to select a gauge;
the clickable band follows the configured thickness. The Layers list also selects
it. Drag the rightmost handle to resize the radius (the thickness shrinks with
it if it would otherwise exceed the radius), or drag the ring itself to move the
gauge.

## Fill-circle LEDs

A filled circle is a simple static dot by default. Enable **Dynamic color**
(LED mode) in the Properties panel and the designer additionally emits:

```c
void ui_set_wifi_dot(TFT_t *dev, uint16_t color) {
    lcdDrawFillCircle(dev, 222, 17, 7, color);
    if (lcdIsFrameBuffer(dev)) {
        lcdDrawFinish(dev);
    }
}
```

The setter repaints the same circle with a new RGB565 colour; `0` turns the dot
off (a black fill), while `rgb565(r,g,b)` or a macro such as `RED` selects a
colour. Because the fill is opaque, repainting covers the previously drawn dot
without a separate erase. A partial-refresh helper, if configured, receives the
dot’s bounding box. Static dots emit no setter and keep their fixed colour.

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
