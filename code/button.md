# Button

A tappable rectangle with a caption. Default name: `btn1`.

The caption is **not** a method of the button. It is a Label named `ui.<name>_label`.

## Events

| Handler | When |
| :--- | :--- |
| `btn1_click(e)` | Finger tapped and lifted (the usual one). Double-click the button to create this. |
| `btn1_pressed(e)` | Finger touched the button. |
| `btn1_released(e)` | Finger lifted (even if it slid off). |
| `btn1_long_press(e)` | Finger held down. |

```python
def btn1_click(e):
    ui.lbl1.set_text("Tapped")
```

## Methods

A Button has no `set_text`. Use the label:

```python
ui.btn1_label.set_text("Stop")
ui.btn1_label.set_style_text_color(lv.color_hex(0xFFFFFF), 0)
```

Shared: [position, size, colour, hide, disable](common.md).

```python
ui.btn1.set_style_bg_color(lv.color_hex(0xEA3E58), 0)
ui.btn1.set_style_radius(12, 0)
ui.btn1.add_state(lv.STATE.DISABLED)
```

## Example — click counter

This is the blank-project handler:

```python
count = 0


def btn1_click(e):
    global count
    count += 1
    ui.lbl1.set_text("Clicked %d times" % count)
```

A second button that resets the count: [Create Your First Button](../create_your_first_button.md).

## Next

👉 [Label](label.md) · [Code Reference](index.md)
