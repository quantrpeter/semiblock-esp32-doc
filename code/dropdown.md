# Dropdown

A list of options, one per line in Properties. Default name: `dd1`.

## Events

| Handler | When |
| :--- | :--- |
| `dd1_value_changed(e)` | Another option was chosen. |

## Methods

**Read the chosen text with `sb.selected_text`.** `get_selected_str()` needs a buffer and returns `None` — do not use it.

```python
text = sb.selected_text(ui.dd1)   # "Option 2"
index = ui.dd1.get_selected()     # 0, 1, 2, ...
ui.dd1.set_selected(1, False)     # second option; False = no animation (Tab5)
ui.dd1.set_options("Red\nGreen\nBlue")
```

`set_options` is one string with `\n` between items (same as the Properties box).

Shared: [position, size, hide, disable](common.md).

## Example — dropdown recolours a panel

```python
THEMES = {"Ocean": 0x0EA5E9, "Forest": 0x22C55E, "Sunset": 0xF97316}


def dd1_value_changed(e):
    name = sb.selected_text(ui.dd1)
    ui.lbl1.set_text("Theme: " + name)
    color = lv.color_hex(THEMES.get(name, 0x0EA5E9))
    ui.pnl1.set_style_bg_color(color, 0)
```

## Next

👉 [Bar](bar.md) · [`sb` helpers](sb.md) · [Code Reference](index.md)
