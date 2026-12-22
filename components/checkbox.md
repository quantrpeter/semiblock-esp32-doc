# CheckBox

A labelled tick box. Default name: `chk1`.

There is no `is_checked()`. Use `has_state(lv.STATE.CHECKED)`.

## Events

| Function | When |
| :--- | :--- |
| `chk1_value_changed(e)` | ticked or unticked |

## What you can change

| What | Code |
| :--- | :--- |
| Ticked? | `ui.chk1.has_state(lv.STATE.CHECKED)` |
| Tick | `ui.chk1.add_state(lv.STATE.CHECKED)` |
| Untick | `ui.chk1.remove_state(lv.STATE.CHECKED)` |
| Caption | `ui.chk1.set_text("Wi-Fi")` |
| Read caption | `ui.chk1.get_text()` |
| Text colour | `ui.chk1.set_style_text_color(lv.color_hex(0xFFFFFF), 0)` |
| Font | `ui.chk1.set_style_text_font(sb.font(16), 0)` |
| Hide / show | `FLAG.HIDDEN` |
| Disable / enable | `STATE.DISABLED` |

## Example

```python
def chk1_value_changed(e):
    if ui.chk1.has_state(lv.STATE.CHECKED):
        ui.lbl1.set_text("On")
        ui.lbl1.set_style_text_color(lv.color_hex(0x22C55E), 0)
    else:
        ui.lbl1.set_text("Off")
        ui.lbl1.set_style_text_color(lv.color_hex(0xEF4444), 0)
```

[All components](index.md) · [Switch](switch.md) · [TextBox](textbox.md)
