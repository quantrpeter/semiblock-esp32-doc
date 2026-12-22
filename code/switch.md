# Switch

An on/off toggle (no caption of its own — put a Label beside it). Default name: `sw1`.

## Events

| Handler | When |
| :--- | :--- |
| `sw1_value_changed(e)` | Turned on or off. |

## Methods

Same checked API as CheckBox:

```python
on = ui.sw1.has_state(lv.STATE.CHECKED)
ui.sw1.add_state(lv.STATE.CHECKED)
ui.sw1.remove_state(lv.STATE.CHECKED)
```

Orientation (horizontal / vertical) is a designer property. You can also call `ui.sw1.set_orientation(...)` but the designer value is enough.

Shared: [position, size, colour, hide, disable](common.md).

## Example — Switch drives an LED

```python
def sw1_value_changed(e):
    if ui.sw1.has_state(lv.STATE.CHECKED):
        ui.led1.on()
    else:
        ui.led1.off()
```

## Next

👉 [Slider](slider.md) · [LED](led.md) · [Code Reference](index.md)
