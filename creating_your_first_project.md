# Creating Your First Project

With your API key copied and ready, you can now initialise your very first SemiBlock ESP32 application directly within Visual Studio Code.

## Pre-requisites

* Both **SemiBlock ESP32** and **SemiBlock VSCode Extension** installed (see [Initial Setup in Visual Studio Code](./initial_setup_in_vscode.md)).

* A valid API key copied to your clipboard from [build.semiblock.ai](https://build.semiblock.ai) (see [Obtaining Your API Key](./getting_your_api_key.md)).

## Step-by-Step Guide

### Step 1: Open the Command Palette

1. Launch Visual Studio Code.

2. Open the Command Palette (Command Centre) by pressing `Ctrl+Shift+P` on Windows/Linux, or `Cmd+Shift+P` on macOS. Alternatively, click the search bar at the top of the window and type `>`.

### Step 2: Run the New Project Command

1. In the Command Palette, type `SemiBlock ESP32: New Project`.

2. Select **SemiBlock ESP32: New Project** from the dropdown list and press **Enter**.

> ![](img/command1.png){width=inherit}

### Step 3: Enter Your API Key

1. A prompt window will appear at the top of Visual Studio Code asking for your API key.

2. Paste your copied API key into the input box and press **Enter**.

### Step 4: Configure Your Project Settings

Once authorised, the **New SemiBlock ESP32 Project** setup screen will open inside the editor, allowing you to configure your starting template, target hardware, and storage path:

> ![](img/create_project.png){width=inherit}

> **Note:** In this tutorial, **Blank project** and **Waveshare ESP32-S3-Touch-LCD-3.5B** will be selected as examples.

1. **Start with (Project Template):**
   * **Blank project:** Creates a single form containing a starter label and button—ideal for building your application from scratch on any supported board.
   * **M5Stack Tab 5 Demo:** Generates a comprehensive four-page dashboard showcasing every available control (buttons, switches, sliders, gauges, text inputs, timers, battery, and motion data).

2. **Board:**
   * Select your target ESP32 hardware model, such as **Waveshare ESP32-S3-Touch-LCD-3.5B** or **M5Stack Tab5 (ESP32-P4)**.

3. **Name and location:**
   * **Project name:** Enter a name for your application (e.g., `MyFirstApp`).
   * **Location:** Click **Browse...** to select the parent directory where your project folder will be created.

4. **Create Project:**
   * Review the target directory path displayed beneath the Location field, then click **Create project** to generate your workspace.

## Verifying Your Project Workspace

> ![](img/thumbnail.png){width=inherit}

Once the project is successfully created, you will see the generated project structure in the Visual Studio Code Explorer and the **SemiBlock GUI Builder** interface will launch automatically.

### 1. Project Folder Structure

> ![](img/file1.png){width=inherit}

Inside your selected project folder, SemiBlock generates the following core files and directories:

* **`Form1.sbform`:** The visual form layout file. Opening this file launches the drag-and-drop SemiBlock GUI Builder.

* **`form1.py`:** Your primary MicroPython script for `Form1`, where you write custom application logic and event handlers (such as button clicks).

* **`form1_ui.py`:** Auto-generated UI layout code managed by the form designer. *(Avoid editing this file manually, as changes may be overwritten).*

* **`main.py`:** The entry point script executed when your ESP32 boots up.

* **`sbproject.json`:** The project configuration file storing hardware target settings and form references.

* **`typings/` & `.vscode/`:** Configuration folders providing MicroPython type hints, autocompletion, and workspace settings.


## Troubleshooting: Entered an Incorrect API Key?

If you accidentally enter an invalid or incorrect API key, you can easily reset it and try again:

1. Open the Command Palette (`Ctrl+Shift+P` or `Cmd+Shift+P`).

2. Type `SemiBlock ESP32: Remove API Key` and select the command from the list.

> ![](img/command2.png){width=inherit}

3. Once the stored key has been cleared, run **SemiBlock ESP32: New Project** again and re-enter your valid API key when prompted.

## Next Steps

You have successfully built and deployed your first interactive graphical application on an ESP32 device using SemiBlock.

👉 **[Next: Familiarising Yourself with the GUI](familiarising_yourself_with_the_gui.md)**