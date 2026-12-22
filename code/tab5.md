# M5Stack Tab5 extras

The designer and `sb.*` API are the same on Waveshare and Tab5. These extra calls work **only on a Tab5** running UIFlow2. They are not part of `sb`; import `M5`.

The [M5Stack Tab 5 Demo](../creating_your_first_project.md) project uses all of them on the Home page.

```python
import M5
from M5 import Widgets
```

Call them from `form_load` or a Timer. Wrap hardware reads in `try` so a missing sensor does not freeze the form.

## Backlight

```python
Widgets.setBrightness(128)    # 0–255
```

Example — a Slider named `sld_bright` (range 10–255):

```python
def sld_bright_value_changed(e):
    value = ui.sld_bright.get_value()
    Widgets.setBrightness(value)
    ui.lbl1.set_text("Brightness %d%%" % (value * 100 // 255))
```

## Battery

```python
pct = M5.Power.getBatteryLevel()          # 0–100
volts = M5.Power.getBatteryVoltage() / 1000
charging = M5.Power.isCharging()
```

```python
def update_battery():
    try:
        pct = M5.Power.getBatteryLevel()
        volts = M5.Power.getBatteryVoltage() / 1000
        charging = M5.Power.isCharging()
    except Exception:
        ui.lbl1.set_text("No battery information")
        return
    ui.lbl1.set_text("%d %%" % pct)
    ui.bar_batt.set_value(pct, 0)
    if charging:
        ui.led_charge.on()
    else:
        ui.led_charge.off()
```

## IMU (tilt)

```python
accel = M5.Imu.getAccel()   # (x, y, z) in g
```

```python
def tmr_imu_tick():
    try:
        accel = M5.Imu.getAccel()
    except Exception:
        return
    x, y, z = accel
    ui.lbl1.set_text("X %+.2f  Y %+.2f  Z %+.2f" % (x, y, z))
```

Run this from a Timer at ~150 ms.

## Display size

Portrait `720×1280`, landscape `1280×720`. `sb.WIDTH` / `sb.HEIGHT` are always 720 / 1280 (portrait). Fonts: even sizes 12–24, plus 30, 36, 48.

## Next

👉 [Timer](../components/timer.md) · [`sb` helpers](sb.md) · [Code Reference](index.md)
