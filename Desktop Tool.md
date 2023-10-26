# Overview

This tool ingests XML files generated with this project's web component, and:

- Downloads the images in your order from Google Drive (into the directory `/cards` from the executable's location),
- Uses Selenium (browser automation) for Chromium browsers to automatically populate your order with [MakePlayingCards.com](https://makeplayingcards.com).

Once the autofilling process completes, you can either complete and pay for your order or save it to your MakePlayingCards account to purchase/modify later.

**Note**: Automated Chromium browsers do not support signing in with Google accounts for security reasons; you will need to create an account with MakePlayingCards directly and sign in with it.

# User Guide

## Running the Tool

### Windows

- Download the latest Windows release from [the Releases tab](https://github.com/chilli-axe/mpc-autofill/releases),
- Move the executable file into the same directory as your XML order,
- Double-click the executable to run. If you have multiple XML files in the directory, you will be prompted to select one. **Do not** run it by dragging your XML file onto it.
- If text doesn't seem to render properly (bold text and progress bars don't work), try right-clicking on the window, opening Properties, and setting the font to `Cascadia Mono`. You may also want to configure `cmd.exe` to default to this font.

### macOS

- Download the latest macOS release from [the Releases tab](https://github.com/chilli-axe/mpc-autofill/releases),
- Your computer will probably not recognise the file as an executable, preventing you from double-clicking to run it. [This guide by Apple](https://support.apple.com/en-au/guide/terminal/apdd100908f-06b3-4e63-8a87-32e71241bab4/mac) has further information on the topic. Fixing it is easy:
  - Put `autofill-macos` and your XML file on your desktop
  - Open the Terminal (this is located in `Applications/Utilities`),
  - Type the following commands into the terminal window, one at a time (you can copy and paste them from here):
    - `cd ~/Desktop`
    - `chmod +x autofill-macos`
  - Run the tool by double-clicking it. **Do not** run it by dragging your XML file onto it.
- You may have issues with running the executable on older versions of macOS [due to a limitation of PyInstaller](https://stackoverflow.com/questions/49908236/pyinstaller-executable-fails-on-old-os-x). GitHub is configured to compile the tool for Windows, macOS, and Linux (Ubuntu) on the latest available version of each operating system.

### Linux

- Download the latest Linux release from [the Releases tab](https://github.com/chilli-axe/mpc-autofill/releases),
- Your computer will probably not recognise the file as an executable, preventing you from running it in the Terminal. [This guide by Apple](https://support.apple.com/en-au/guide/terminal/apdd100908f-06b3-4e63-8a87-32e71241bab4/mac) has further information on the topic. Fixing it is easy:
  - Put `autofill-linux` and your XML file on your desktop
  - Open the Terminal,
  - Type the following commands into the terminal window, one at a time (you can copy and paste them from here):
    - `cd ~/Desktop`
    - `chmod +x autofill-linux`
    - `./autofill-linux`

## Command-Line Arguments

### Help (`--help`)

Passing the tool this command line argument will display a list of all valid command line arguments you can pass it.

### Specifying a Browser (`-b`, `--browser`, `--binary-location`)

**If no command line arguments are given, the tool will prompt you to specify this.**

By default, the tool will configure a driver for Google Chrome. The three major Chromium-based browsers are supported (Chrome, Edge, and Brave), and you can specify which browser should be used to configure the driver with the `--browser` command line argument or you can enter the browser to use when prompted.

If the tool does not automatically find your browser properly, you can manually pass it the path to your browser's executable (binary) with `--binary-location`.

### Specifying a Site to Autofill Into (`--site`)

**If no command line arguments are given, the tool will prompt you to specify this.**

By default, the tool will auto-fill your project into https://makeplayingcards.com. Other sites owned by the same company are also supported - at time of writing, these are:

- https://printerstudio.com
- https://printerstudio.de

### Editing Existing Projects (`--skipsetup`)

**If no command line arguments are given, the tool will prompt you to specify this.**

By default, the tool will create the order as a new MPC project. The tool also supports continuing with saved MPC projects - run the program with the command line argument `--skipsetup` to use this functionality or 'y' when prompted. You will be prompted to log into MPC, navigate to a saved project, and continue editing it before the program will continue.

Some notes on how editing an existing project with `--skipsetup` works:

- The project's bracket and quantity will be automatically adjusted according to the XML being processed,
- Any slots which have already been filled will not be refilled,
- If an image is now allocated to more slots, the tool will fill the unfilled slots with the image from the first filled slot for that image.

## Automatically Saving Projects (`--auto-save/--no-auto-save`, `--auto-save-threshold`)

**If no command line arguments are given, the tool will prompt you to specify this.**

By default, the tool will periodically save your project to your account with the targeted site (you will be prompted to sign into your account). This is intended to minimise time wastage in the scenario where an error occurs halfway through an auto-fill process.

Your project will be saved after every 5 (unique) cards are uploaded and filled into their corresponding slots and when transitioning from inserting card fronts to inserting card backs.

You can opt out of this behaviour when the tool prompts you or by passing the `--no-auto-save` command line flag, and you can control how often your project is saved with the `--auto-save-threshold` command line argument.

### Exporting to PDF (`--exportpdf`)

You can optionally export the downloaded images to a PDF which can be uploaded to a card printing site by using the `--exportpdf` command line argument. Once the images are downloaded, press enter and you'll be presented with a few questions. If you plan to upload the PDFs to MakePlayingCards, select `yes` when asked about storing the separate faces in their own PDF. If you plan to use DriveThruCards, select `no` for that question, and then set the number of cards to include per exported file. If using DriveThruCards, be aware that they have a file size upload limit of 1gb, so depending on the file size of the selected images, your order may need to be set to a lower number, like 30 or 40 cards.

### Preventing System Sleep (`--allowsleep/--disallow-sleep`)

By default, your computer is prevented from falling asleep during execution. This might require sudo/admin permissions on linux.

System sleep during execution can be allowed with the `--allowsleep` command line argument.

### Image Post-Processing (`--post-process-images`)

**If no command line arguments are given, the tool will prompt you to specify this.**

By default, the tool will post-process the images it downloads to reduce filesize (and MakePlayingCards.com upload times). This argument allows the user to opt into or out of image post-processing behaviour.

### Image Maximum DPI (`--max-dpi`)

This argument allows the specification of a maximum image DPI - if image post-processing is enabled, any images with DPI greater than this will be downscaled to this DPI. Defaults to 800 DPI.

The physical printing process at MakePlayingCards works at a maximum resolution of 800 DPI. As such, sending MakePlayingCards an image with greater resolution than 800 DPI will not result in a higher-quality print than if an 800 DPI image was sent.

### Downscaling Algorithm (`--downscale-alg`)

This argument controls which algorithm is used for downscaling images in post-processing. Valid options are `NEAREST`, `BOX`, `BILINEAR`, `HAMMING`, `BICUBIC`, and `LANCZOS`. Defaults to `LANCZOS`.

The documentation for how each algorithm compares is here: https://pillow.readthedocs.io/en/stable/handbook/concepts.html#filters-comparison-table

# Developer Guide

## Stack

The MPC Autofill desktop tool is a Python program that uses Selenium to control the user's Chromium browser, downloads Google Drive images through custom Google Scripts, processes images with numpy and pillow, and is distributed as executables with pyinstaller.

## Local Environment Setup

1. Install the project's pre-commit hooks. In the root directory, create and activate a Python virtual environment (with `venv`), then:

```shell
pre-commit install
```

- The pre-commit hooks will lint and format your code whenever you commit a change.

2. Within the `desktop-tool` folder, install the project dependencies:

```shell
pip install -r requirements.txt
```

3. Run the tool:

```shell
python autofill.py
```

## Running the Test Suite

From the `desktop-tool/tests` directory:

1. Run the tests:

```shell
coverage run -m pytest test_desktop_client.py
```

2. Report on code coverage:

```shell
coverage report
```

## Building the Project

From the `desktop-tool` directory:

- Build with PyInstaller - `pyinstaller autofill.spec`,
- The resultant executable will be in `/autofill/dist`.
