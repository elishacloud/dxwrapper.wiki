![Far Cry](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/FarCry/FarCry.jpg)

### Status

_Supported on Windows 10_

I am using the [GOG](https://www.gog.com/game/far_cry) version of Far Cry.

_Patch updated: October 1st, 2019_

### Problem

The problem with Far Cry was that land masses did not reflect on the water on Windows 10.

![Far Cry no reflection](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/FarCry/FarCry%20-%20no%20reflection.png)

### Solution

The problem was that the clip planes would get corrupted.  See [here](https://github.com/elishacloud/dxwrapper/issues/5#issuecomment-378371756) for more details.  Added feature to cache the clip planes to fix the water reflections.

Special thanks to [@CookiePLMonster](https://github.com/CookiePLMonster/SilentPatchFarCry) for finding the fix!

![FarCry - with reflections](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/FarCry/FarCry%20-%20reflection.png)

### Installation

In order to install the Windows 10 patch for Far Cry you can follow these steps:  
 1. Download the fix below.  
 2. Unzip the files to your Far Cry `Bin32` installation folder (where the `FarCry.exe` file exists).  
 3. Start the game and enjoy!  

If you run into issues check the compatibility settings.  I am running with the following compatibility settings:

![Compatibility Settings](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/FarCry/Compatibility.png)

### Download

Here is the [Download](https://github.com/elishacloud/wiki-attachments/raw/master/dxwrapper/Games/FarCry/FarCry-fix.zip) for the patch to fix Far Cry on Windows 10.

This download contains 3 files:  
 - d3d9.dll
 - dxwrapper.dll
 - dxwrapper.ini

### Other Links

Also check out [SilentPatchFarCry](https://github.com/CookiePLMonster/SilentPatchFarCry).