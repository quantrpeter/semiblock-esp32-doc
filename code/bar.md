# Bar

A progress bar (not draggable). Default name: `bar1`. Bars have **no events**. Drive them from a Slider, Timer, or sensor.

## Methods

```python
ui.bar1.set_value(40, 0)     # always pass 0 (no animation)
n = ui.bar1.get_value()
ui.bar1.set_range(0, 100)
ui.bar1.set_style_bg_color(lv.color_hex(0x22C55E), lv.PART.INDICATOR)
```

Shared: [position, size, colour, hide](common.md). Bars have no Enabled property.

## Example

```python
def sld1_value_changed(e):
    ui.bar1.set_value(ui.sld1.get_value(), 0)
```

Battery percentage on a Tab5: [M5Stack Tab5 extras](tab5.md).

## Next

👉 [Arc](arc.md) · [Slider](slider.md) · [Code Reference](index.md)
