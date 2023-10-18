![Blood 2 The Chosen](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Blood%20II%20The%20Chosen/Blood%202.png)

### Status

_Supported on Windows 10_

I am using the version of _Blood 2 The Chosen_ from [GOG](https://www.gog.com/game/blood_2_the_chosen_expansion).

_Patch updated: October 1st, 2019_

### Problem

The problem I had with _Blood 2 The Chosen_ was that it would error out each time I tried to play the game on Windows 10.  The error would say "ERROR - Unable to set the video mode. (6929314)".

![Blood 2 The Chosen](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Blood%20II%20The%20Chosen/Blood%202%20Error.png)

### First Solution

There were several issues with _Blood 2 The Chosen_ on Windows 10.  Using `DxWnd` I was able to force the game to use 16bit color mode to resolve the error.  However the game would still show a border and would not go into fullscreen with out `DDrawCompat`.  It also did not seem to run as smooth without `DDrawCompat`.  However `DDrawCompat` would fail when using 16bit color mode.  So I had to update the code so that it would automatically fail over to 32bit mode if 16bit mode failed.  See check in [here](https://github.com/elishacloud/dxwrapper/commit/972eb1f50621b4b2e4a79022f9ed2b122d23e661).

Next I found out it would crash when using too high of resolution so added `DxWnd` to limit the resolution to 1280x960.  Finally `blood2.exe` would crash when clicking the "Display..." button so I had to use the winmm.dll stub to load dxwrapper.dll.

### Current Solution

Since the initial patch an updated experimental version of `DDrawCompat` has been released that fixes the border and the 16bit mode issue.

To fix the crash when using too high of resolution I'm using the dege high resolution patch, which can download from [here](http://dege.freeweb.hu/Patches/Patches.html).  Note: you need to download this separately, as I am not including this fix in my patch.

### Installation

In order to install the Windows 10 patch for _Blood 2 The Chosen_ you can follow these steps:  
 1. Download the fix below.  
 2. Download dege high resolution patch, which can download from [here](http://dege.freeweb.hu/Patches/Patches.html)
 3. Unzip the files in both of these patches into your _Blood 2 The Chosen_ installation folder (where the `blood2.exe` and `client.exe` files exist).
 4. Start the game and enjoy! 

If you run into issues check the compatibility settings.  Below are the compatibility settings I am using:

![Compatibility Settings](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Blood%20II%20The%20Chosen/Compatibility.png)

_Note: if you still have issues try opening the Advanced settings on the game launcher then clicking the "3D Cards…" button and select "S3 Virge"._

### Download

Here is the [Download](https://github.com/elishacloud/wiki-attachments/raw/master/dxwrapper/Games/Blood%20II%20The%20Chosen/blood2-fix.zip) for the patch to fix _Blood 2 The Chosen_ on Windows 10.  

This download contains 3 files:  
 - ddraw.dll
 - dxwrapper.dll
 - dxwrapper.ini