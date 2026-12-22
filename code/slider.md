# Slider

A draggable value between Minimum and Maximum. Default name: `sld1`.

## Events

| Handler | When |
| :--- | :--- |
| `sld1_value_changed(e)` | Value changed while dragging (fires often). |
| `sld1_released(e)` | Finger lifted. Use this if you only want the final value. |

## Methods

```python
n = ui.sld1.get_value()
ui.sld1.set_value(40, 0)          # always pass 0 (no animation)
ui.sld1.set_range(0, 100)
```

Do **not** write `lv.ANIM.OFF` — that name does not exist on the firmware and will crash.

Shared: [position, size, colour, hide, disable](common.md).

## Example — slider updates a label and a bar

```python
def sld1_value_changed(e):
    n = ui.sld1.get_value()
    ui.lbl1.set_text("Level %d" % n)
    ui.bar1.set_value(n, 0)
```

On a Tab5 you can drive the real backlight from a slider; see [M5Stack Tab5 extras](tab5.md).

## Next

👉 [Bar](bar.md) · [Arc](arc.md) · [Code Reference](index.md)
