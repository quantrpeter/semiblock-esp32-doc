# Project files

A SemiBlock project is a small set of files. You design each screen in a `.sbform` file, and you write that screen's events in the matching `.py` file. SemiBlock writes the layout files for you.

After you add Form2, the **SemiBlock ESP32: Project** tree looks like this:

> ![](img/project_files.png){width=inherit}

| File | What it is |
| :--- | :--- |
| `Form1.sbform` | Designer for Form1. Marked **start form** — the page the app opens on. |
| `form1.py` | **Your code** for Form1. Button clicks and other events on that screen go here. |
| `form1_ui.py` | Generated layout for Form1. Read-only. Do not edit. |
| `Form2.sbform` | Designer for Form2. |
| `form2.py` | **Your code** for Form2. Events on Form2 go here, not in `form1.py`. |
| `form2_ui.py` | Generated layout for Form2. Read-only. Do not edit. |
| `main.py` | Starts the app and shows the start form. |
| `sbproject.json` | Project settings: board, and the list of forms. |

The same pattern continues if you add Form3: `Form3.sbform`, `form3.py`, `form3_ui.py`.

## One screen, three files

Every form has three files. The form **Name** decides the file names. `Form2` becomes `form2.py` (the name in lower case).

### `Form1.sbform` — the designer

Opening this file launches the GUI Builder. Drag controls, set colours and text in Properties, and pick events here. This is the layout, not the Python.

Form1 is created with the project and is the **start form**. Extra screens (`Form2.sbform`, …) appear when you click **+** on the form bar. See [Adding a Page](adding_a_page.md).

### `form1.py` — event code for Form1

This is the only Form1 file you write in. Double-click a control on Form1 (or use the Events tab) and SemiBlock opens a function here:

```python
def btn1_click(e):
    pass
```

Replace `pass` with your logic. A Label named `lbl1` on this form is `ui.lbl1`.

`form2.py` is the same idea for Form2. A button on Form2 gets its handler in `form2.py`. Code in `form1.py` cannot see controls on Form2; switch screens with `sb.show_form("Form2")` instead.

### `form1_ui.py` — generated, read-only

SemiBlock rewrites this file whenever you save the designer. It builds the controls (position, size, colours, text). The lock icon in the project tree means **do not edit it** — the next save from the GUI Builder overwrites your changes.

`form2_ui.py` is the generated layout for Form2.

## The other project files

* **`main.py`** — entry point. The board runs this on boot. It loads the start form (Form1). You normally leave it alone; SemiBlock updates it when you add or remove a form.
* **`sbproject.json`** — board target and form list. Edited by the designer, not by hand.
* **`doc`** — short note of the board this project was created for (for example *Waveshare ESP32-S3-Touch-LCD-3.5B*).

## Where to write what

| You want to… | Open |
| :--- | :--- |
| Move a button, change its caption or colour | `Form1.sbform` (or `Form2.sbform`) |
| Run code when that button is tapped | `form1.py` if the button is on Form1, `form2.py` if it is on Form2 |
| Change how a control is created | Don't — edit the designer. `form1_ui.py` will be regenerated. |

## Next Steps

Each control has its own events and the values you can change from those handlers (text, colour, on/off, and the rest).

👉 **[Next: Components](components/index.md)**
