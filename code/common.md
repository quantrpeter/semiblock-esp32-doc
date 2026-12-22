# Common control methods

Every **visual** control (everything except Timer) supports these calls. Examples use `ui.btn1`; replace with your control name.

## Position and size

```python
ui.btn1.set_pos(80, 160)     # X, Y in pixels, top-left of the form
ui.btn1.set_size(160, 60)    # width, height
ui.btn1.set_width(160)
ui.btn1.set_height(60)
ui.lbl1.center()             # centre inside its parent (the form, or a Panel)
```

Coordinates match the designer: `(0, 0)` is the top-left of the screen.

## Colour and look

```python
ui.btn1.set_style_bg_color(lv.color_hex(0x2196F3), 0)
ui.lbl1.set_style_text_color(lv.color_hex(0xFFFFFF), 0)
ui.lbl1.set_style_text_font(sb.font(16), 0)
ui.btn1.set_style_radius(12, 0)
ui.pnl1.set_style_border_color(lv.color_hex(0x3A4B5E), 0)
ui.pnl1.set_style_border_width(1, 0)
```

`lv.color_hex(0xRRGGBB)` — same hex as the colour picker, without `#`.

The last argument is the **selector**:

| Selector | Meaning |
| :--- | :--- |
| `0` | The whole control, normal state |
| `lv.PART.INDICATOR` | Filled part of a Slider, Bar, Arc, or Switch |
| `lv.PART.KNOB` | Knob of a Slider or Arc |
| `lv.PART.INDICATOR \| lv.STATE.CHECKED` | Switch track when it is on |

```python
ui.bar1.set_style_bg_color(lv.color_hex(0x22C55E), lv.PART.INDICATOR)
```

## Hide and show

```python
ui.btn1.add_flag(lv.obj.FLAG.HIDDEN)
ui.btn1.remove_flag(lv.obj.FLAG.HIDDEN)
```

This is the **Visible** property in the designer.

## Enable and disable

```python
ui.btn1.add_state(lv.STATE.DISABLED)      # greyed out, no clicks
ui.btn1.remove_state(lv.STATE.DISABLED)
```

This is the **Enabled** property (Button, TextBox, CheckBox, Switch, Slider, Dropdown, Arc).

## Checked (Switch and CheckBox)

```python
on = ui.sw1.has_state(lv.STATE.CHECKED)
ui.sw1.add_state(lv.STATE.CHECKED)
ui.sw1.remove_state(lv.STATE.CHECKED)
```

There is no `is_checked()` helper. Use `has_state`.

## `set_value` and animation

Slider and Bar take a second argument. **Always pass `0`** (no animation). The firmware has no `lv.ANIM.OFF` name; that name will crash.

```python
ui.sld1.set_value(40, 0)
ui.bar1.set_value(40, 0)
ui.arc1.set_value(40)       # Arc has no animation argument
```

## What the designer already set

You do not need to repeat position, size, colours, or event wiring in Python. Change those in Properties unless you want them to change **while the app runs**.

## Next

👉 [Button](button.md) · [Label](label.md) · [Code Reference](index.md)
