![Gangsters Organized Crime](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Gangsters%20Organized%20Crime/Gangsters.png)

### Status

_Playable on Windows 10_

I am using the version of _Gangsters Organized Crime_ from [GOG](https://www.gog.com/game/gangsters_organized_crime).

_Patch updated: October 1st, 2019_

### Problem

The problem with _Gangsters Organized Crime_ is that when the game starts on Windows 10 all the buttons are blank.

![Gangsters  blank buttons](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Gangsters%20Organized%20Crime/Gangsters-error.png)

### Solution

After some troubleshooting I was able to figure out that `DDrawCompat` was able to partially fix this issue.  It was able to restore the text to the buttons however there were still a few problems.  First of all 'gangsters.exe' only loaded the system 'ddraw.dll' and I was unable to get it to load the local 'ddraw.dll'.  After running Process Monitor I found out that 'dsound.dll' could be used for this if I hooked the 'ddraw.dll' API's.  However, a second problem was that `DDrawCompat` only hooked the `DirectDrawCreate` and `DirectDrawCreateEx` API's but for _Gangsters Organized Crime_ the `DllGetClassObject` API needed to be hooked also (see [this](https://github.com/narzoul/DDrawCompat/issues/15#issuecomment-317542747) thread for more details).

The third problem was that all the other the text on the game (besides the button text) was black, which meant that it blended into the background and was almost undecipherable.  For this I had to make some changes in the `Fullscreen` option of DxWrapper to refresh the screen each time a new page was loaded (see this code change [here](https://github.com/elishacloud/dxwrapper/commit/a067a4beece4e6331cf129a378372382989623d2)).

After applying these fixes the game works pretty good on Windows 10.  There are a couple of minor issues, such as: 1) the screen will flash briefly after switching pages, 2) during the configuration of the game the scroll bars remain fixed in place and don't refresh after their value changes and 3) the courser icon looks too large when using display custom scaling options (see [Menu misalignment on G:OC fix #4](https://github.com/elishacloud/dxwrapper/issues/4)).  I may look into fixing these issues later.

### Installation

In order to install the Windows 10 patch for _Gangsters Organized Crime_ you can follow these steps:

1. Download the fix below.
2. Unzip the files to your _Gangsters Organized Crime_ installation folder (where the 'gangsters.exe' file exists).
3. If you are using Nvidia disable G-Sync/Vsync for this game (see [here](https://www.gog.com/forum/gangsters_organized_crime/broken_on_windows_10_as_well/post25)).
4. Start the game and enjoy!

If you run into issues also check the compatibility settings. I am running with the following:

![Compatibility](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Gangsters%20Organized%20Crime/Compatibility.png)

Here is the [Download](https://github.com/elishacloud/wiki-attachments/raw/master/dxwrapper/Games/Gangsters%20Organized%20Crime/gangsters-fix.zip) for the patch to fix _Gangsters Organized Crime_ on Windows 10.

This download contains 3 files:

* dsound.dll
* dxwrapper.dll
* dxwrapper.ini