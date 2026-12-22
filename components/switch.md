# Switch

An on/off toggle. Default name: `sw1`.

No caption of its own — put a [Label](label.md) beside it. There is no `is_checked()`. Use `has_state(lv.STATE.CHECKED)`.

## Events

| Function | When |
| :--- | :--- |
| `sw1_value_changed(e)` | turned on or off |

## What you can change

| What | Code |
| :--- | :--- |
| On? | `ui.sw1.has_state(lv.STATE.CHECKED)` |
| Turn on | `ui.sw1.add_state(lv.STATE.CHECKED)` |
| Turn off | `ui.sw1.remove_state(lv.STATE.CHECKED)` |
| Track colour (when on) | `ui.sw1.set_style_bg_color(lv.color_hex(0x2196F3), lv.PART.INDICATOR \| lv.STATE.CHECKED)` |
| Hide / show | `FLAG.HIDDEN` |
| Disable / enable | `STATE.DISABLED` |

## Example

```python
def sw1_value_changed(e):
    if ui.sw1.has_state(lv.STATE.CHECKED):
        ui.led1.on()
        ui.lbl1.set_text("On")
    else:
        ui.led1.off()
        ui.lbl1.set_text("Off")
```

[All components](index.md) · [CheckBox](checkbox.md) · [LED](led.md)
