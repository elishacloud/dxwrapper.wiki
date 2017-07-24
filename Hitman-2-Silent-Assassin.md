![Hitman 2](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Hitman%202%20Silent%20Assassin/Hitman2.png)

### Status
_Supported on Windows 10_

I am using the version of Hitman 2 Silent Assassin from [GOG](https://www.gog.com/game/hitman_2_silent_assassin).

### Problem
The problem I had with Hitman 2 was that the game was either all gray or all black.  I was completely unable to play the game on Windows 10.  I tried switching the game to use the `RenderOpenGL.dll` file in the 'Hitman2.ini' but then it crashed.
![Hitman 2 black screen](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Hitman%202%20Silent%20Assassin/Hitman2-Black.png)

### Solution
The solution was to use the `d3d8to9` option. However when I first tried enabling the option it was better but some of the textures were still missing.  This required some fixes in `d3d8to9` to change how VertexShaders were compiled.  See this thread [here](https://github.com/crosire/d3d8to9/issues/17) for how I solved the missing textures with `d3d8to9`.  This solved the issues with RenderD3D.dll.  As far as the crash with RenderOpenGL.dll, this was solved by the using the `HandleExceptions` option which is enabled by default.

### Installation
In order to install the Windows 10 patch for Hitman 2 Silent Assassin you can follow these steps:

1. Download the fix below.
2. Unzip the files to your Hitman 2 Silent Assassin installation folder (where the `hitman2.exe` file exists).
3. For me I had to disable `F5 Glove` from the Game Configuration (config.exe).
4. I also set the `Texture Filter` to 'Bilinear' and the `Anti-Aliasing` to 'Off' in the `Graphics Options` in the game.  I am not sure if this is needed for everyone but it was needed for me.

If you run into issues also check the compatibility settings. I am running with the following compatibility settings.
![Hitman 2 Compatibility](https://raw.githubusercontent.com/elishacloud/wiki-attachments/master/dxwrapper/Games/Hitman%202%20Silent%20Assassin/Compatibility.png)

### Download
Here is the [Download](https://github.com/elishacloud/wiki-attachments/raw/master/dxwrapper/Games/Hitman%202%20Silent%20Assassin/hitman2-fix.zip) for the patch to fix Hitman 2 Silent Assassin on Windows 10.

This download contains 2 files:
* dsound.dll
* dsound.ini