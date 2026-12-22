# CheckBox

A labelled tick box. Default name: `chk1`.

## Events

| Handler | When |
| :--- | :--- |
| `chk1_value_changed(e)` | Ticked or unticked. |

## Methods

There is no `is_checked()`. Use LVGL state:

```python
on = ui.chk1.has_state(lv.STATE.CHECKED)
ui.chk1.add_state(lv.STATE.CHECKED)
ui.chk1.remove_state(lv.STATE.CHECKED)
ui.chk1.set_text("Wi-Fi")
caption = ui.chk1.get_text()
```

Shared: [position, size, colour, hide, disable](common.md).

## Example

```python
def chk1_value_changed(e):
    if ui.chk1.has_state(lv.STATE.CHECKED):
        ui.lbl1.set_text("On")
    else:
        ui.lbl1.set_text("Off")
```

Several boxes summarised:

```python
def show_summary():
    boxes = (("Wi-Fi", ui.chk_wifi), ("Sound", ui.chk_sound))
    on = [name for name, box in boxes if box.has_state(lv.STATE.CHECKED)]
    ui.lbl1.set_text("On: " + (", ".join(on) if on else "nothing"))
```

## Next

👉 [Switch](switch.md) · [TextBox](textbox.md) · [Code Reference](index.md)
