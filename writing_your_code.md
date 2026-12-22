# What you can write in an event

You design the screen in the **GUI Builder**: drag controls, set colours, size and text in Properties. You do **not** create controls in Python.

The only code you write is inside **event functions** in `form1.py`. Double-click a control (or use the Events tab) and SemiBlock opens a function like this:

```python
def btn1_click(e):
    pass
```

Replace `pass` with your logic. This page is what belongs there.

The **Name** of a control in Properties is how you talk to it: a Label named `lbl1` is `ui.lbl1`.

---

## 1. Change text on the screen

```python
ui.lbl1.set_text("Hello")
ui.lbl1.set_text("Clicked %d times" % count)

ui.btn1_label.set_text("Stop")   # Button caption (not ui.btn1.set_text)
ui.txt1.set_text("")             # clear a TextBox
```

Read text back:

```python
name = ui.txt1.get_text()
ui.lbl1.set_text("Hi, " + name)
```

---

## 2. Remember a value between taps

Use a **global** variable above the functions. The blank project already does this with `count`.

```python
count = 0


def btn1_click(e):
    global count
    count += 1
    ui.lbl1.set_text("Clicked %d times" % count)


def btn2_click(e):
    global count
    count = 0
    ui.lbl1.set_text("Clicked 0 times")
```

Without `global count`, Python would create a new local `count` and the label would be wrong.

---

## 3. Read a Slider, Arc, or Bar

```python
n = ui.sld1.get_value()          # 0–100, or whatever range you set
ui.lbl1.set_text("Level %d" % n)
ui.bar1.set_value(n, 0)          # copy it onto a Bar (0 = no animation)
ui.arc1.set_value(n)
```

Always pass **`0`** as the second argument of `set_value` on Slider and Bar. Do not write `lv.ANIM.OFF`.

Put this in `sld1_value_changed(e)` so it runs while the user drags.

---

## 4. Turn an LED on or off

```python
ui.led1.on()
ui.led1.off()
ui.led1.toggle()
ui.led1.set_color(lv.color_hex(0x00FF00))
ui.led1.set_brightness(255)      # 0–255
```

---

## 5. Ask if a Switch or CheckBox is on

There is no `is_checked()`. Use this:

```python
if ui.sw1.has_state(lv.STATE.CHECKED):
    ui.led1.on()
else:
    ui.led1.off()
```

Turn one on or off from code:

```python
ui.chk1.add_state(lv.STATE.CHECKED)
ui.chk1.remove_state(lv.STATE.CHECKED)
```

Typical place: `sw1_value_changed(e)` or `chk1_value_changed(e)`.

---

## 6. Read a Dropdown

```python
choice = sb.selected_text(ui.dd1)    # "Option 2"
index = ui.dd1.get_selected()        # 0, 1, 2, ...
ui.lbl1.set_text("You picked " + choice)
```

Do **not** use `get_selected_str()`. It does not return a normal string.

Typical place: `dd1_value_changed(e)`.

---

## 7. Hide, show, or grey out a control

```python
ui.btn1.add_flag(lv.obj.FLAG.HIDDEN)       # hide
ui.btn1.remove_flag(lv.obj.FLAG.HIDDEN)    # show

ui.btn1.add_state(lv.STATE.DISABLED)       # grey out, no taps
ui.btn1.remove_state(lv.STATE.DISABLED)
```

---

## 8. Change colour while the app runs

```python
ui.lbl1.set_style_text_color(lv.color_hex(0xFFFFFF), 0)
ui.btn1.set_style_bg_color(lv.color_hex(0xEA3E58), 0)
ui.bar1.set_style_bg_color(lv.color_hex(0x22C55E), lv.PART.INDICATOR)
ui.lbl1.set_style_text_font(sb.font(24), 0)
```

`lv.color_hex(0xRRGGBB)` is the same hex as the colour picker, without `#`. The last `0` means “this control, normal look”. Bar / Slider fill uses `lv.PART.INDICATOR`.

