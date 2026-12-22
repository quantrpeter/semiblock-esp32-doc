# Panel

A coloured rectangle used as a card or grouping. Default name: `pnl1`. Panels have **no events**.

Controls you drop **on** a panel in the designer become children of that panel (see the Hierarchy tab). Moving the panel moves them.

## Methods

```python
ui.pnl1.set_style_bg_color(lv.color_hex(0x16233A), 0)
ui.pnl1.set_style_border_color(lv.color_hex(0x26364F), 0)
ui.pnl1.set_style_border_width(1, 0)
ui.pnl1.set_style_radius(20, 0)
ui.pnl1.set_scrollbar_mode(lv.SCROLLBAR_MODE.OFF)  # already set by the designer
```

Shared: [position, size, hide](common.md).

## Example — dropdown sets the panel colour

```python
def dd1_value_changed(e):
    color = lv.color_hex(0x22C55E)
    ui.pnl1.set_style_bg_color(color, 0)
    ui.pnl1.set_style_border_color(color, 0)
```

## Next

👉 [Image](image.md) · [Dropdown](dropdown.md) · [Code Reference](index.md)
