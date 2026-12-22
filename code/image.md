# Image

A picture on the form. Default name: `img1`.

Set **Picture** in Properties to a file in your project (`images/logo.png`). **Run** uploads it. On the board it is stored as **`logo.png`** (file name only).

## Events

| Handler | When |
| :--- | :--- |
| `img1_click(e)` | The picture was tapped. |

## Methods

Change the file at run time with `sb.set_image` (not `set_src` — that would decode the file on every frame):

```python
sb.set_image(ui.img1, "logo.png")
sb.set_image(ui.img1, "other.png", 120, 120)
```

Formats: **png**, **jpg** / **jpeg**, **bmp**.

Optional LVGL calls (rarely needed):

```python
ui.img1.set_scale(256)     # 256 = 100%
ui.img1.set_rotation(0)    # 0.1 degree units (900 = 90°)
```

Shared: [position, size, hide](common.md).

## Example

```python
def btn_logo_click(e):
    sb.set_image(ui.img1, "logo.png")


def img1_click(e):
    sb.show_form("Home")
```

## Next

👉 [Timer](timer.md) · [`sb` helpers](sb.md) · [Code Reference](index.md)
