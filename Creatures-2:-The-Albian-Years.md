![Creatures 2: The Albian Years](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Creatures%202%20The%20Albian%20Years/Creatures2.png)

### Status

_Supported on Windows 10_

I am using the version of _Creatures 2: The Albian Years_ from [GOG](https://www.gog.com/game/creatures_the_albian_years).

_Patch updated: August 10th, 2020_

### Problem

The problem I had with _Creatures 2: The Albian Years_ was that the game would crash every time I tried to start it.

![Creatures 2 Error](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Creatures%202%20The%20Albian%20Years/Creatures2-Error.png)

### Solution

After looking at where the error was coming from I isolated the issue to the [Blt()](https://docs.microsoft.com/en-us/windows/win32/api/ddraw/nf-ddraw-idirectdrawsurface7-blt) function.  Apparently _Creatures 2: The Albian Years_ checks the return value for each call and if there are any errors it exits the game.  The simple solution was to just return `DD_OK` for each call whether the call succeeded or not.

However, I wanted to troubleshoot this further.  It appears the the game sends `Blt()` calls with a bad `RECT`.  There are two cases of bad rects.  The first case it sends a rect where the left, right, top and bottom fields are all set to `0`.  For this the fix is just to replace the rect with a nullptr.  The second issue was that it would send in a rect that was one pixel larger than the surface size.  Newer versions of DirectDraw check this and fail if the rect is too large.  I added a fix for this here [6dbb314](https://github.com/elishacloud/dxwrapper/commit/6dbb314e2a832451316cc8493c2c04518211a0d4).

These fixes got the game to work most of the time with the native DirectDraw functions.  But there were still some performance and graphical issues.  To fix these I descided to use the [`Dd7to9`](https://github.com/elishacloud/dxwrapper/wiki/DirectDraw-to-Direct3D9-Conversion) feature of [DxWrapper](https://github.com/elishacloud/dxwrapper).  This game requires 16-bit color and it heavily uses GDI so `DdrawWriteToGDI` needs to be enabled and `DdrawOverrideBitMode` needs to be set to `16`.

### Installation

In order to install the Windows 10 patch for _Creatures 2: The Albian Years_ you can follow these steps:  
 1. Download the fix [below](#download).
 2. Unzip the files to your _Creatures 2: The Albian Years_ installation folder (where the `creatures2.exe` file exists).
 3. Set compatibility options for each executable in the Creatures 2 folder.  See note below.
 4. (Optional) If you are running the GOG version of the game then I recommend starting the game by running the `launcher.exe`, rather than the `start.exe` that was implemented by GOG.
 5. Start the game and enjoy!

Note: This must be set for **ALL** executables in the Creatures 2 folder, including `launcher.exe`, `creatures2.exe`, `BreedersKit.exe`, `ChroniclesKit.exe`, ... .  Some people report that they needed to disable all compatibility settings to get this to work.   For me, I am running with the following compatibility settings:

![Compatibility Settings](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Creatures%202%20The%20Albian%20Years/Compatibility.png)

### Download

Here is the [Download](https://github.com/elishacloud/wiki-attachments/raw/master/dxwrapper/Games/Creatures%202%20The%20Albian%20Years/Creatures2-fix.zip) for the patch to fix _Creatures 2: The Albian Years_ on Windows 10.

This download contains 3 files:  
 - ddraw.dll
 - dxwrapper.dll
 - dxwrapper.ini
