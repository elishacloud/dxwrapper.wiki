![Conquest: Frontier Wars](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Conquest%20Frontier%20Wars/Conquest.png)

### Status

_Supported on Windows 10_

I am using the version of _Conquest: Frontier Wars_ from [GOG](https://www.gog.com/game/conquest_frontier_wars).

_Patch updated: August 10th, 2020_

### Problem

The first problem I had with _Conquest: Frontier Wars_ was that the game would crash shortly after starting.  Also, the mission briefing would play with no sound.

### Solution

First of all, some people have suggested to fix this by updating the `conquest.ini` file and changing line 53 from `IRenderPipeline = RendSft` to this `IRenderPipeline = Rend0`.  This change may work for some people, but it changes the rendering engine used for _Conquest: Frontier Wars_.  You can try that change, but this patch does not require you to change the _Conquest: Frontier Wars_ settings.

To fix the crash, this patch includes several things that are used to help fix this issue.  This uses the [`DDrawCompat`](https://github.com/narzoul/DDrawCompat) v2.0.  Other versions seem to have different issues with the game.  Next this uses the [DxWrapper's](https://github.com/elishacloud/dxwrapper) DirectDraw/Direct3D wrapper.  This tells DxWrapper to enable a few additional fixes.  And finally, this change enables the [`Dinputto8`](https://github.com/elishacloud/dinputto8) which updates the game to use DirectInput8 rather than DirectInput.

The issues with the sound not working during the mission intros and other places, happened because a missing codec.  This happens commonly when new Windows 10 Semi-Annual updates are installed.  Somehow when updating to a newer version of Windows 10 the codec is removed/broken.  Reinstalling the game or repairing the game fixes this.

### Installation

In order to install the Windows 10 patch for Conquest: Frontier Wars you can follow these steps:  
 1. Download the fix below.
 2. Unzip the files to your _Conquest: Frontier Wars_ installation folder (where the `Conquest.exe` file exists).
 3. If you have sound issues repair or reinstall the game.  See note 2 below.
 4. Start the game and enjoy!

Note 1: If you run into issues check the compatibility settings.  I am running with the following compatibility settings:

![Compatibility Settings](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Conquest%20Frontier%20Wars/Compatibility.png)

Note 2: You can fix this by either reinstalling the game or if you are using [GOG Galaxy](https://www.gog.com/galaxy) you can fix this in GOG Galaxy by selecting the `Manage installation -> Verify / Repair` option.

### Download

Here is the [Download](https://github.com/elishacloud/wiki-attachments/raw/master/dxwrapper/Games/Conquest%20Frontier%20Wars/Conquest-fix.zip) for the patch to fix _Conquest: Frontier Wars_ on Windows 10.

This download contains 3 files:  
 - ddraw.dll
 - dxwrapper.dll
 - dxwrapper.ini
