# Label

A line of text. Default name: `lbl1`.

Labels have **no events**. Change them from another control's handler (`btn1_click`, `sld1_value_changed`, …).

## What you can change

| What | Code |
| :--- | :--- |
| Text | `ui.lbl1.set_text("Hello")` |
| Read text | `ui.lbl1.get_text()` |
| Text colour | `ui.lbl1.set_style_text_color(lv.color_hex(0xFFFFFF), 0)` |
| Font | `ui.lbl1.set_style_text_font(sb.font(16), 0)` |
| Align | `ui.lbl1.set_style_text_align(lv.TEXT_ALIGN.CENTER, 0)` (`LEFT` / `RIGHT`) |
| Hide | `ui.lbl1.add_flag(lv.obj.FLAG.HIDDEN)` |
| Show | `ui.lbl1.remove_flag(lv.obj.FLAG.HIDDEN)` |

## Example

```python
def btn1_click(e):
    ui.lbl1.set_text("Clicked %d times" % count)
    ui.lbl1.set_style_text_color(lv.color_hex(0x22C55E), 0)
```

[All components](index.md) · [Button](button.md) · [TextBox](textbox.md)
