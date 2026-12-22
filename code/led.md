# LED

A round indicator light. Default name: `led1`. LEDs have **no events**.

## Methods

```python
ui.led1.on()
ui.led1.off()
ui.led1.toggle()
ui.led1.set_color(lv.color_hex(0x00FF00))
ui.led1.set_brightness(255)   # 0–255
```

Shared: [position, size, hide](common.md).

## Example — heartbeat on a Timer

```python
def tmr1_tick():
    ui.led1.toggle()
```

Switch driving an LED: [Switch](switch.md).

## Next

👉 [Panel](panel.md) · [Timer](timer.md) · [Code Reference](index.md)
