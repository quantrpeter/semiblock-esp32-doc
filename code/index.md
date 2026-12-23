# Code Reference

Layout stays in the GUI Builder. This is the Python you put **inside an event** in that form's file (`form1.py` for Form1, `form2.py` for Form2). Which file is which: [Project files](../writing_your_code.md).

Three names are already imported for you:

| Name | Use it for |
| :--- | :--- |
| `ui` | Controls on **this** form (`ui.btn1`, `ui.lbl1`, …) |
| `sb` | SemiBlock helpers ([`sb` helpers](sb.md)) |
| `lv` | Colours, checked / hidden / disabled flags |

## How a control is named

The **Name** field in Properties is the Python name. Prefixes are only a default:

| Control | Default name | You write |
| :--- | :--- | :--- |
| [Button](../components/button.md) | `btn1` | `ui.btn1` and `ui.btn1_label` (the caption) |
| [Label](../components/label.md) | `lbl1` | `ui.lbl1` |
| [TextBox](../components/textbox.md) | `txt1` | `ui.txt1` |
| [CheckBox](../components/checkbox.md) | `chk1` | `ui.chk1` |
| [Switch](../components/switch.md) | `sw1` | `ui.sw1` |
| [Slider](../components/slider.md) | `sld1` | `ui.sld1` |
| [Dropdown](../components/dropdown.md) | `dd1` | `ui.dd1` |
| [Bar](../components/bar.md) | `bar1` | `ui.bar1` |
| [Arc](../components/arc.md) | `arc1` | `ui.arc1` |
| [LED](../components/led.md) | `led1` | `ui.led1` |
| [Panel](../components/panel.md) | `pnl1` | `ui.pnl1` |
| [Image](../components/image.md) | `img1` | `ui.img1` |
| [Timer](../components/timer.md) | `tmr1` | `ui.tmr1` |

Rename freely in Properties (`btnReset`, `lblTitle`). The name must be a valid Python identifier.

## Controls

One page per control (events, text, colour, value): **[Components](../components/index.md)**.

Every visual control also has [position, size, colour, hide, and disable](common.md).

## Forms and helpers

- [Forms and navigation](form.md) — `form_load`, `form_show`, `sb.show_form`
- [`sb` helpers](sb.md) — `show_form`, `set_image`, `selected_text`, `font`, `Timer`
- [M5Stack Tab5 extras](tab5.md) — backlight, battery, IMU (`M5`, not `sb`)

## Mini cheat sheet

```python
# Text
ui.lbl1.set_text("Hello")
ui.btn1_label.set_text("Stop")
name = ui.txt1.get_text()

# Numbers
n = ui.sld1.get_value()
ui.sld1.set_value(40, 0)   # 0 = no animation
ui.bar1.set_value(n, 0)
ui.arc1.set_value(n)

# On / off
if ui.sw1.has_state(lv.STATE.CHECKED):
    ui.led1.on()
ui.chk1.add_state(lv.STATE.CHECKED)

# Dropdown
choice = sb.selected_text(ui.dd1)

# Another screen
sb.show_form("Form2")

# Picture
sb.set_image(ui.img1, "logo.png")

# Timer
ui.tmr1.interval = 200
ui.tmr1.stop()
```
