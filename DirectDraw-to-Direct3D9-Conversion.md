# Dd7to9 Introduction

Over the past couple of years I have been working on creating a feature to be able to convert ddraw's DirectDraw/Direct3D to Direct3D 9 (d3d9).  The goal of this project is to fix compatibility issues with older games that use ddraw, as well allowing these games to use newer tools that require Direct3D 9 or higher.

The feature is built in [dxwrapper](https://github.com/elishacloud/dxwrapper) and is called `Dd7to9`. So far most of the DirectDraw APIs have been implemented and, while many of the Direct3D APIs have been implemented, the Direct3D support is still limited.

_Note: To view the status of the **DirectDraw to Direct3D9 Conversion** check out the [Status Page](/elishacloud/dxwrapper/wiki/DirectDraw-to-Direct3D9-Conversion-Status)._

## Installation

To use this feature you can do the following:
1. Download the latest dxwrapper [release](https://github.com/elishacloud/dxwrapper/releases).
2. Extract `ddraw.dll`, `dxwrapper.dll` and `dxwrapper.ini` files from the release and copy it to the game folder.
3. Open the `dxwrapper.ini` file and enable the `Dd7to9` feature.
4. Disable all application compatibility settings in the application.
5. Start the game and enjoy.

## Troubleshooting

If you run into issues try the following things:
* If the movies/videos are not showing up or just displaying as black, try:
  * enabling `FullscreenWindowMode`.  Some older games use a mixture of GDI and ddraw.  With Direct3D 9 a surface can only be shared with GDI when using windowed mode.
* If the game is has black textures after alt+tab, try:
  * enabling `D3d9to9Ex`.  Direct3D9Ex has a better way of handling lost surfaces.
* If the game crashes after alt+tab, try:
  * enabling `DdrawEmulateSurface`.  This preserves the surface memory to fix bugs in some older games.
* If the game crashes, try:
  * enabling `DdrawEmulateLock`.  This emulates surface locks and preserves the locked memory to prevent older games from crashing it they attempt to access the memory even after unlocking it.
  * enabling `SingleProcAffinity`.  Some games are not properly synchronized to run on multiple CPU cores, or simply don't properly handle powerful CPUs.
  * enabling`DdrawLimitDisplayModeCount`.  Some older games cannot handle the large number of display mode options that exist in modern GPUs.
  * enabling `DdrawLimitTextureFormats`.  Some older games cannot handle the large number of texture formats that exist in modern GPUs.
  * setting `DdrawExtraEmulationSize` to a number between 4000 and 10000.  Some games will try and read data beyond the size of the actual surface.
  * enabling `DdrawKeepAllInterfaceCache`.  Some older games try to access interfaces that are released.  This option takes more memory but ensures that released interfaces don't get deleted but are reused.
  * enabling the `HandleExceptions`.  This option tries to fix several common exceptions, such as the divide by zero exception in old games that were trying to calculate the CPU speed.
  * running the game with administrator rights.  Some older games require admin rights to function properly.
Some games only support 3D rendering and won't work with this feature.
* If the game graphics looks messed up, try:
  * setting `DdrawOverrideBitMode` to a value of 16.  Some older games the display mode to be set to 16-bit colors.
  * enabling `DdrawDisableDirect3DCaps`.  Some games will auto-switch to Direct3D and disabling the caps can allow them to use software rendering, which is needed for some games.
* If in-game text is not working, try:
  * enabling `FullscreenWindowMode`.  Some older games use a mixture of GDI and ddraw.  With Direct3D 9 a surface can only be shared with GDI when using windowed mode.
* If the game runs too fast, try:
  * setting `LimitPerFrameFPS` to `29.97` or `59.94` or `119.88` (many other values will work, these are just some common ones).
* If the game runs too slow, try:
  * enabling `DdrawAutoFrameSkip`.

## Table Key
Note | Status----
-- | --
| The game is fully functional. | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
| The game is functional but has some issues. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
| The game is either not functional at all or unplayable. | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
| The game has not been tested with the latest build and support is unknown. | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown

_Note: Below are the status of games and whether they work with the `Dd7to9` DirectDraw to Direct3D9 conversion feature._

## Supported 2D Games (DirectDraw)

Game | Notes | Support----
-- | -- | --
Abe's Oddysee | Recommended to enable `DdrawRemoveInterlacing` to remove interlacing | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Age of Empires | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Age of Wonders: Shadow Magic | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Age of Wonders 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Alien Nations | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
American Conquest | May require using `dsound.dll` as the stub | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
American Conquest: Fight Back | May require using `dsound.dll` as the stub | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Amerzone | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Anno 1602: Creation of a New World | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Arcanum Of Steamworks and Magick Obscura | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Atlantis: The Lost Tales (DirectDraw1) | Recommended to enabling `ForceVsyncMode` and `SingleProcAffinity` to fix potential thread dead lock issues | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Atlantis 2: Beyond Atlantis | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Atlantis 3: The New World | Recommended to enable `SingleProcAffinity` to fix potential thread dead lock issues | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Bad Mojo | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Baldurs Gate 1+2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Balls of Steel | Recommended to use winmm.dll as the stub and to set `WinVersionLie` to `95` | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Blood II: The Chosen | Requires using software renderer (If there are issues select "S3 Virge" video card under Advanced settings) | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Caesar 3 | Requires setting `DdrawOverrideBitMode` to 16 for windowed mode | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Call To Power 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
[Castle Adventure](https://github.com/elishacloud/Castle-Adventure) | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Chris Sawyer's Locomotion | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Close Combat 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Close Combat 3 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Close Combat 4 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Close Combat 5 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Command & Conquer Gold | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Command & Conquer: Tiberian Sun | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Command & Conquer: Red Alert | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Command & Conquer: Red Alert 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Commandos | May requires using wsock32.dll stub | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Commandos 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Commandos BCD | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Corsairs Gold | Uses adraw.dll for GOG version | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
[Creatures 2: The Albian Years](https://github.com/elishacloud/dxwrapper/wiki/Creatures-2:-The-Albian-Years) | Requires setting `DdrawOverrideBitMode` to `16` | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Creatures 3: Exodus | Requires setting `DdrawOverrideBitMode` to `16` | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Cultures | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Cultures 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Dark Reign | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Deadlock II | Requires enabling `DdrawReadFromGDI` and `DdrawWriteToGDI` for version 1.2 | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Deathtrap Dungeon | Requires using `win32.dll` as the stub | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Deus | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
DOSBox | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
[Diablo](https://github.com/elishacloud/dxwrapper/wiki/Diablo) | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
[Diablo Hellfire](https://github.com/elishacloud/dxwrapper/wiki/Diablo-Hellfire) | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Diablo Spawn | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Digger XP | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Dracula 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Dune 2000 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Europa 1400: Gold Edition | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
Gangsters: Organized Crime | Uses GDI (FlipToGDISurface) | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
Geneforge Saga 1 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Geneforge Saga 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Geneforge Saga 3 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Geneforge Saga 4 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
God of Nea | Requires setting `DdrawOverrideBitMode` to 16 | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Heroes of Might & Magic 2 | Recommended to enable `SingleProcAffinity` to fix potential thread dead lock issues | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Heroes of Might & Magic 3 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Heroes of Might & Magic 4 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Icewind Dale: Complete | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Icewind Dale 2: Complete | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
InkBall | Hangs using GetSurfaceFromDC could not lock surface because it is in device context | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
Interstate 76 | Recommend setting `LimitPerFrameFPS` to 29.97 to slow down the game | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Interstate 82 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Invictus: In the Shadow of Olympus | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Jagged Alliance 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Jagged Alliance 2: Unfinished Business | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Jagged Alliance 2: Wildfire | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Jazz Jackrabbit 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Killing Time | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
King's Quest 8 | Requires running in DirectDraw (Software) mode, can be configured by modifying `Options.cs` and setting this line `assignGModeName Software` | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Knights and Merchants: The Peasants Rebellion | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Konung 1 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Konung 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Legal Crime | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Lionheart: Legacy of the Crusader | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Majesty Gold HD | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Mega Man X4 | Requires `FullscreenWindowMode` | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Metal Gear Solid | Requires disabling Direct3D | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Monster Truck Madness 2 | Requires software rendering, need to click through a black screen when starting a race | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
Moto Racer | Recommended to set `LimitPerFrameFPS` to 29.97 to slow down menu animation | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Moto Racer 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Myst III: Exile | Requires playing in software mode | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Nethergate Resurrection | Requires enabling `FullscreenWindowMode` to prevent the background from getting cut off on some of the menus | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
NOX | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Outlaws + A Handful of Missions | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Pacific General | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Planescape Torment | Requires enabling `HandleExceptions` | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Patrician 3 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Pax Imperia Eminent Domain | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Pharaoh Gold | Requires setting `DdrawOverrideBitMode` to 16 for windowed mode | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Planescape Torment | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Police Quest: SWAT 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Populous: The Beginning | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Port Royale | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
Port Royale 2 | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
Pro Pinball Big Race USA | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Pro Pinball Fantastic Journey | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Rage of Mages | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Rage of Mages II | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Railroad Tycoon II | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Return of TIM | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Requiem: Avenging Angel | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Runaway: A Road Adventure | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Sanitarium | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Septerra Core | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Settlers 3 Ultimate | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SimCity 3000 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SimCopter | Recommeneded setting `LimitPerFrameFPS` to 29.97 to slow down the game so it does not crash | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Shadow Watch | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Shogo | Requires software rendering | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Star Wars: Galactic Battlegrounds | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Star Wars: Jedi Knight Dark Forces 2 | Requires 3D acceleration disabled and if using GOG version requires launching JK directly and bypassing GOG | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Star Wars: Jedi Knight Mysteries of the Sith | Requires 3D acceleration disabled and if using GOG version requires launching JK directly and bypassing GOG | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Star Wars: X-Wing vs TIE Fighter | Requires `Power VR 3D Card` to be disabled | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
StarCraft | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
StarCraft: Broodwars | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Stronghold | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Stronghold Crusader | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Stronghold Crusader Extreme HD | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Stronghold HD | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Throne of Darkness | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
TIM Even More Contraptions | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Tomb Raider 2 | Requires software rendering to be enabled in-game | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Total Annihilation | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Tropico | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Uprising: Join or Die | Does not work on Windows 11 | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Uprising 2: Lead and Destroy | Mission videos flash and show distorted pixels | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
War Wind | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
War Wind II | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Warcraft 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
[WarGames](https://github.com/elishacloud/dxwrapper/wiki/WarGames) | Requires "Software Rasterizer" and 'SingleProcAffinity', also recommended setting `LimitPerFrameFPS` to 29.97 | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Warhammer 40K: Chaos Gate | May require using `dplayx.dll` as the stub | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
[Warhammer 40K: Final Liberation](https://github.com/elishacloud/dxwrapper/wiki/Final-Liberation:-Warhammer-Epic-40,000) | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Warhammer 40K: Rites of War | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Warlords 3: Darklords Rising | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Warlords Battlecry | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Warlords Battlecry 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Warlords Battlecry 3 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
William’s Pinball Classics | Requires `FullscreenWindowMode` for videos | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
WinBolo | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Wing Commander IV | Does not show video after starting the game, FlipToGDISurface Not Implemented | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
WinQuake | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Wizards and Warriors | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Worms 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Worms Armageddon | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Zeus and Poseidon | Requires setting `DdrawOverrideBitMode` to 16 for windowed mode | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Zoo Tycoon | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full

## Supported 3D Games (Direct3D)

Game | Notes | Support------
-- | -- | --
Age of Wonders | | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
Age of Wonders 2 | | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
Arx Fatalis | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Avernum: Escape From The Pit | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Avernum 2: Crystal Souls | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
B-17 Flying Fortress: The Mighty 8th | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Battle Realms Complete | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Battle Isle: The Andosia War | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Black & White | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Blood 2: The Chosen | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Codemaster's Colin McRae Rally 1 | | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
Codemaster's Colin McRae Rally 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Codename Outbreak | Requires `DdrawIntroVideoFix` for intro videos | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Conquest: Frontier Wars | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Combat Mission: Beyond Overlord | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Croc 2 | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Dark Reign 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Darkstone | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Descent 3 | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Deus Ex Game Of The Year | Recommended to use `DdrawLimitDisplayModeCount` | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Diablo 2 | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Disciples 2: Gold Elves | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Discord Times | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Divine Divinity | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Dungeon Keeper | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Dungeon Keeper 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Earth 2150 Trilogy: Escape from the Blue Planet | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Empire Earth Gold | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Empire Earth: The Art of Conquest | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Enemy Engaged: Comanche vs Hokum | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Etherlords | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Etherlords II | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Europa 1400: Gold Edition | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Evolva | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Evil Islands | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
FA-18E Super Hornet | Alt+Tab doesn't work right. | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Fallout Tactics | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
FIFA 99 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Gorky 17 | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Gothic | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Gothic 2 | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Hard Time | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Hitman: Codename 47 | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Hogs of War | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
King's Quest 8 | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Knight Rider | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Knight Rider 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Legacy of Kain: Soul Reaver | Missing textures in some places. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
MechWarrior 4 | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Midtown Madness | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Might and Magic VIII: Day of the Destroyer | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Might and Magic IX | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Monster Truck Madness 2 | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Moto Racer | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Moto Racer 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Myst III Exile | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Populous: The Beginning | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Raymond 2 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Redline | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Return to Krondor | Intro missing when playing in 3D mode.  Crashes after exiting the game. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
Requiem: Avenging Angel | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Revenant | Requires disabling in-game "fast surface locks". | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
Sacred Gold | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
SCP Containment Breach | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Shogo | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
SimCity 4 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SimCity 3000 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Simon the Sorcerer 3D | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Silent Hunter II | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Speed Busters | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Star Trek Armada 1 | Requires enabling `DdrawReadFromGDI` and `DdrawWriteToGDI` for menu animations to work | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Star Trek Starfleet Academy | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Star Trek Starfleet Command | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Star Wars Rebellion | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Star Wars Rogue Squadron 3D | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Star Wars X-Wing Alliance | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
StarTopia | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
SWAT 3: Tactical Game of the Year Edition | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
The Longest Journey | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
The Nations Gold | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
The Settlers IV Gold | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
The Summoner | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Tom Clancy's Rainbow Six | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Tomb Raider 3 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Tomb Raider 4 | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Tomb Raider 5 | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Tropico | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Twisted Metal 2 | Recommend setting `LimitPerFrameFPS` to 59.94 to slow down the game | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Ultima IX Ascension | | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
Unreal Gold | Recommended to use `DdrawLimitDisplayModeCount` | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Unreal Tournament GOTY | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown
Vampire: The Masquerade | | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
WarGames | | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
Wizardry 8 | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Wizards and Warriors | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
X-COM Interceptor | | ![#afafaf](https://placehold.co/15x15/afafaf/afafaf.png) Unknown

_Note: To view the status of the **DirectDraw to Direct3D9 Conversion** check out the [Status Page](/elishacloud/dxwrapper/wiki/DirectDraw-to-Direct3D9-Conversion-Status)._