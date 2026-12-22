# Forms and navigation

A project can have several screens. Each screen is a form: `Form1.sbform` + `form1.py` + `form1_ui.py`.

## Add a form

In the GUI Builder, click **+** on the bottom form bar. SemiBlock creates the three files and registers the form in `main.py`.

The form **Name** (`Form2`, `Settings`, `Home`) is what you pass to `sb.show_form`. It must:

* start with a letter, then letters, digits or `_`
* not be a Python keyword (`class`, `for`, …)
* not end with `_ui`
* not hide a module the board needs (`main`, `time`, `lvgl`, `typing`, …)

The file name is the form name in lower case (`Settings` → `settings.py`). Do not name a form `Typing`: that would create `typing.py` and hide Python's `typing` module. The Tab5 demo uses `TextInput` for that reason.

## Switch form

```python
def btn_next_click(e):
    sb.show_form("Form2")
```

```python
now = sb.current_form()   # "Form1", "Form2", ...
```

Hidden forms **keep their state**: label text, slider values, and global variables in that form's `.py` file.

## `form_load()` and `form_show()`

Put these in the form's `.py` file (for example `form1.py`). They take no arguments.

| Function | When it runs |
| :--- | :--- |
| `form_load()` | **Once**, the first time this form is shown, after controls exist and `ui` is set. |
| `form_show()` | **Every** time the form is shown, including the first time (after `form_load`). |

The Events tab only lists `form_load` (double-click the form background). `form_show` is optional: just type it.

```python
def form_load():
    ui.lbl1.set_text("Ready")


def form_show():
    ui.lbl_status.set_text("Back on this page")
```

Typical uses:

* `form_load` — set initial text, start a timer, read a sensor once.
* `form_show` — refresh a label after the user changed something on another form.

A form you never show is never built (no memory, no `form_load`).

## Variables across forms

Each form file has its own globals. Form2 cannot see `count` in `form1.py` unless you import it:

```python
# form2.py
import form1

def form_show():
    ui.lbl1.set_text("Clicks: %d" % form1.count)
```

Simpler approach for beginners: keep related widgets on one form, or store shared values in one module you import from both.

## Orientation

Portrait / landscape and Flip 180° are properties of **each form**, set in the designer toolbar. Generated code calls `sb.set_orientation` for you. You do not set orientation in `form1.py`.

## Next

👉 [`sb` helpers](sb.md) · [Common control methods](common.md) · [Code Reference](index.md)
