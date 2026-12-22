# Writing Your Code

SemiBlock ESP32 is a form designer. The Python you write is ordinary MicroPython. This page explains **where your code lives**, **how it is called**, and **which names you can use**.

The full list of methods for every control is in the [Code Reference](code/index.md).

## The only file you edit

When you create a blank project, SemiBlock generates several files. You write application logic in **one** of them:

| File | Who writes it | What it is |
| :--- | :--- | :--- |
| **`form1.py`** | **You** | Event handlers and your own functions. Double-click a control in the designer to jump here. |
| `form1_ui.py` | The designer | Creates every control and wires events. **Do not edit** — it is overwritten when you save the form. |
| `main.py` | The extension | Starts the display and shows the first form. Rewritten on every **Run** (unless you delete the generated banner at the top). |
| `Form1.sbform` | The designer | The visual layout (JSON). Open it to use the GUI Builder. |
| `sbproject.json` | The extension | Board and form list. |
| `typings/` | The extension | Type hints so `ui.btn1.` shows methods in VS Code. Not uploaded to the board. |

If you add a second form named `Settings`, you also get `settings.py` (yours) and `settings_ui.py` (generated).

## The three names you use

Every student file starts like this (the designer writes the header for you):

```python
import lvgl as lv
import sb_runtime as sb
from form1_ui import Form1UI

ui: Form1UI | None = None  # filled in automatically; use ui.<control name>
```

| Name | What it is |
| :--- | :--- |
| **`ui`** | The live form. Every control is `ui.<Name>` from the Properties panel (for example `ui.btn1`, `ui.lbl1`). |
| **`sb`** | SemiBlock helpers: switch form, change a picture, read a dropdown. See [`sb` helpers](code/sb.md). |
| **`lv`** | LVGL, the graphics library on the board. You need it for colours (`lv.color_hex(0x2196F3)`), checked state (`lv.STATE.CHECKED`), and hide/disable flags. |

`ui` is `None` until the form is shown. That is normal. By the time your event handler runs, `ui` is already set.

## Event handlers

You do not call your functions yourself. The board calls them when something happens on the screen.

1. Select a control (or the form background).
2. Open the **Events** tab, or **double-click** the control.
3. SemiBlock inserts a function in `form1.py` named `<control>_<event>`.

```python
count = 0


def btn1_click(e):
    global count
    count += 1
    ui.lbl1.set_text("Clicked %d times" % count)
```

Rules:

* The function name must match exactly (`btn1_click`, not `button1_click`). If you rename a control in Properties, SemiBlock renames the handler for you.
* Most handlers take **`e`** (the LVGL event). You can ignore it.
* **Timer** `tick` takes **no argument**: `def tmr1_tick():`.
* A missing handler is fine. An error inside a handler is printed to the serial monitor; the screen does not freeze.

The blank project already contains `btn1_click`. [Create Your First Button](create_your_first_button.md) adds `btn2_click`.

## Form start-up

Two optional functions belong to the **form**, not to a control:

```python
def form_load():
    # Runs once, the first time this form is shown.
    ui.lbl1.set_text("Ready")


def form_show():
    # Runs every time the form is shown, including the first time (after form_load).
    pass
```

Use `form_load` for one-time setup. Use `form_show` when another form might have changed data you need to refresh. Details: [Forms and navigation](code/form.md).

## Talking to a control

The **Name** in the Properties panel is the Python attribute:

```python
ui.lbl1.set_text("Hello")          # Label
ui.sld1.set_value(40, 0)           # Slider (the 0 means no animation)
value = ui.sld1.get_value()
ui.led1.on()
ui.btn1_label.set_text("Stop")     # a Button's caption is ui.<name>_label
```

A Button has **no** `set_text`. Change the caption through `ui.btn1_label`.

Checked Switch / CheckBox:

```python
if ui.sw1.has_state(lv.STATE.CHECKED):
    ui.led1.on()
else:
    ui.led1.off()
```

Hide or disable:

```python
ui.btn1.add_flag(lv.obj.FLAG.HIDDEN)      # hide
ui.btn1.remove_flag(lv.obj.FLAG.HIDDEN)   # show
ui.btn1.add_state(lv.STATE.DISABLED)      # grey out
ui.btn1.remove_state(lv.STATE.DISABLED)   # enable
```

Shared methods: [Common control methods](code/common.md).

## Switching screens

Add a form with **+** on the bottom bar. From a button on Form1:

```python
def btn_next_click(e):
    sb.show_form("Form2")
```

The name is the form's **Name** (`Form2`), not the file name (`form2.py`). Hidden forms keep their text, slider positions, and variables.

## Colours and fonts

```python
ui.lbl1.set_style_text_color(lv.color_hex(0xFFFFFF), 0)
ui.btn1.set_style_bg_color(lv.color_hex(0x2196F3), 0)
ui.lbl1.set_style_text_font(sb.font(24), 0)
```

`0` is the style selector “this control, normal state”. Indicator parts (slider fill, bar fill) use `lv.PART.INDICATOR` instead.

`sb.font(size)` returns a Montserrat font. If that size was not built into the firmware, you get the next smaller size that exists (often 16 on Waveshare).

## What you should not call

These exist on `sb` because **generated** code uses them. You almost never need them in `form1.py`:

`sb.init_display()`, `sb.set_orientation()`, `sb.screen()`, `sb.add_form()`, `sb.handler()`, `sb.handler0()`, `sb.attach_keyboard()`, `sb.start()`.

The designer already attaches the on-screen keyboard to every TextBox.

## Next steps

👉 **[Code Reference](code/index.md)** — every control, event, and `sb` helper with examples.