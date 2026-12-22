# Image

A picture on the form. Default name: `img1`.

Set **Picture** in Properties, or change it in an event with `sb.set_image`. Formats: **png**, **jpg** / **jpeg**, **bmp**.

On the board the file is stored by **file name only** (`logo.png`), not `images/logo.png`. **Run** uploads it.

## Events

| Function | When |
| :--- | :--- |
| `img1_click(e)` | the picture was tapped |

## What you can change

| What | Code |
| :--- | :--- |
| Picture | `sb.set_image(ui.img1, "logo.png")` |
| Picture and size | `sb.set_image(ui.img1, "logo.png", 120, 120)` |
| Hide | `ui.img1.add_flag(lv.obj.FLAG.HIDDEN)` |
| Show | `ui.img1.remove_flag(lv.obj.FLAG.HIDDEN)` |

Do not use `set_src` — that would decode the file on every frame.

## Example

```python
def btn_logo_click(e):
    sb.set_image(ui.img1, "logo.png")


def img1_click(e):
    sb.show_form("Home")
```

[All components](index.md) · [Button](button.md)
