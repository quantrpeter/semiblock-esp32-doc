# Arc

A circular gauge. The user can drag it unless you disable it. Default name: `arc1`.

`set_value` takes **one** argument (no `0` unlike Slider / Bar).

## Events

| Function | When |
| :--- | :--- |
| `arc1_value_changed(e)` | value changed (drag or `set_value`) |

## What you can change

| What | Code |
| :--- | :--- |
| Read value | `ui.arc1.get_value()` |
| Set value | `ui.arc1.set_value(40)` |
| Range | `ui.arc1.set_range(0, 100)` |
| Arc colour | `ui.arc1.set_style_arc_color(lv.color_hex(0x2196F3), lv.PART.INDICATOR)` |
| Knob colour | `ui.arc1.set_style_bg_color(lv.color_hex(0x2196F3), lv.PART.KNOB)` |
| Hide / show | `FLAG.HIDDEN` |
| Disable / enable | `STATE.DISABLED` |

## Example

```python
def sld1_value_changed(e):
    n = ui.sld1.get_value()
    ui.arc1.set_value(n)
    ui.lbl1.set_text("%d%%" % n)
```

[All components](index.md) · [Slider](slider.md) · [Bar](bar.md)
