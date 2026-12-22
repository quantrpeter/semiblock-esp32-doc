# Arc

A circular gauge. The user can drag it unless you disable it. Default name: `arc1`.

## Events

| Handler | When |
| :--- | :--- |
| `arc1_value_changed(e)` | Value changed (drag or `set_value`). |

## Methods

```python
n = ui.arc1.get_value()
ui.arc1.set_value(40)        # no animation argument
ui.arc1.set_range(0, 100)
ui.arc1.set_bg_angles(0, 360)
```

Shared: [position, size, colour, hide, disable](common.md).

## Example — slider, arc and bar stay in sync

```python
def set_level(value):
    ui.sld1.set_value(value, 0)
    ui.arc1.set_value(value)
    ui.bar1.set_value(value, 0)
    ui.lbl1.set_text("Level %d" % value)


def sld1_value_changed(e):
    set_level(ui.sld1.get_value())


def arc1_value_changed(e):
    set_level(ui.arc1.get_value())
```

## Next

👉 [LED](led.md) · [Slider](slider.md) · [Code Reference](index.md)
