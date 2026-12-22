# TextBox

A one-line text field. Tapping it shows the on-screen keyboard. Default name: `txt1`.

## Events

| Function | When |
| :--- | :--- |
| `txt1_text_changed(e)` | the text was edited |
| `txt1_ready(e)` | OK / Enter on the keyboard |

## What you can change

| What | Code |
| :--- | :--- |
| Text | `ui.txt1.set_text("Ada")` |
| Read text | `ui.txt1.get_text()` |
| Placeholder | `ui.txt1.set_placeholder_text("Type here")` |
| Text colour | `ui.txt1.set_style_text_color(lv.color_hex(0x000000), 0)` |
| Back colour | `ui.txt1.set_style_bg_color(lv.color_hex(0xFFFFFF), 0)` |
| Font | `ui.txt1.set_style_text_font(sb.font(16), 0)` |
| Password dots on | `ui.txt1.set_password_mode(True)` |
| Password dots off | `ui.txt1.set_password_mode(False)` |
| Hide / show | `FLAG.HIDDEN` |
| Disable / enable | `STATE.DISABLED` |

## Example

```python
def txt1_text_changed(e):
    ui.lbl1.set_text(ui.txt1.get_text())


def txt1_ready(e):
    ui.lbl1.set_text("You typed: " + ui.txt1.get_text())
```

Show / hide password with a CheckBox:

```python
def chk_show_value_changed(e):
    show = ui.chk_show.has_state(lv.STATE.CHECKED)
    ui.txt1.set_password_mode(not show)
```

[All components](index.md) · [Label](label.md) · [CheckBox](checkbox.md)
