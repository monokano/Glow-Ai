![Glow Ai icon](img/icon.png)

[日本語](README.md) | **English**

# Glow Ai

A desktop app for macOS

## Download

[Glow-Ai-451.zip](https://github.com/monokano/Glow-Ai/releases/download/4.5.1/Glow-Ai-451.zip)
<br>[Release notes](https://github.com/monokano/Glow-Ai/releases)

## What it does

Glow Ai is a utility app that automatically opens Adobe Illustrator files (.ai / .ait / .eps) in the same version of Illustrator that created them.

If you open an Illustrator file in a version different from the one it was created in, the layout or the structure of its objects may change. To avoid trouble, you need to know exactly which version created the file and open it in that same version of Illustrator.

Glow Ai reads the version recorded inside the file, picks the Illustrator of the same version, and opens the file in it automatically.

![Glow Ai screenshot](img/window-450.png)

## How to use

If you associate .ai / .ait / .eps files with Glow Ai, just double-clicking a file launches Glow Ai, which identifies the version and opens the file in the right Illustrator.

### Setup: file association

1. Launch Glow Ai and choose "Preferences…" from its Dock menu
2. Under "File association" in the preferences, select Glow Ai and click the "Associate" button
3. If the "Import Icons" button is enabled, click it

If this does not change the association, select an .ai file in the Finder, choose "Get Info", select Glow Ai under "Open with", and click "Change All…". Do the same for .ait / .eps files.

### Use

1. Double-click an .ai / .ait / .eps file
2. Glow Ai launches and identifies the version that created the file
	- If an Illustrator of the matching version is found, the file opens in it automatically
	- If no Illustrator of the matching version is installed, or your confirmation is needed, a notification window appears

For details, choose "Glow Ai Help" from Glow Ai's Help menu.

## Requirements

macOS 13.5 Ventura or later (Universal Binary)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
