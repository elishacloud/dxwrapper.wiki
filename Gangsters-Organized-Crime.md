![Gangsters Organized Crime](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Gangsters%20Organized%20Crime/Gangsters.png)

### Status

_Playable on Windows 10/11_

I am using the version of _Gangsters Organized Crime_ from [GOG](https://www.gog.com/game/gangsters_organized_crime).

_Patch updated: June 9th, 2025_

### Problem

The problem with _Gangsters Organized Crime_ is that when the game starts on Windows 10/11 all the buttons are blank.

![Gangsters  blank buttons](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Gangsters%20Organized%20Crime/Gangsters-error.png)

### Solution

After some troubleshooting I was able to figure out that `DDrawCompat` was able to partially fix this issue.  It was able to restore the text to the buttons however there were still a few problems.  First of all 'gangsters.exe' only loaded the system 'ddraw.dll' and I was unable to get it to load the local 'ddraw.dll'.  After running Process Monitor I found out that 'dsound.dll' could be used for this if I hooked the 'ddraw.dll' API's.  However, a second problem was that `DDrawCompat` only hooked the `DirectDrawCreate` and `DirectDrawCreateEx` API's but for _Gangsters Organized Crime_ the `DllGetClassObject` API needed to be hooked also (see [this](https://github.com/narzoul/DDrawCompat/issues/15#issuecomment-317542747) thread for more details).

### Installation

In order to install the Windows 10/11 patch for _Gangsters Organized Crime_ you can follow these steps:

1. Download the fix below.
2. Unzip the files to your _Gangsters Organized Crime_ installation folder (where the 'gangsters.exe' file exists).
3. If you are using Nvidia disable G-Sync/Vsync for this game (see [here](https://www.gog.com/forum/gangsters_organized_crime/broken_on_windows_10_as_well/post25)).
4. Start the game and enjoy!

If you run into issues also check the compatibility settings. I am running with the following:

![Compatibility](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Gangsters%20Organized%20Crime/Compatibility.png)

Here is the [Download](https://github.com/elishacloud/wiki-attachments/raw/master/dxwrapper/Games/Gangsters%20Organized%20Crime/gangsters-fix.zip) for the patch to fix _Gangsters Organized Crime_ on Windows 10.

This download contains 4 files:

* ddraw.dll
* dsound.dll
* dxwrapper.dll
* dxwrapper.ini