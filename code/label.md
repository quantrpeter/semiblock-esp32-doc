# Label

A line (or several lines) of text. Default name: `lbl1`. Labels have **no events**.

## Methods

```python
ui.lbl1.set_text("Hello, SemiBlock!")
text = ui.lbl1.get_text()
```

```python
ui.lbl1.set_style_text_color(lv.color_hex(0xFFFFFF), 0)
ui.lbl1.set_style_text_font(sb.font(24), 0)
ui.lbl1.set_style_text_align(lv.TEXT_ALIGN.CENTER, 0)  # or LEFT / RIGHT
```

`set_long_mode` controls overflow (clip, wrap, scroll). You rarely need it; set the width in the designer instead.

Shared: [position, size, colour, hide](common.md). Labels have no Enabled property.

## Example

```python
def btn1_click(e):
    ui.lbl1.set_text("Clicked %d times" % count)
```

Use `%` formatting on MicroPython (`"Clicked %d times" % count`). f-strings work on newer firmware but `%` is safer.

## Next

👉 [TextBox](textbox.md) · [Button](button.md) · [Code Reference](index.md)
