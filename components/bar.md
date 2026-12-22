# Bar

A progress bar (not draggable). Default name: `bar1`.

Bars have **no events**. Drive them from a [Slider](slider.md), [Timer](timer.md) or [Button](button.md).

On `set_value`, **always pass `0`** as the second argument.

## What you can change

| What | Code |
| :--- | :--- |
| Set value | `ui.bar1.set_value(40, 0)` |
| Read value | `ui.bar1.get_value()` |
| Range | `ui.bar1.set_range(0, 100)` |
| Fill colour | `ui.bar1.set_style_bg_color(lv.color_hex(0x2196F3), lv.PART.INDICATOR)` |
| Hide | `ui.bar1.add_flag(lv.obj.FLAG.HIDDEN)` |
| Show | `ui.bar1.remove_flag(lv.obj.FLAG.HIDDEN)` |

## Example

```python
def sld1_value_changed(e):
    n = ui.sld1.get_value()
    ui.bar1.set_value(n, 0)
    if n < 30:
        ui.bar1.set_style_bg_color(lv.color_hex(0xEF4444), lv.PART.INDICATOR)
    else:
        ui.bar1.set_style_bg_color(lv.color_hex(0x22C55E), lv.PART.INDICATOR)
```

[All components](index.md) · [Slider](slider.md) · [Arc](arc.md)
