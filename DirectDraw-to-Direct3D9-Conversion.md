# Dd7to9 Introduction

Over the past couple of years I have been working on creating a feature to be able to convert ddraw's DirectDraw/Direct3D to Direct3D 9 (d3d9).  The goal of this project is to fix compatibility issues with older games that use ddraw, as well allowing these games to use newer tools that require Direct3D 9 or higher.

The feature is built in [dxwrapper](https://github.com/elishacloud/dxwrapper) and is called `Dd7to9`. So far most of the DirectDraw APIs have been implemented and, while many of the Direct3D APIs have been implemented, the Direct3D support is still limited.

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
* If the movies/videos are not showing up or just displaying as black, try:
  * enabling `FullscreenWindowMode`.  Some older games use a mixture of GDI and ddraw.  With Direct3D 9 a surface can only be shared with GDI when using windowed mode.
* If the game crashes after alt+tab, try:
  * enabling the `DdrawEmulateSurface`.  This preserves the surface memory to fix bugs in some older games.
* If the game crashes, try:
  * enabling the `DdrawEmulateSurface`.  This preserves the surface memory to fix bugs in some older games.
  * enabling the `SingleProcAffinity`.  Some games are not properly synchronized to run on multiple CPU cores, or simply don't properly handle powerful CPUs.
  * enabling `DdrawDisableDirect3DCaps`.  Some games will auto-switch to Direct3D and disabling the caps can allow them to use software rendering, which is needed for some games.
  * setting `DdrawLimitDisplayModeCount` to a value between 32 and 145.  Some older games cannot handle a large number of display mode options.
  * enabling the `HandleExceptions`.  This option tries to fix several common exceptions, such as the divide by zero exception in old games that were trying to calculate the CPU speed.
  * running the game with administrator rights.  Some older games require admin rights to function properly.
  * making sure you are using the software rendering and **not** 3D rendering, if the game supports it.  Currently this only works with the 2D APIs.  Some games only support 3D rendering and won't work with this feature.
* If the game graphics looks messed up, try:
  * setting `DdrawOverrideBitMode` to a value of 16.  Some older games the display mode to be set to 16-bit colors.
  * enabling `DdrawDisableDirect3DCaps`.  Some games will auto-switch to Direct3D and disabling the caps can allow them to use software rendering, which is needed for some games.
* If in-game text is not working, try:
  * enabling `FullscreenWindowMode`.  Some older games use a mixture of GDI and ddraw.  With Direct3D 9 a surface can only be shared with GDI when using windowed mode.
* If the game runs too fast, try:
  * setting `LimitPerFrameFPS` to `29.963` or `59.933` or `119.933` (many other values will work, these are just some common ones).
* If the game runs too slow, try:
  * enabling `DdrawAutoFrameSkip`.

## Table Key
Note | --Status--
-- | --
| The game is fully functional. | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
| The game is functional but has some issues. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
| The game is either not functional at all or unplayable. | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
| The game has not been tested with the latest build and support is unknown. | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown

_Note: Below are the status of games and whether they work with the `Dd7to9` DirectDraw to Direct3D9 conversion feature._

## Supported 2D Games (DirectDraw)

Game | Notes | -Support-
-- | -- | --
Abe's Oddysee | Recommended to enable `DdrawRemoveInterlacing` to remove interlacing, and `DdrawEmulateSurface` to allow alt+tab | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Age of Empires | Requires `FullscreenWindowMode` for videos | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Age of Wonders: Shadow Magic | Only works if Direct3D is disabled, and requires `FullscreenWindowMode` for certian Nvidia cards | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Age of Wonders 2 | Only works if Direct3D is disabled, and requires `FullscreenWindowMode` for certian Nvidia cards | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Alien Nations | Requires "Hardware Accelerator" option to be disabled | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
American Conquest | Requires `FullscreenWindowMode` for videos and may require using `dsound.dll` as the stub | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
American Conquest: Fight Back | Requires FullscreenWindowMode for videos and may require using `dsound.dll` as the stub | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Amerzone | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Anno 1602: Creation of a New World | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Arcanum Of Steamworks and Magick Obscura | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Atlantis: The Lost Tales (DirectDraw1) | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Atlantis 2: Beyond Atlantis | May require running with Windows 98 compatibility mode on Windows 11 | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Atlantis 3: The New World | Does not work on Windows 11 | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Bad Mojo | Uses GDI for most of the game | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Baldurs Gate 1+2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Blood II: The Chosen | Requires using software renderer (If there are issues select "S3 Virge" video card under Advanced settings) | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Caesar 3 | Requires setting `DdrawOverrideBitMode` to 16 for windowed mode | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Call To Power 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
[Castle Adventure](https://github.com/elishacloud/Castle-Adventure) | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Chris Sawyer's Locomotion | Many have issues selecting in-game resolutions | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Close Combat 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Close Combat 3 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Close Combat 4 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Close Combat 5 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Command & Conquer Gold | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Command & Conquer: Tiberian Sun | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Command & Conquer: Red Alert | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Command & Conquer: Red Alert 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Commandos | May requires using wsock32.dll stub, requires enabling `DdrawCreateDeviceEarly` and setting `DdrawOverrideBitMode` to `16` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Commandos 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Commandos BCD | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Corsairs Gold | Uses adraw.dll for GOG version, and requires `DdrawWriteToGDI` for videos and mouse input | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
[Creatures 2: The Albian Years](https://github.com/elishacloud/dxwrapper/wiki/Creatures-2:-The-Albian-Years) | Requires setting `DdrawOverrideBitMode` to `16` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Creatures 3: Exodus | Requires setting `DdrawOverrideBitMode` to `16` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Cultures | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Cultures 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Dark Reign | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Deadlock II | Requires enabling `DdrawReadFromGDI` and `DdrawWriteToGDI` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Deathtrap Dungeon | Requires using `win32.dll` as the stub | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Deus | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
DOSBox | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
[Diablo](https://github.com/elishacloud/dxwrapper/wiki/Diablo) | Corrupted images in menu | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
[Diablo Hellfire](https://github.com/elishacloud/dxwrapper/wiki/Diablo-Hellfire) | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Diablo Spawn | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Digger XP | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Dracula 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Dune 2000 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Europa 1400: Gold Edition | FourCCs and Overlays are not implemented | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Gangsters: Organized Crime | Uses GDI (FlipToGDISurface) | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Geneforge Saga 1 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Geneforge Saga 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Geneforge Saga 3 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Geneforge Saga 4 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
God of Nea | Requires setting `DdrawOverrideBitMode` to `16` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Heroes of Might & Magic 3 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Heroes of Might & Magic 4 | May require changing in-game resolution after starting game, switching between in-game windowed and fullscreen mode does not always work right | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Icewind Dale: Complete | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Icewind Dale 2: Complete | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
InkBall | Hangs using GetSurfaceFromDC could not lock surface because it is in device context | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Interstate 76 | Recommend setting `LimitPerFrameFPS` to 29.963 to slow down the game | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Interstate 82 | Crashes after starting a game | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Invictus: In the Shadow of Olympus | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Jagged Alliance 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Jagged Alliance 2: Unfinished Business | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Jagged Alliance 2: Wildfire | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Jazz Jackrabbit 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Killing Time | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
King's Quest 8 | Requires running in DirectDraw (Software) mode, can be configured by modifying `Options.cs` and setting this line `assignGModeName Software` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Knights and Merchants: The Peasants Rebellion | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Konung 1 | Recommended enabling `ForceExclusiveFullscreen` or `FullscreenWindowMode` for movies | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Konung 2 | Recommended enabling `ForceExclusiveFullscreen` or `FullscreenWindowMode` for movies | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Legal Crime | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Lionheart: Legacy of the Crusader | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Majesty Gold HD | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Mega Man X4 | Requires `FullscreenWindowMode` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Metal Gear Solid | Requires disabling Direct3D | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Monster Truck Madness 2 | Requires software rendering, need to click through a black screen when starting a race | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Moto Racer | Requires "DirectX 3D" option disabled and recommend setting `LimitPerFrameFPS` to 29.963 to slow down menu animation | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Moto Racer 2 | Requires `DdrawDisableDirect3DCaps` to be set to run in software rendering, and setting `DdrawOverrideBitMode` to 16 for window mode | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Myst III: Exile | Requires playing in software mode | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Nethergate Resurrection | Requires enabling `FullscreenWindowMode` to prevent the background from getting cut off on some of the menus | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
NOX | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Outlaws + A Handful of Missions | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Pacific General | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Patrician 3 | Requires setting `DdrawLimitDisplayModeCount` to `145` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Pax Imperia Eminent Domain | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Pharaoh Gold | Requires setting `DdrawOverrideBitMode` to 16 for windowed mode | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Planescape Torment | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Police Quest: SWAT 2 | Does not work on Windows 11 | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Populous: The Beginning | Requires the non-3D version | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Port Royale | FourCC and D3DFMT_DXT1 not Implemented | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Port Royale 2 | FourCC and D3DFMT_DXT1 not Implemented | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Pro Pinball Big Race USA | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Pro Pinball Fantastic Journey | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Rage of Mages | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Rage of Mages II | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Railroad Tycoon II | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Return of TIM | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Requiem: Avenging Angel | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Runaway: A Road Adventure | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Sanitarium | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Septerra Core | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Settlers 3 Ultimate | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SimCity 3000 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SimCopter | Requires `FullscreenWindowMode` for intro movies and setting `LimitPerFrameFPS` to 29.963 to slow down the game so it does not crash | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Shadow Watch | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Shogo | Requires software rendering | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Star Wars: Galactic Battlegrounds | Requires `FullscreenWindowMode` for text input to work | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Star Wars: Jedi Knight Dark Forces 2 | Requires 3D acceleration disabled and if using GOG version requires launching JK directly and bypassing GOG | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Star Wars: Jedi Knight Mysteries of the Sith | Requires 3D acceleration disabled and if using GOG version requires launching JK directly and bypassing GOG | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Star Wars: X-Wing vs TIE Fighter | Requires `Power VR 3D Card` to be disabled | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
StarCraft | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
StarCraft: Broodwars | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Stronghold | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Stronghold Crusader | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Stronghold Crusader Extreme HD | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Stronghold HD | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Throne of Darkness | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
TIM Even More Contraptions | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Tomb Raider 2 | Requires software rendering to be enabled in-game | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Total Annihilation | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Tropico | Requires `DdrawFixByteAlignment` to resolve in-game graphical issues | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Twisted Metal 2 | Recommend setting `LimitPerFrameFPS` to 59.933 to slow down the game | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Uprising: Join or Die | Does not work on Windows 11 | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Uprising 2: Lead and Destroy | Mission videos flash and show distorted pixels | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
War Wind | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
War Wind II | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Warcraft 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
[WarGames](https://github.com/elishacloud/dxwrapper/wiki/WarGames) | Requires "Software Rasterizer" and 'SingleProcAffinity', 'DDrawCompat' and 'HandleExceptions' to avoid crashes after viewing the map and to remove delay when starting a mission, also recommended enabling `EnableVSync` and setting `LimitPerFrameFPS` to 29.963 | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Warhammer 40K: Chaos Gate | Requires using `dplayx.dll` as the stub | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
[Warhammer 40K: Final Liberation](https://github.com/elishacloud/dxwrapper/wiki/Final-Liberation:-Warhammer-Epic-40,000) | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Warhammer 40K: Rites of War | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Warlords 3: Darklords Rising | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Warlords Battlecry | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Warlords Battlecry 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Warlords Battlecry 3 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
William’s Pinball Classics | Requires `FullscreenWindowMode` for videos | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Wing Commander IV | Does not show video after starting the game, FlipToGDISurface Not Implemented | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
WinQuake | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Wizards and Warriors | Recommended to setting `LimitPerFrameFPS` to 119.933 to slow the game down a bit | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Worms 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Worms Armageddon | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Zeus and Poseidon | Requires setting `DdrawOverrideBitMode` to 16 for windowed mode | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full

## Supported 3D Games (Direct3D)

Game | Notes | -Support-
-- | -- | --
Age of Wonders | | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Age of Wonders 2 | | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Arx Fatalis | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Avernum: Escape From The Pit | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Avernum 2: Crystal Souls | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
B-17 Flying Fortress: The Mighty 8th | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Battle Realms Complete | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Battle Isle: The Andosia War | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Black & White | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Blood 2: The Chosen | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Codemaster's Colin McRae Rally 1 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Codemaster's Colin McRae Rally 2 | | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Codename Outbreak | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Conquest: Frontier Wars | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Combat Mission: Beyond Overlord | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Croc 2 | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Dark Reign 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Darkstone | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Descent 3 | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Deus Ex Game Of The Year | Recommended to use `DdrawLimitDisplayModeCount` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Diablo 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Disciples 2: Gold Elves | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Divine Divinity | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Dungeon Keeper 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Earth 2150 Trilogy: Escape from the Blue Planet | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Empire Earth Gold | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Empire Earth: The Art of Conquest | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Enemy Engaged: Comanche vs Hokum | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Etherlords | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Etherlords II | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Europa 1400: Gold Edition | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Evolva | | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Evil Islands | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
FA-18E Super Hornet | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Gorky 17 | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Gothic | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Gothic 2 | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Hard Time | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Hitman: Codename 47 | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Hogs of War | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
King's Quest 8 | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Knight Rider | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Knight Rider 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Legacy of Kain: Soul Reaver | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
MechWarrior 4 | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Midtown Madness | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Might and Magic VIII: Day of the Destroyer | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Might and Magic IX | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Monster Truck Madness 2 | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Moto Racer | | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Moto Racer 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Myst III Exile | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Populous: The Beginning | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Raymond 2 | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Redline | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Return to Krondor | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Revenant | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Sacred Gold | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Shogo | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Simon the Sorcerer 3D | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Silent Hunter II | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Speed Busters | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Star Trek Armada 1 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Star Trek Starfleet Academy | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Star Trek Starfleet Command | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Star Wars Rebellion | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Star Wars Rogue Squadron 3D | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Star Wars X-Wing Alliance | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
StarTopia | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
SWAT 3: Tactical Game of the Year Edition | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
The Longest Journey | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
The Nations Gold | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
The Settlers IV Gold | | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
The Summoner | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Tom Clancy's Rainbow Six | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Tomb Raider 3 | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Tomb Raider 4 | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Tomb Raider 5 | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Twisted Metal 2 | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Ultima IX Ascension | | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Unreal Gold | Recommended to use `DdrawLimitDisplayModeCount` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Unreal Tournament GOTY | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown
Vampire: The Masquerade | | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
WarGames | | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Wizardry 8 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Wizards and Warriors | Recommended to setting `LimitPerFrameFPS` to 119.933 to slow the game down a bit | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
X-COM Interceptor | | ![#afafaf](https://via.placeholder.com/15/afafaf/000000?text=+) Unknown

_Note: To view the status of the **DirectDraw to Direct3D9 Conversion** check out the [Status Page](/elishacloud/dxwrapper/wiki/DirectDraw-to-Direct3D9-Conversion-Status)._