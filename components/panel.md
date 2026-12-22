# Panel

A coloured rectangle used as a card or grouping. Default name: `pnl1`.

Panels have **no events**. Change colour from another handler (often a [Dropdown](dropdown.md)).

## What you can change

| What | Code |
| :--- | :--- |
| Back colour | `ui.pnl1.set_style_bg_color(lv.color_hex(0x1E2A38), 0)` |
| Border colour | `ui.pnl1.set_style_border_color(lv.color_hex(0x3A4B5E), 0)` |
| Border width | `ui.pnl1.set_style_border_width(1, 0)` |
| Corner radius | `ui.pnl1.set_style_radius(12, 0)` |
| Hide | `ui.pnl1.add_flag(lv.obj.FLAG.HIDDEN)` |
| Show | `ui.pnl1.remove_flag(lv.obj.FLAG.HIDDEN)` |

## Example

```python
def dd1_value_changed(e):
    name = sb.selected_text(ui.dd1)
    if name == "Forest":
        color = lv.color_hex(0x22C55E)
    else:
        color = lv.color_hex(0x0EA5E9)
    ui.pnl1.set_style_bg_color(color, 0)
    ui.pnl1.set_style_border_color(color, 0)
```

[All components](index.md) · [Dropdown](dropdown.md)
