# Creality Print 7.3 optimizer: fix slow startup, freezes and crashes

[![Latest release](https://img.shields.io/github/v/release/tiadiff/Creality-SparkX-Optimizer)](https://github.com/tiadiff/Creality-SparkX-Optimizer/releases/latest)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6)
[![MIT license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Creality Print takes ages to open, freezes at 100% CPU while it slices, closes by itself, or hides the *Start Print* button below the edge of the window? This small Windows tool applies the fixes with one button. It makes a backup first, and another button puts everything back.

**[Download](https://github.com/tiadiff/Creality-SparkX-Optimizer/releases/latest)** · [What it fixes](#what-it-fixes) · [How to use it](#how-to-use-it) · [Is it safe?](#is-it-safe) · [Technical notes](docs/technical-notes.md)

## What it fixes

| What you see | Why it happens | What the tool does |
| :--- | :--- | :--- |
| Creality Print is slow to start | It first loads its online home page in an embedded browser, and asks the cloud for your presets | Opens the *Prepare* page directly, without the home page, the splash screen and the daily tips. Since version 1.0.2 the presets are still synchronized, so that none of them disappears |
| Slicing for the SPARKX i7 freezes at 100% CPU, or gives an impossible print time | The simulation of the movements fails on spiral lifts when `xy_step_dist` is set in the printer profile | Sets `xy_step_dist` to 0 and makes the lifts straight |
| It freezes or crashes while you change settings | A new slicing starts in the background at every change | Slices only when you ask |
| Gigabytes of temporary files | Old browser profiles are never deleted | Deletes them |
| *Start Print* and *Send Only* are cut off in the *Send Print* window | The window does not fit with the scaling of the display | Reduces the page to 80%, with `Ctrl +` and `Ctrl -` to adjust it |
| The graphics card is not used | Windows picks the integrated one | Asks Windows for the high-performance card |

It can also give Creality Print a high priority, permanently or with a shortcut on the desktop.

These causes were found in the crash reports and in the logs of version **7.3.1.6378**. Later versions may not need every fix.

## How to use it

1. Install the [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) and close Creality Print.
2. Download the ZIP from the [latest release](https://github.com/tiadiff/Creality-SparkX-Optimizer/releases/latest), extract it and start `SparkXOptimizer.exe`.
3. Press **1-CLICK FULL OPTIMIZATION**, then **Launch**.

From a script or a shortcut, without the window:

```bat
SparkXOptimizer.exe --optimize
```

If you have cloned the repository, `Avvia_SparkX_Optimizer.bat` builds the program and opens a menu, in Italian, with every fix on its own:

![Menu of the Creality Print optimizer, with full optimization, graphic interface, high priority and desktop shortcut](docs/images/creality-print-optimizer-menu.png)

`Fix_SendPrint_Dialog.bat` only fixes the *Send Print* window. It asks for administrator rights, because that page is in the folder of the program.

## Is it safe?

- **There is a backup.** Before any change the settings and the printer profiles are copied to `%APPDATA%\Creality\Creality Print\7.3\SparkX_Backups`. *Restore Defaults* puts back the most recent copy, and every run makes a new one: the oldest folder has your first settings. The original *Send Print* page stays beside the changed one, as `index.html.bak`.
- **Your presets and filaments are not touched.**
- **One fix changes the G-code.** At color changes, in timelapses and at the end of the print the nozzle goes up straight instead of in a spiral.
- An update of Creality Print can undo the fixes. In that case, run the tool again.

## Build from source

You need Windows and the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

```powershell
git clone https://github.com/tiadiff/Creality-SparkX-Optimizer.git
cd Creality-SparkX-Optimizer
dotnet build -c Release
```

## Contributing

Does another version of Creality Print freeze or crash? [Open an issue](https://github.com/tiadiff/Creality-SparkX-Optimizer/issues) with the version, the model of the printer and what you were doing.

## More for the Creality SparkX i7

[**Awesome SparkX i7**](https://github.com/tiadiff/awesome-sparkx-i7) collects the tools, models and guides that everybody has made for this printer. These are mine:

| Project | What it is for |
| :--- | :--- |
| [CronoPrint](https://github.com/tiadiff/Creality-SparkX-CronoPrint) | Print history, costs, filament spools, statistics and maintenance |
| [Vision AI](https://github.com/tiadiff/Creality-Print-VisionAI) | Spaghetti detection and a sharper camera inside Creality Print |
| [Tray widget](https://github.com/tiadiff/creality-sparkx-widgety) | The state of the print next to the Windows clock |
| [Melody Studio](https://github.com/tiadiff/Creality-PrintMelody) | Your own start, end and alert sounds |
| [Pen Plotter Studio](https://github.com/tiadiff/Creality-SparkX-PenPlotter) | Drawings on paper, with a pen beside the nozzle |
| [CAD and STL models](https://github.com/tiadiff/SPARKX-i7-CFS-Nano-CAD-Files) | The printer with and without CFS Nano, for FreeCAD and Blender |

## License

[MIT](LICENSE). Creality, Creality Print and SPARKX are trademarks of Shenzhen Creality 3D Technology Co., Ltd. This project is not affiliated with Creality.
