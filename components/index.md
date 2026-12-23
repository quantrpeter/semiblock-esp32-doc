# Components

You draw these in the GUI Builder. From an **event** in that form's code (`form1.py` for Form1, `form2.py` for Form2) you only change them. Each page lists the events and the parameters you can set (text, colour, value, hide, …).

Names below are the designer defaults (`btn1`, `lbl1`, …). Use whatever **Name** you set in Properties.

`lv.color_hex(0xRRGGBB)` is the same hex as the colour picker, without `#`.

## Common

| Control | Default name | Typical event |
| :--- | :--- | :--- |
| [Button](button.md) | `ui.btn1` | `btn1_click(e)` |
| [Label](label.md) | `ui.lbl1` | none — change it from another handler |
| [TextBox](textbox.md) | `ui.txt1` | `txt1_text_changed(e)` |
| [CheckBox](checkbox.md) | `ui.chk1` | `chk1_value_changed(e)` |
| [Switch](switch.md) | `ui.sw1` | `sw1_value_changed(e)` |
| [Slider](slider.md) | `ui.sld1` | `sld1_value_changed(e)` |
| [Dropdown](dropdown.md) | `ui.dd1` | `dd1_value_changed(e)` |

## Display

| Control | Default name | Typical event |
| :--- | :--- | :--- |
| [Bar](bar.md) | `ui.bar1` | none — drive it from a Slider or Timer |
| [Arc](arc.md) | `ui.arc1` | `arc1_value_changed(e)` |
| [LED](led.md) | `ui.led1` | none — turn it on from a Button or Switch |
| [Panel](panel.md) | `ui.pnl1` | none — change colour from another handler |
| [Image](image.md) | `ui.img1` | `img1_click(e)` |

## Hardware

| Control | Default name | Typical event |
| :--- | :--- | :--- |
| [Timer](timer.md) | `ui.tmr1` | `tmr1_tick()` (no `e`) |

Back to [Project files](../writing_your_code.md).
