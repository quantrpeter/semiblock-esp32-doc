# Timer

A non-visual clock. It does not appear on the canvas (Hardware category). Default name: `tmr1`.

## Events

| Handler | When |
| :--- | :--- |
| `tmr1_tick()` | Every **Interval** milliseconds while enabled. **No `e` argument.** |

```python
def tmr1_tick():
    ui.led1.toggle()
```

If you write `def tmr1_tick(e):` it will fail when the timer fires.

## Properties you change in code

```python
ui.tmr1.interval = 200    # milliseconds (minimum 10)
ui.tmr1.enabled = True    # tick only runs while True
ui.tmr1.start()           # enable and restart the interval
ui.tmr1.stop()            # disable
```

`start()` / `stop()` are the same as setting `enabled` plus resetting the wait, so the next tick is a full interval later.

## Example — pause button

A Button whose caption is `ui.btn_run_label`:

```python
def btn_run_click(e):
    if ui.tmr1.enabled:
        ui.tmr1.stop()
        ui.btn_run_label.set_text("Resume")
    else:
        ui.tmr1.start()
        ui.btn_run_label.set_text("Pause")
```

Change speed from a Slider while it runs:

```python
def sld1_value_changed(e):
    ui.tmr1.interval = ui.sld1.get_value()
```

## Example — uptime clock

```python
import time


def tmr_clock_tick():
    s = time.ticks_ms() // 1000
    ui.lbl_clock.set_text("%02d:%02d:%02d" % (s // 3600, s // 60 % 60, s % 60))
```

## Next

👉 [M5Stack Tab5 extras](tab5.md) · [LED](led.md) · [Code Reference](index.md)
