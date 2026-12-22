# TextBox

A one-line text field. Tapping it shows the **on-screen keyboard** (wired for you). Default name: `txt1`.

## Events

| Handler | When |
| :--- | :--- |
| `txt1_text_changed(e)` | The text was edited. Default event (double-click). |
| `txt1_ready(e)` | Enter / OK on the on-screen keyboard. |

```python
def txt1_text_changed(e):
    ui.lbl1.set_text(ui.txt1.get_text())


def txt1_ready(e):
    ui.lbl1.set_text("You typed: " + ui.txt1.get_text())
```

## Methods

```python
ui.txt1.set_text("Ada")
name = ui.txt1.get_text()
ui.txt1.set_placeholder_text("Type here")
ui.txt1.set_password_mode(True)    # dots instead of characters
ui.txt1.set_password_mode(False)
ui.txt1.set_one_line(True)         # already set by the designer
```

Shared: [position, size, colour, hide, disable](common.md).

## Example — show / hide password

A CheckBox named `chk_show` next to a password TextBox:

```python
def chk_show_value_changed(e):
    show = ui.chk_show.has_state(lv.STATE.CHECKED)
    ui.txt_pass.set_password_mode(not show)
```

## Next

👉 [CheckBox](checkbox.md) · [Dropdown](dropdown.md) · [Code Reference](index.md)
