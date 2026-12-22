# Button

A tappable rectangle with a caption. Default name: `btn1`.

The caption is **not** on the button. It is a Label named `ui.btn1_label`. There is no `ui.btn1.set_text`.

## Events

| Function | When |
| :--- | :--- |
| `btn1_click(e)` | tap (the usual one; double-click the button to create this) |
| `btn1_pressed(e)` | finger down |
| `btn1_released(e)` | finger up |
| `btn1_long_press(e)` | hold |

## What you can change

| What | Code |
| :--- | :--- |
| Caption | `ui.btn1_label.set_text("Stop")` |
| Caption colour | `ui.btn1_label.set_style_text_color(lv.color_hex(0xFFFFFF), 0)` |
| Caption font | `ui.btn1_label.set_style_text_font(sb.font(16), 0)` |
| Back colour | `ui.btn1.set_style_bg_color(lv.color_hex(0x2196F3), 0)` |
| Corner radius | `ui.btn1.set_style_radius(12, 0)` |
| Hide | `ui.btn1.add_flag(lv.obj.FLAG.HIDDEN)` |
| Show | `ui.btn1.remove_flag(lv.obj.FLAG.HIDDEN)` |
| Disable | `ui.btn1.add_state(lv.STATE.DISABLED)` |
| Enable | `ui.btn1.remove_state(lv.STATE.DISABLED)` |

## Example

```python
def btn1_click(e):
    ui.btn1_label.set_text("Stop")
    ui.btn1.set_style_bg_color(lv.color_hex(0xEA3E58), 0)
    ui.lbl1.set_text("Tapped")
```

[All components](index.md) · [Label](label.md)
