# LED

A round indicator light. Default name: `led1`.

LEDs have **no events**. Turn them on from a [Button](button.md), [Switch](switch.md) or [Timer](timer.md).

## What you can change

| What | Code |
| :--- | :--- |
| On | `ui.led1.on()` |
| Off | `ui.led1.off()` |
| Toggle | `ui.led1.toggle()` |
| Colour | `ui.led1.set_color(lv.color_hex(0x00FF00))` |
| Brightness | `ui.led1.set_brightness(255)` *(0–255)* |
| Hide | `ui.led1.add_flag(lv.obj.FLAG.HIDDEN)` |
| Show | `ui.led1.remove_flag(lv.obj.FLAG.HIDDEN)` |

## Example

```python
def sw1_value_changed(e):
    if ui.sw1.has_state(lv.STATE.CHECKED):
        ui.led1.on()
        ui.led1.set_color(lv.color_hex(0x22C55E))
    else:
        ui.led1.off()
```

Blink from a Timer:

```python
def tmr1_tick():
    ui.led1.toggle()
```

[All components](index.md) · [Switch](switch.md) · [Timer](timer.md)
