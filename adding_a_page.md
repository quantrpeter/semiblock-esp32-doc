# Adding a Page

A blank project starts with one screen: **Form1**. That is the page the app shows when the board boots. To build a multi-screen app, add another form in the GUI Builder. You do not create the files by hand.

## Form1 is the start page

Open `Form1.sbform`. The form switcher at the bottom of the designer shows **Form1 (Form, start)**.

> ![](img/add_form_switcher.png){width=inherit}

**start** means this form is shown first. Later forms (Form2, Form3, …) stay hidden until your code switches to them.

## Add a screen

1. Open any `.sbform` file so the **SemiBlock GUI Builder** is visible.
2. On the bottom form bar, click **+** (Add form).

> ![](img/add_form_builder.png){width=inherit}

3. Name the new form when prompted.

If you leave the name as suggested, SemiBlock numbers them in order: **Form1**, **Form2**, **Form3**, and so on. You can type your own name (`Settings`, `Home`) as long as it starts with a letter and uses only letters, digits, and `_`.

SemiBlock then creates the matching files and adds the form to the project. The new screen opens on the canvas, empty, at the same size as your board (for example `320 × 480`).

## What you get

Each form is its own screen, with its own layout and its own event code:

| Form | Designer | Your code | Generated layout |
| :--- | :--- | :--- | :--- |
| Form1 (start) | `Form1.sbform` | `form1.py` | `form1_ui.py` |
| Form2 | `Form2.sbform` | `form2.py` | `form2_ui.py` |
| Form3 | `Form3.sbform` | `form3.py` | `form3_ui.py` |

Switch between screens with the dropdown on the bottom form bar. The form marked **start** is still the one that opens on the device.

Drag controls onto the new canvas the same way you did on Form1. Double-click a control to write its event in that form's `.py` file (`form2.py` for Form2, not `form1.py`).

## Show the new page from code

Adding the form does not switch to it by itself. From a click handler on Form1, use the form **Name**:

```python
def btn_next_click(e):
    sb.show_form("Form2")
```

Use `Form2`, not `form2.py`. The other form keeps its text and slider values while it is hidden.

## Next Steps

The next page explains every file in the project: which one you edit, and which ones SemiBlock rewrites for you.

👉 **[Next: Project files](writing_your_code.md)**