Leave layout (X, Y, size) to the designer unless you really need to move something at run time (`ui.btn1.set_pos(80, 160)`).

---

## 9. Switch to another form

Add the form with **+** in the designer first. Then, in a click handler:

```python
def btn_next_click(e):
    sb.show_form("Form2")
```

Use the form **Name** (`Form2`), not the file name. The other form keeps its text and slider values while it is hidden.

Optional start-up hooks (no `e`):

```python
def form_load():
    # once, the first time this form appears
    ui.lbl1.set_text("Ready")


def form_show():
    # every time this form appears
    pass
```

---

## 10. Change a picture

Put `logo.png` in the project. Set it on the Image in Properties, or in an event:

```python
sb.set_image(ui.img1, "logo.png")
```

png / jpg / bmp. On the board the file is called by **file name only** (`logo.png`), not `images/logo.png`.

---

## 11. Run code on a clock (Timer)

Drop a **Timer** from the Hardware list (it is invisible on the canvas). Double-click it. The handler has **no `e`**:

```python
def tmr1_tick():
    ui.led1.toggle()
```

```python
ui.tmr1.interval = 200     # milliseconds
ui.tmr1.stop()
ui.tmr1.start()
```

---

## 12. Print to the serial monitor

```python
print("btn1 clicked", count)
```

Open **Serial monitor** in the SemiBlock sidebar to see it. If your handler crashes, the error is printed here and the screen keeps running.

---

## 13. Ordinary MicroPython

Inside an event you can use normal Python: `if`, `for`, lists, `import time`, `import math`. Keep work short — a handler that runs for a long time freezes the touch screen.

```python
import time

def tmr_clock_tick():
    s = time.ticks_ms() // 1000
    ui.lbl1.set_text("%02d:%02d:%02d" % (s // 3600, (s // 60) % 60, s % 60))
```

On an **M5Stack Tab5** you can also read the battery, IMU, and backlight — see [Tab5 extras](code/tab5.md). Component pages: [Components](components/index.md).

---

## Which event runs?

Double-click the control, or pick it in the Events tab. Names are `<control>_<event>`:

| Control | Function you fill in | When it runs |
| :--- | :--- | :--- |
| Button | `btn1_click(e)` | tap |
| Button | `btn1_pressed(e)` / `btn1_released(e)` / `btn1_long_press(e)` | touch / lift / hold |
| TextBox | `txt1_text_changed(e)` | each key |
| TextBox | `txt1_ready(e)` | OK on the keyboard |
| CheckBox / Switch / Dropdown | `chk1_value_changed(e)` | value changed |
| Slider | `sld1_value_changed(e)` | while dragging |
| Slider | `sld1_released(e)` | finger up |
| Arc | `arc1_value_changed(e)` | drag or `set_value` |
| Image | `img1_click(e)` | tap the picture |
| Timer | `tmr1_tick()` | every interval (**no `e`**) |
| Form | `form_load()` | first show (**no `e`**) |

Label, Bar, LED, and Panel have **no** events. Change them from another control's handler (`btn1_click` sets `ui.lbl1` and `ui.led1`).

One page per control (events, text, colour, and the other parameters you can set from code): **[Components](components/index.md)**.

---

## Copy-paste starter

```python
count = 0


def btn1_click(e):
    global count
    count += 1
    ui.lbl1.set_text("Clicked %d times" % count)
    print("btn1 clicked", count)


def sld1_value_changed(e):
    n = ui.sld1.get_value()
    ui.lbl1.set_text("Level %d" % n)
    ui.bar1.set_value(n, 0)


def sw1_value_changed(e):
    if ui.sw1.has_state(lv.STATE.CHECKED):
        ui.led1.on()
    else:
        ui.led1.off()


def dd1_value_changed(e):
    ui.lbl1.set_text(sb.selected_text(ui.dd1))


def btn_next_click(e):
    sb.show_form("Form2")
```

Per control: [Components](components/index.md).