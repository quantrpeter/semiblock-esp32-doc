# Timer

A non-visual clock. It does not appear on the canvas (Hardware category). Default name: `tmr1`.

No colour or text. Use it to change **other** controls (LED blink, clock label, bar).

The tick handler has **no `e`**. If you write `def tmr1_tick(e):` it will fail.

## Events

| Function | When |
| :--- | :--- |
| `tmr1_tick()` | every **Interval** milliseconds while enabled |

## What you can change

| What | Code |
| :--- | :--- |
| Interval (ms) | `ui.tmr1.interval = 200` |
| Running? | `ui.tmr1.enabled` |
| Start | `ui.tmr1.start()` |
| Stop | `ui.tmr1.stop()` |

`start()` enables the timer and restarts the wait. `stop()` disables it.

## Example

```python
def tmr1_tick():
    ui.led1.toggle()


def btn_run_click(e):
    if ui.tmr1.enabled:
        ui.tmr1.stop()
        ui.btn_run_label.set_text("Resume")
    else:
        ui.tmr1.start()
        ui.btn_run_label.set_text("Pause")
```

Change speed from a Slider:

```python
def sld1_value_changed(e):
    ui.tmr1.interval = ui.sld1.get_value()
```

[All components](index.md) · [LED](led.md) · [Slider](slider.md)
