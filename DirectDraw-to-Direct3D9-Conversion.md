# Dd7to9 Introduction

Over the past couple of years I have been working on creating a feature to be able to convert ddraw's DirectDraw/Direct3D to Direct3D 9 (d3d9).  The goal of this project is to fix compatibility issues with older games that use ddraw, as well allowing these games to use newer tools that require Direct3D 9 or higher.

The feature is built in [dxwrapper](https://github.com/elishacloud/dxwrapper) and is called `Dd7to9`. So far most of the DirectDraw APIs have been implemented, while only a handfull of the Direct3D APIs have been implemented.

_Note: To view the status of the **DirectDraw to Direct3D9 Conversion** check out the [Status Page](/elishacloud/dxwrapper/wiki/DirectDraw-to-Direct3D9-Conversion-Status)._

## Installation

To use this feature you can do the following:
1. Download the latest dxwrapper [release](https://github.com/elishacloud/dxwrapper/releases).
2. Extract `ddraw.dll`, `dxwrapper.dll` and `dxwrapper.ini` files from the release and copy it to the game folder.
3. Open the `dxwrapper.ini` file and enable the `Dd7to9` feature.
4. Disable all application compatibility setting in the application.
5. Start the game and enjoy.

## Troubleshooting

If you run into issues try the following things:
* If the game is running in a window and graphics look messed up, try:
  * disable in-game windowed mode and use fullscreen. `Dd7to9` does not fully support in-game windowed mode for many games.
  * enabling `FullscreenWindowMode`.  Some older games may not have a fullscreen option, using this option may override the game and set it to fullscreen.
* If the movies/videos are not showing up or just displaying as black, try:
  * enabling `FullscreenWindowMode`.  Some older games use a mixture of GDI and ddraw.  With Direct3D 9 a surface can only be shared with GDI when using windowed mode.
* If the game crashes after alt+tab, try:
  * enabling the `DdrawEmulateSurface`.  This preserves the surface memory to fix bugs in some older games.
* If the game crashes, try:
  * enabling the `DdrawEmulateSurface`.  This preserves the surface memory to fix bugs in some older games.
  * enabling the `SingleProcAffinity`.  Some games are not properly synchronized to run on multiple CPU cores, or simply don't properly handle powerful CPUs.
  * setting `DdrawLimitDisplayModeCount` to a value between 32 and 145.  Some older games cannot handle a large number of display mode options.
  * enabling the `HandleExceptions`.  This option tries to fix several common exceptions, such as the divide by zero exception in old games that were trying to calculate the CPU speed.
  * running the game with administrator rights.  Some older games require admin rights to function properly.
  * making sure you are using the software rendering and **not** 3D rendering, if the game supports it.  Currently this only works with the 2D APIs.  Some games only support 3D rendering and won't work with this feature.

## Table Key
Note | --Status--
-- | --
| The game is fully functional. | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
| The game is functional but has some issues. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
| The game is either not functional at all or unplayable. | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None

_Note: Below are the status of games and whether they work with the `Dd7to9` DirectDraw to Direct3D9 conversion feature._

## Supported 2D Games (DirectDraw)

Game | Notes | -Support-
-- | -- | --
Abe's Oddysee | Requires `DdrawEmulateSurface` to allow alt+tab | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Age of Wonders: Shadow Magic | Only works if Direct3D is disabled | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Age of Wonders 2 | Only works if Direct3D is disabled | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Alien Nations | Requires "Hardware Accelerator" option to be disabled | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
American Conquest | Requires `FullscreenWindowMode` for videos and may require using `dsound.dll` as the stub | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
American Conquest: Fight Back | Requires FullscreenWindowMode for videos and may require using `dsound.dll` as the stub | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Amerzone | Missing textures after starting the game | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Anno 1602: Creation of a New World | recommended to use DdrawEmulateSurface to fix issues when switching resolutions | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Arcanum Of Steamworks and Magick Obscura | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Atlantis: The Lost Tales (DirectDraw1) | Textures on faces missing | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Atlantis 2: Beyond Atlantis | May hang on newer versions of Windows 10 | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Atlantis 3: The New World | Requires running as admin and running with Windows 98 compatibility mode | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Bad Mojo | Uses GDI for most of the game | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Baldurs Gate 1+2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Blood II: The Chosen | Requires using software renderer (If there are issues select "S3 Virge" video card under Advanced settings) | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Caesar 3 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Call To Power 2 | Recommended to use `DdrawWriteToGDI` to fix some performance issues | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
[Castle Adventure](https://github.com/elishacloud/Castle-Adventure) | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Chris Sawyer's Locomotion | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Close Combat 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Close Combat 3 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Close Combat 4 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Close Combat 5 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Command & Conquer Gold | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Command & Conquer: Tiberian Sun | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Command & Conquer: Red Alert | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Command & Conquer: Red Alert 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Commandos | Requires enabling `FullscreenWindowMode` and `DdrawOverrideBitMode` to `16` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Commandos 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Commandos BCD | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Corsairs Gold | Memory Error | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
[Creatures 2: The Albian Years](https://github.com/elishacloud/dxwrapper/wiki/Creatures-2:-The-Albian-Years) | Requires enabling `DdrawWriteToGDI` and setting `DdrawOverrideBitMode` to `16` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Creatures 3: Exodus | Requires enabling `DdrawWriteToGDI` and setting `DdrawOverrideBitMode` to `16` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Cultures | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Cultures 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Dark Reign | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Deadlock II | Requires enabling `DdrawWriteToGDI` and setting `DdrawOverrideBitMode` to `16` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Deathtrap Dungeon | Requires using `win32.dll` as the stub | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Deus | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
DOSBox | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
[Diablo](https://github.com/elishacloud/dxwrapper/wiki/Diablo) | Corrupted images in menu | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
[Diablo Hellfire](https://github.com/elishacloud/dxwrapper/wiki/Diablo-Hellfire) | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Diablo Spawn | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Digger XP | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Dracula 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Dune 2000 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Europa 1400: Gold Edition | FourCCs and Overlays are not implemented | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Gangsters: Organized Crime | Uses GDI (FlipToGDISurface) | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Geneforge Saga 1 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Geneforge Saga 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Geneforge Saga 3 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Geneforge Saga 4 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
God of Nea | Requires enabling `DdrawWriteToGDI` and setting `DdrawOverrideBitMode` to `16` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Heroes of Might & Magic 3 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Heroes of Might & Magic 4 | Requires fullscreen mode in game settings | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Icewind Dale: Complete | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Icewind Dale 2: Complete | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
InkBall | Hangs using GetSurfaceFromDC could not lock surface because it is in device context | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Interstate 76 | Hangs when starting a game | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Interstate 82 | Crashes after starting a game | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Invictus: In the Shadow of Olympus | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Jagged Alliance 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Jagged Alliance 2: Unfinished Business | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Jagged Alliance 2: Wildfire | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Jazz Jackrabbit 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Killing Time | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
King's Quest 8 | Requires running in DirectDraw (Software) mode, can be configured by modifying `Options.cs` and setting this line `assignGModeName Software` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Knights and Merchants: The Peasants Rebellion | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Konung 1 | Requires `FullscreenWindowMode` for movies | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Konung 2 | Requires `FullscreenWindowMode` for movies | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Lionheart: Legacy of the Crusader | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Majesty Gold HD | Requires windowed mode to be disabled in the MajXPrefs under `%userprofile%\Documents\My Games\MajestyHD\` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Mega Man X4 | Requires `FullscreenWindowMode` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Metal Gear Solid | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Monster Truck Madness 2 | Requires software rendering, need to click through a black screen when starting a race | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Moto Racer | Requires "DirectX 3D" option disabled and `EnableVSync` enabled to slow down menu animation | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Moto Racer 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Myst III: Exile | Requires playing in software mode, | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Nethergate Resurrection | Part of the background is cut off on some of the menus when starting a new game | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
NOX | Screen freezes after playing intro video | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Outlaws + A Handful of Missions | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Pacific General | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Patrician 3 | Requires setting `DdrawLimitDisplayModeCount` to `145` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Pax Imperia Eminent Domain | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Pharaoh Gold | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Planescape Torment | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Police Quest: SWAT 2 | Requires enabling `DdrawWriteToGDI` and setting `DdrawOverrideBitMode` to `16` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Populous: The Beginning | Requires the non-3D version and `DdrawEmulateSurface`, videos are not clear | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Port Royale | FourCC and D3DFMT_DXT1 not Implemented | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Port Royale 2 | FourCC and D3DFMT_DXT1 not Implemented | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Pro Pinball Big Race USA | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Pro Pinball Fantastic Journey | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Rage of Mages | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Rage of Mages II | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Return of TIM | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Requiem: Avenging Angel | Continuous screen flashes when playing game, issue seems to be with FlipToGDISurface() | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Runaway: A Road Adventure | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Sanitarium | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Septerra Core | Recommended to enable `DdrawEmulateSurface` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SimCity 3000 | Landscape is missing items | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
SimCopter | Requires `FullscreenWindowMode` for intro movies, sometimes crashes shortly after starting the game on newer versions of Windows 10 | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Shadow Watch | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Shogo | Requires software rendering | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Star Wars: Galactic Battlegrounds | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Star Wars: Jedi Knight Dark Forces 2 | Requires 3D acceleration disabled and if using GOG version requires launching JK directly and bypassing GOG | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Star Wars: Jedi Knight Mysteries of the Sith | Requires 3D acceleration disabled and if using GOG version requires launching JK directly and bypassing GOG | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Star Wars: X-Wing vs TIE Fighter | Requires `Power VR 3D Card` to be disabled | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
StarCraft | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
StarCraft: Broodwars | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Stronghold | Note: if display looks messed up in the game try changing the resolution. | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Stronghold Crusader | Note: if display looks messed up in the game try changing the resolution. | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Stronghold Crusader Extreme HD | Note: if display looks messed up in the game try changing the resolution. | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Stronghold HD | Note: if display looks messed up in the game try changing the resolution. | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Throne of Darkness | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
TIM Even More Contraptions | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Tomb Raider 2 | Requires software rendering and `FullscreenWindowMode` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Total Annihilation | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Twisted Metal 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Uprising: Join or Die | Hangs on some newer versions of Windows 10 | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Uprising 2: Lead and Destroy | Requires setting Windows 7 compatibility mode and running as Admin, has some graphical issues when playing videos and pulling up the exit menu | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
War Wind | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
War Wind II | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Warcraft 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
[WarGames](https://github.com/elishacloud/dxwrapper/wiki/WarGames) | Requires "Software Rasterizer" and `SingleProcAffinity` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Warhammer 40K: Chaos Gate | Requires using `dplayx.dll` as the stub | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
[Warhammer 40K: Final Liberation](https://github.com/elishacloud/dxwrapper/wiki/Final-Liberation:-Warhammer-Epic-40,000) | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Warhammer 40K: Rites of War | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Warlords 3: Darklords Rising | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Warlords Battlecry | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Warlords Battlecry 2 | Shadows on building and people are black squares | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Warlords Battlecry 3 | Requires running as admin and running with Windows 98 compatibility mode, shadows on building and people are black squares, hangs on some newer versions of Windows 10 | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
William’s Pinball Classics | Crashes | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Wing Commander IV | Does not show video after starting the game, FlipToGDISurface Not Implemented | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
WinQuake | Requires fullscreen mode in game settings | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Wizards and Warriors | Requires `FullscreenWindowMode` and may need `EnableVSync` to slow the game down a bit | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Worms 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Worms Armageddon | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Zeus and Poseidon | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full

## Supported 3D Games (Direct3D)

Game | Notes | -Support-
-- | -- | --
Age of Wonders | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Age of Wonders 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Arx Fatalis | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Avernum: Escape From The Pit | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Avernum 2: Crystal Souls | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
B-17 Flying Fortress: The Mighty 8th | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Battle Realms Complete | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Battle Isle: The Andosia War | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Blood 2: The Chosen | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Codemaster's Colin McRae Rally 1 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Codemaster's Colin McRae Rally 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Codename Outbreak | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Conquest: Frontier Wars | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Combat Mission: Beyond Overlord | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Croc 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Dark Reign 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Darkstone | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Descent 3 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Diablo 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Disciples 2: Gold Elves | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Divine Divinity | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Dungeon Keeper 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Earth 2150 Trilogy: Escape from the Blue Planet | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Empire Earth Gold | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Empire Earth: The Art of Conquest | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Enemy Engaged: Comanche vs Hokum | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Etherlords | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Etherlords II | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Europa 1400: Gold Edition | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Evolva | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Evil Islands | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
FA-18E Super Hornet | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Gorky 17 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Gothic | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Gothic 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Hitman: Codename 47 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Hogs of War | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
King's Quest 8 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Knight Rider | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Knight Rider 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Legacy of Kain: Soul Reaver | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
MechWarrior 4 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Might and Magic VIII: Day of the Destroyer | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Might and Magic IX | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Monster Truck Madness 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Moto Racer | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Moto Racer 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Myst III Exile | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Populous: The Beginning | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Raymond 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Redline | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Return to Krondor | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Revenant | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Sacred Gold | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Shogo | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Simon the Sorcerer 3D | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Silent Hunter II | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Speed Busters | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Star Trek Armada 1 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Star Trek Starfleet Academy | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Star Trek Starfleet Command | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Star Wars Rebellion | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Star Wars Rogue Squadron 3D | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Star Wars X-Wing Alliance | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
StarTopia | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
SWAT 3: Tactical Game of the Year Edition | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
The Longest Journey | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
The Nations Gold | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
The Settlers IV Gold | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
The Summoner | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Tom Clancy's Rainbow Six | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Tomb Raider 3 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Tomb Raider 4 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Tomb Raider 5 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Ultima IX Ascension | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Unreal Gold | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Unreal Tournament GOTY | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Vampire: The Masquerade | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
WarGames | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Wizardry 8 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Wizards and Warriors | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
X-COM Interceptor | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None

_Note: To view the status of the **DirectDraw to Direct3D9 Conversion** check out the [Status Page](/elishacloud/dxwrapper/wiki/DirectDraw-to-Direct3D9-Conversion-Status)._