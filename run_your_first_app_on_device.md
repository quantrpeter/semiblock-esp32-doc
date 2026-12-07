# Run Your First App on Device

Now that your initial project is ready and you are familiar with the SemiBlock GUI Builder, it is time to deploy and run your application directly on your ESP32 touchscreen hardware.

## Prerequisites

> ![](img/ESP32-S3.jpg){width=inherit}

* A compatible ESP32 board (such as the **Waveshare ESP32-S3-Touch-LCD-3.5B**) and a USB data cable.

* Your SemiBlock ESP32 project open in Visual Studio Code.

## Step-by-Step Guide

### Step 1: Connect Your ESP32 Device

1. Connect your ESP32 board to your computer using a suitable USB data cable.

2. Ensure the device powers on properly.

### Step 2: Open the SemiBlock Hardware Sidebar

1. Open **Visual Studio Code** and locate the **Activity Bar** (the vertical toolbar on the far left side of the window).

> ![](img/toolbar.png){width=inherit}

2. Click the **microchip icon** located near the bottom of the toolbar to open the **SemiBlock ESP32** sidebar.

> ![](img/CPU_icon.png){width=inherit}

### Step 3: Expand the Device Menu and Click Run

1. Inside the SemiBlock ESP32 sidebar, you will see two main sections: **Project** and **Device**.

> ![](img/Menu.png){width=inherit}

2. Click to expand the **Device** list.

> ![](img/Device_Menu.png){width=inherit}

3. Click **Run** to begin deploying your application to the connected board.

### Step 4: Install `mpremote` (First-Time Setup Only)

If this is your first time deploying to an ESP32 from Visual Studio Code, the system may prompt you to install `mpremote` (the MicroPython remote control utility).

1. Open the integrated terminal or follow the prompt to run one of the following commands:

```bash
pip install mpremote
```

or, if your system uses `pip3`:

```bash
pip3 install mpremote
```

2. Once the installation finishes, return to the **Device** section and click **Run** again.

### Step 5: Automatic Deployment and Testing

1. SemiBlock will automatically detect your connected ESP32 serial port, upload the runtime and project files (`main.py`, `form1.py`, `form1_ui.py`), and launch the interface.

2. Look at your ESP32 screen—you should now see your application running (*"Hello, SemiBlock!"* and the *"Click me"* button).

> ![](img/first_app_ui.jpeg){width=inherit}

1. Tap the **Click me** button on the touchscreen. Each time you press it, the label at the top of the screen will dynamically update to show your live click count (e.g., *"Clicked 1 times"*, *"Clicked 5 times"*, *"Clicked 10 times"*).

> ![](img/first_app_video.gif){width=inherit}

---

## Congratulations!

You have successfully built and deployed your first interactive graphical application on an ESP32 device using SemiBlock.

👉 **[Next: Writing Event-Driven Code](./writing_event_driven_code.md)**