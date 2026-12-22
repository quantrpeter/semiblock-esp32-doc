# Slider

A draggable value between Minimum and Maximum. Default name: `sld1`.

On `set_value`, **always pass `0`** as the second argument (no animation). Do not write `lv.ANIM.OFF`.

## Events

| Function | When |
| :--- | :--- |
| `sld1_value_changed(e)` | value changed while dragging |
| `sld1_released(e)` | finger up (final value) |

## What you can change

| What | Code |
| :--- | :--- |
| Read value | `ui.sld1.get_value()` |
| Set value | `ui.sld1.set_value(40, 0)` |
| Range | `ui.sld1.set_range(0, 100)` |
| Fill colour | `ui.sld1.set_style_bg_color(lv.color_hex(0x2196F3), lv.PART.INDICATOR)` |
| Knob colour | `ui.sld1.set_style_bg_color(lv.color_hex(0x2196F3), lv.PART.KNOB)` |
| Hide / show | `FLAG.HIDDEN` |
| Disable / enable | `STATE.DISABLED` |

## Example

```python
def sld1_value_changed(e):
    n = ui.sld1.get_value()
    ui.lbl1.set_text("Level %d" % n)
    ui.bar1.set_value(n, 0)
    ui.arc1.set_value(n)
```

[All components](index.md) · [Bar](bar.md) · [Arc](arc.md)
