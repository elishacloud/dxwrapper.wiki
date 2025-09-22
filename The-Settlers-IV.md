![The Settlers IV](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/The%20Settlers%20IV/The%20Settlers%20IV.png)

### Status

_Supported on Windows 10/11_

I am using the version of _The Settlers IV_ from [GOG](https://www.gog.com/game/the_settlers_4_gold_edition).

_Patch updated: September 22nd, 2025_

### Problem

The problem I had with _The Settlers IV_ was that the game gave an error on Windows 10, that said:

```text
Software 3D: Error initializing Graphic Interface!
Software 3D Fehler beim Starten der Grafikausgabe!

Hardware 3D: Error initializing Graphic Interface!
Hardware 3D Fehler beim Starten der Grafikausgabe!
```

![The Settlers Error](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/The%20Settlers%20IV/Settlers-Error.png)

### Solution

After looking at each DirectDraw function call that the game called, before it errored out, I was able to find out that the issue was with the [GetCaps](https://msdn.microsoft.com/en-us/library/windows/desktop/gg426143(v=vs.85).aspx) function.  I isolated it to the `dwVidMemTotal` and `dwVidMemFree` values of the [DDCAPS](https://msdn.microsoft.com/en-us/library/windows/desktop/gg426101(v=vs.85).aspx) structure.  It seems that the video memory was too much for the game to handle.  I added a fix [here](https://github.com/elishacloud/dxwrapper/commit/ea5ccd43c5d0efcd6f83c72f3f977cd410b00d97) to limit the video memory size that is seen by the game.

### Installation

In order to install the Windows 10/11 patch for _The Settlers IV_ you can follow these steps:

 1. Download the fix below.
 2. Unzip the files to your _The Settlers IV_ installation 'Exe' folder (where the `S4_Main.exe` file exists).
 3. Start the game and enjoy!

If you run into issues check the compatibility settings.  I am running with the following compatibility settings:

![Compatibility Settings](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/The%20Settlers%20IV/Compatibility.png)

### Download

Here is the [Download](https://github.com/elishacloud/wiki-attachments/raw/master/dxwrapper/Games/The%20Settlers%20IV/S4_Main_fix.zip) for the patch to fix _The Settlers IV_ on Windows 10.

This download contains 3 files:
 - ddraw.dll
 - dxwrapper.dll
 - dxwrapper.ini

### Editor Fix

In order to install the patch for the Editor (S4Editor.exe) you can follow these steps:

 1. Download the fix here: [S4Editor-fix.zip](https://github.com/elishacloud/wiki-attachments/raw/master/dxwrapper/Games/The%20Settlers%20IV/S4Editor-fix.zip)
 2. Unzip the files to your _The Settlers IV_ 'Editor' folder (where the `S4Editor.exe` file exists).
 3. Start the Editor, it should run fine after that.
