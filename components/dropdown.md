# Dropdown

A list of options (one per line in Properties). Default name: `dd1`.

Read the chosen **text** with `sb.selected_text`. Do not use `get_selected_str()`.

## Events

| Function | When |
| :--- | :--- |
| `dd1_value_changed(e)` | another option was chosen |

## What you can change

| What | Code |
| :--- | :--- |
| Chosen text | `sb.selected_text(ui.dd1)` |
| Chosen index | `ui.dd1.get_selected()` |
| Select by index | `ui.dd1.set_selected(1, False)` |
| Options | `ui.dd1.set_options("Red\nGreen\nBlue")` |
| Font | `ui.dd1.set_style_text_font(sb.font(16), 0)` |
| Hide / show | `FLAG.HIDDEN` |
| Disable / enable | `STATE.DISABLED` |

## Example

```python
THEMES = {"Ocean": 0x0EA5E9, "Forest": 0x22C55E, "Sunset": 0xF97316}


def dd1_value_changed(e):
    name = sb.selected_text(ui.dd1)
    ui.lbl1.set_text("You picked " + name)
    color = lv.color_hex(THEMES.get(name, 0x0EA5E9))
    ui.pnl1.set_style_bg_color(color, 0)
```

[All components](index.md) · [Panel](panel.md) · [Label](label.md)
