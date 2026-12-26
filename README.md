# Retro XP Tunner

XP Workshop is a single-file health, tweaking and repair tool for Windows XP SP3.

> **New and not tested on real Windows XP yet.** It has only passed tests on a simulated XP. Make a full disk image (for example with Clonezilla) before you use it.

## Download and run

1. Download [XP_Workshop.zip](https://github.com/cryss1988/Retro-XP-Tunner/raw/main/XP_Workshop.zip).
2. Unzip it into its own folder, for example `C:\XP Workshop`.
3. Double-click `XP_Workshop.hta`. Use an administrator account, because most changes need one.

There is nothing to install. The app is plain HTML and JScript, so you can read all of it in Notepad.

## Screens

| Screen | What it does |
| --- | --- |
| Health | Checks drives, memory, drivers, logs, firewall and missing game files. Changes no settings. |
| What changed? | Puts crashes, programs, drivers and updates in date order. |
| Crashes | Explains blue screens and suggests a likely driver. A best guess, not proof. |
| Processes | Task manager with a Microsoft / non-Microsoft filter. |
| Unlock | Finds what is holding a file or folder. |
| Startup | Turns startup programs on or off without deleting them. |
| Services | Explains services and locks the ones XP needs. |
| Tweaks | 46 optional settings, which you can save and load. |
| Repair | Disk check, system file check, network reset and more. |
| Tools | Starts trusted extras that you download yourself. |
| Undo | Puts back tweaks, startup items and service settings. |

The search box at the top covers the whole app.

## Optional extras

Extras are not included. Download them from their makers and unzip each one into its own subfolder of a folder called `Tools`, next to `XP_Workshop.hta`. The Tools screen then shows a Start button. For example:

- [ShellExView](https://www.nirsoft.net/utils/shexview.html) by NirSoft, into `Tools\ShellExView`. Finds Explorer add-ons that cause slow right-clicks or crashes.

The Tools screen lists the others and where to get them.

## Before you use it

- Undo does not cover ended programs, released files, the network reset or deleted temporary files.
- Do not use **Repair Windows files** if you have One-Core-API or unofficial patches. It can overwrite their files, and XP might not start.
- Windows XP no longer gets security updates. Do not use it for banking or important accounts.
- No warranty. Use it at your own risk.
