# Create Your First Button

By default, SemiBlock builds a simple click counter application for you. *(Please refer to [Run Your First App on Device](./run_your_first_app_on_device.md) if you are unfamiliar with how it works).* In this tutorial, you will learn how to create a **Reset** button to reset the click count back to zero.

## Stage 1: Create and Configure the Button

1. **Locate the Component Library:** Look at the **Left Sidebar** in the SemiBlock GUI Builder to find the component library.

> ![](img/component_lib.png){width=inherit}

2. **Add a Button to the Canvas:** Drag the **Button** component from the library and drop it onto the **Centre Design Canvas**.

> ![](img/add_button.png){width=inherit}

3. **Position the Component:** You can freely adjust the button's position by clicking and dragging it directly on the canvas.

4. **Open the Properties Panel:** Select the newly added button (`btn2`), then locate the **Properties** panel inside the **Right Inspector Panel** to customise its colour, text, size, and exact coordinates.

> ![](img/properties_panel.png){width=inherit}

5. **Configure the Parameters:** Set the properties of `btn2` as shown in the table and reference image below:

> ![](img/btn2_properties.png){width=inherit}

| Category | Parameter | Value |
| :--- | :--- | :--- |
| **General** | Name | `btn2` |
| **Layout** | X / Y | `80` / `250` |
| **Layout** | W / H | `160` / `60` |
| **Appearance** | Text | `Reset` |
| **Appearance** | Back color | `#EA3E58` |
| **Appearance** | Text color | `#FFFFFF` |
| **Appearance** | Corner radius | `12` |
| **Appearance** | Font size | `16` |

6. Once configured, your canvas will display the red **Reset** button directly beneath the **Click me** button.

> ![](img/Done.png){width=inherit}

## Stage 2: Code the Button Click Event

Now that the visual button is ready, we will programme its click event so that tapping **Reset** sets the click counter back to `0`.

1. **Open the Events Panel:** With `btn2` selected, switch to the **Events** tab inside the **Right Inspector Panel**.

2. **Create the Click Event:** Locate `btn2_click(e)` and click the `</>` icon next to it to generate and open the click event handler.

> ![](img/Event_panel.png){width=inherit}

3. **Inspect `form1.py`:** Visual Studio Code will automatically open `form1.py`. Inside the file, you will see `count = 0` along with the `def btn1_click(e):` and `def btn2_click(e):` functions.

4. **Write the Reset Logic:** Copy the code inside `def btn1_click(e):` into `def btn2_click(e):`, and change `count += 1` to `count = 0` so that the counter resets whenever `btn2` is tapped:

```python
def btn1_click(e):
    global count
    count += 1
    ui.lbl1.set_text("Clicked %d times" % count)
    print("btn1 clicked", count)


def btn2_click(e):
    global count
    count = 0
    ui.lbl1.set_text("Clicked %d times" % count)
    print("btn2 clicked", count)
```

**Run on Device:** Click **Run** in the toolbar or Device sidebar to upload and execute the updated application on your ESP32 board. Tapping **Reset** will now immediately reset the on-screen counter to `Clicked 0 times`.

> ![](img/reset_video.gif){width=inherit}

## Next Steps

You now know how to add a control, set its properties, and write a click handler. The next page lists what you can put inside those event functions.

👉 **[Next: What you can write in an event](writing_your_code.md)**