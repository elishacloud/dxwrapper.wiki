![Hitman 2](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Hitman%202%20Silent%20Assassin/Hitman2.png)

### Status

_Supported on Windows 10/11_

I am using the version of _Hitman 2 Silent Assassin_ from [GOG](https://www.gog.com/game/hitman_2_silent_assassin).

_Patch updated: October 17th, 2023_

### Problem

The problem I had with _Hitman 2_ was that the game was either all gray or all black.  I was completely unable to play the game on Windows 10.  I tried switching the game to use the `RenderOpenGL.dll` file in the 'Hitman2.ini' but then it crashed.
![Hitman 2 black screen](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Hitman%202%20Silent%20Assassin/Hitman2-Black.png)

### Solution

The solution was to use the `d3d8to9` option. However when I first tried enabling the option it was better but some of the textures were still missing.  This required some fixes in `d3d8to9` to change how VertexShaders were compiled.  See this thread [here](https://github.com/crosire/d3d8to9/issues/17) for how I solved the missing textures with `d3d8to9`.  This solved the issues with RenderD3D.dll.  As far as the crash with RenderOpenGL.dll, this was solved by the using the `HandleExceptions` option which is enabled by default.

### Installation

In order to install the Windows 10/11 patch for _Hitman 2 Silent Assassin_ you can follow these steps:

1. Download the fix below.
2. Unzip the files to your _Hitman 2 Silent Assassin_ installation folder (where the `hitman2.exe` file exists).
3. Disable `F5 Glove` from the Game Configuration (config.exe).
4. Set the `Texture Filter` to 'Trilinear' and `Anti-Aliasing` to 'Off' in the `Graphics Options` in the game.  Note: If you want to enable Anti-Aliasing you can do that via the `dxwrapper.ini` file.
5. Start the game and enjoy!

If you run into issues also check the compatibility settings. I am running with the following compatibility settings.

![Hitman 2 Compatibility](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Hitman%202%20Silent%20Assassin/Compatibility.png)

### Download

Here is the [Download](https://github.com/elishacloud/wiki-attachments/raw/master/dxwrapper/Games/Hitman%202%20Silent%20Assassin/hitman2-fix.zip) for the patch to fix _Hitman 2 Silent Assassin_ on Windows 10/11.

This download contains 3 files:
* d3d8.dll
* dxwrapper.dll
* dxwrapper.ini