# Code Reference

Layout stays in the GUI Builder. This is the Python you put **inside an event** in `form1.py` (`def btn1_click(e):` and the others). Start with [What you can write in an event](../writing_your_code.md).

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
| Button | `btn1` | `ui.btn1` and `ui.btn1_label` (the caption) |
| Label | `lbl1` | `ui.lbl1` |
| TextBox | `txt1` | `ui.txt1` |
| CheckBox | `chk1` | `ui.chk1` |
| Switch | `sw1` | `ui.sw1` |
| Slider | `sld1` | `ui.sld1` |
| Dropdown | `dd1` | `ui.dd1` |
| Bar | `bar1` | `ui.bar1` |
| Arc | `arc1` | `ui.arc1` |
| LED | `led1` | `ui.led1` |
| Panel | `pnl1` | `ui.pnl1` |
| Image | `img1` | `ui.img1` |
| Timer | `tmr1` | `ui.tmr1` |

Rename freely in Properties (`btnReset`, `lblTitle`). The name must be a valid Python identifier.

## Controls

### Common (interactive)

| Control | Typical calls | Events |
| :--- | :--- | :--- |
| [Button](button.md) | `ui.btn1_label.set_text("OK")` | `click`, `pressed`, `released`, `long_press` |
| [Label](label.md) | `ui.lbl1.set_text("Hello")` | — |
| [TextBox](textbox.md) | `ui.txt1.get_text()` | `text_changed`, `ready` |
| [CheckBox](checkbox.md) | `ui.chk1.has_state(lv.STATE.CHECKED)` | `value_changed` |
| [Switch](switch.md) | `ui.sw1.has_state(lv.STATE.CHECKED)` | `value_changed` |
| [Slider](slider.md) | `ui.sld1.get_value()` / `set_value(n, 0)` | `value_changed`, `released` |
| [Dropdown](dropdown.md) | `sb.selected_text(ui.dd1)` | `value_changed` |

### Display

| Control | Typical calls | Events |
| :--- | :--- | :--- |
| [Bar](bar.md) | `ui.bar1.set_value(n, 0)` | — |
| [Arc](arc.md) | `ui.arc1.set_value(n)` | `value_changed` |
| [LED](led.md) | `ui.led1.on()` / `.off()` / `.toggle()` | — |
| [Panel](panel.md) | `ui.pnl1.set_style_bg_color(...)` | — |
| [Image](image.md) | `sb.set_image(ui.img1, "logo.png")` | `click` |

### Hardware

| Control | Typical calls | Events |
| :--- | :--- | :--- |
| [Timer](timer.md) | `ui.tmr1.start()` / `.stop()` / `.interval = 200` | `tick` (no `e`) |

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
