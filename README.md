# G-code Translator

**Read any G-code file line by line, in plain English.**

Open a file, click a line, and G-code Translator tells you what it does. It works with G-code for 3D printers and for CNC mills, routers and lasers.

> `G1 X10 Y20 F1500` → **Move in a straight line to X=10, Y=20 mm at 1500 mm/min (25 mm/s) without extruding (travel).**

**[Download the latest version for Windows](../../releases/latest)**

![A 3D-printer file open in G-code Translator, with the selected line explained below it](screenshots/printer_view.png)

## What it does

- Explains each command, breaks the line down word by word, and shows the move length and filament used.
- Shows the machine state after each line, including position, units, temperatures, fan, spindle and tool.
- Jumps between layers, finds text, and goes straight to a line number.
- Detects whether a file is for a 3D printer or a CNC machine. You can also choose this yourself.
- Has light and dark themes.
- Works offline. Your files stay on your computer.

It understands Marlin, RepRap, Prusa and Klipper commands, comments from Cura, PrusaSlicer, OrcaSlicer and Bambu Studio, and common CNC commands such as work offsets, tool changes and drilling cycles.

| CNC files | Dark theme |
|---|---|
| ![A CNC drilling cycle explained in plain English](screenshots/cnc_view.png) | ![G-code Translator in its dark theme](screenshots/dark_mode.png) |

## Install

You need 64-bit Windows 10 (version 1809 or later) or Windows 11. You don't need Python.

1. Download `GCodeTranslator-0.1.0-windows.zip` from the [latest release](../../releases/latest).
2. Right-click the zip and choose **Extract All**.
3. Open the extracted `GCode Translator` folder and double-click `GCode Translator.exe`.

Keep the `.exe` in its folder, because it needs the files next to it. To uninstall, delete the folder.

The `samples` folder has files to try. Start with `calibration_square.gcode` or `cnc_pocket.nc`.

### If Windows shows "Windows protected your PC"

Windows shows this for apps it doesn't recognize. G-code Translator isn't digitally signed yet, so you may see it the first time you start the app.

If you downloaded the zip from this page and want to continue, click **More info**, then **Run anyway**.

Some Windows 11 PCs have **Smart App Control** turned on. It can block unsigned apps completely, with no "Run anyway" button and no way to allow a single app. We don't recommend turning off Smart App Control just for this app.

## Free and Pro

| | Free | Pro |
|---|:---:|:---:|
| Plain-text G-code (`.gcode`, `.gco`, `.g`, `.nc`, `.ngc`, `.tap`, `.cnc`) | ✓ | ✓ |
| Plain-English explanations, machine state, layers and search | ✓ | ✓ |
| Prusa `.bgcode`, Bambu Studio/OrcaSlicer `.gcode.3mf`, FlashForge `.gx` and Dremel `.g3drem` files | | ✓ |
| Model reports for `.stl`, `.3mf` and `.obj` files | | ✓ |

Model reports show a model's size, volume and estimated weight. They check for holes, flipped faces and overhangs, and whether the model fits common printers. For `.3mf` files, they also show saved colors and print settings.

![A Pro model report listing the problems found in an STL file](screenshots/model_report.png)

**Pro is a one-time $14.99 upgrade.** To buy it, email [objetek@gmail.com](mailto:objetek@gmail.com?subject=G-code%20Translator%20Pro) and we'll reply with how to pay. After you pay, we'll email you a license key. To unlock Pro, choose **Help > Enter license key** in the app and paste the key.

## Before you run a file

The explanations are a guide, and they can be wrong or incomplete for your machine. Check your machine's or firmware's documentation before you run G-code you don't know.

## Problems and suggestions

Open an [issue](../../issues) and include the line of G-code and what you expected to see. Issues are public, so don't post your license key or private files.

## License

G-code Translator is free to use, but it is not open source. You may not resell it. See [LICENSE](LICENSE.txt).

It uses open-source libraries, including Qt and PySide6 under the LGPL version 3. Their notices are in `THIRD_PARTY_NOTICES.txt` and the `licenses` folder inside the download.
