# `sb` helpers

`import sb_runtime as sb` is already in every form file. These are the helpers **you** call. The rest of `sb` is used by generated `form1_ui.py` / `main.py`.

## `sb.show_form(name)`

Show another form. `name` is the form **Name** in the designer (`"Form2"`), not the file name.

```python
def btn_settings_click(e):
    sb.show_form("Settings")
```

The first time a form is shown it is built and `form_load()` runs. Every time it is shown, `form_show()` runs if you wrote it. Forms keep their state while hidden.

If the name is wrong you get: `ValueError: no form named ...`.

See [Forms and navigation](form.md).

## `sb.current_form()`

Returns the name of the form on the display (`"Form1"`), or `None` before the first form is shown.

```python
print("now showing", sb.current_form())
```

## `sb.set_image(img, path, w=None, h=None)`

Show a picture file that is already on the board in an Image control.

```python
sb.set_image(ui.img1, "logo.png")
sb.set_image(ui.img1, "other.png", 120, 120)  # optional size
```

* Formats: **png**, **jpg** / **jpeg**, **bmp**.
* Put the file in your project (for example `images/logo.png`). **Run** uploads it.
* On the board the file is stored by **file name only** (`logo.png`), not the folder path. Use that name here.
* The picture is decoded **once** into RAM. Changing it often is fine; huge PNGs still cost memory.

## `sb.selected_text(dropdown)`

Text of the chosen Dropdown option. Prefer this over `get_selected_str()`.

```python
def dd1_value_changed(e):
    ui.lbl1.set_text(sb.selected_text(ui.dd1))
```

Returns `""` if the dropdown has no options. The index is `ui.dd1.get_selected()` (0 is the first line).

## `sb.font(size)`

Montserrat font for `set_style_text_font`. The designer already sets the font from Properties. Call this when you change size in code:

```python
ui.lbl1.set_style_text_font(sb.font(24), 0)
```

If that size is not in the firmware, you get the next smaller size that exists (often 16 on Waveshare). Tab5 UIFlow2 includes even sizes 12–24, plus 30, 36 and 48.

## `sb.WIDTH` / `sb.HEIGHT`

Native **portrait** size of the board, in pixels.

| Board | `WIDTH` | `HEIGHT` |
| :--- | ---: | ---: |
| Waveshare ESP32-S3-Touch-LCD-3.5B | 320 | 480 |
| M5Stack Tab5 | 720 | 1280 |

In landscape the screen is swapped (`480×320` or `1280×720`). These constants do **not** swap; they always describe portrait.

## `sb.Timer` (via `ui.tmr1`)

You do not construct a Timer in Python. Drop a **Timer** from the Hardware category; then:

```python
ui.tmr1.interval = 200   # milliseconds
ui.tmr1.enabled = False
ui.tmr1.start()          # enable and restart the interval
ui.tmr1.stop()           # disable
```

See [Timer](../components/timer.md).

## Generated — do not call from `form1.py`

| Function | Called by |
| :--- | :--- |
| `sb.init_display()` | `main.py` |
| `sb.set_orientation(name, flip)` | `form1_ui.py` |
| `sb.screen(bg)` | `form1_ui.py` |
| `sb.add_form(name, module, ui_class)` | `main.py` |
| `sb.start("Form1")` | `main.py` |
| `sb.handler(module, name)` | `form1_ui.py` (wires `click` and similar) |
| `sb.handler0(module, name)` | `form1_ui.py` (wires Timer `tick`) |
| `sb.attach_keyboard(textbox)` | `form1_ui.py` (every TextBox) |

## Next

👉 [Forms and navigation](form.md) · [Common control methods](common.md) · [Components](../components/index.md)
