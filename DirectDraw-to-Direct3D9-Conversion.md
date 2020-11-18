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

## Supported Games

Game | Notes | -Support-
-- | -- | --
Abe's Oddysee | Requires `DdrawEmulateSurface` to allow alt+tab | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Age of Wonders: Shadow Magic | Only works if Direct3D is disabled | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Age of Wonders 2 | Only works if Direct3D is disabled | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Alien Nations | Requires "Hardware Accelerator" option to be disabled | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Anno 1602: Creation of a New World | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
American Conquest | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
American Conquest: Fight Back | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Amerzone | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Arcanum Of Steamworks and Magick Obscura | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Atlantis: The Lost Tales (DirectDraw1) | Textures on faces missing | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Atlantis 2: Beyond Atlantis | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Atlantis 3: The New World | May require running with admin rights on some systems | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Bad Mojo | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Caesar 3 | Requires `UseNativeResolution` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Call To Power 2 | Intro video just shows black screen | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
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
Commandos | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Commandos 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Commandos BCD | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Corsairs Gold | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
[Creatures 2: The Albian Years](https://github.com/elishacloud/dxwrapper/wiki/Creatures-2:-The-Albian-Years) | Requires enabling `DdrawWriteToGDI` and setting `DdrawOverrideBitMode` to `16` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Creatures 3: Exodus | Requires enabling `DdrawWriteToGDI` and setting `DdrawOverrideBitMode` to `16` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Dark Reign | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Deadlock II | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Deathtrap Dungeon | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Deus | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
DOSBox | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
[Diablo](https://github.com/elishacloud/dxwrapper/wiki/Diablo) | Corrupted images in menu, requires `DdrawEmulateSurface` to prevent crashing on some systems | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
[Diablo Hellfire](https://github.com/elishacloud/dxwrapper/wiki/Diablo-Hellfire) | Recommended to enable `DdrawEmulateSurface` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Diablo Spawn | Recommended to enable `DdrawEmulateSurface` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Digger XP | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Dracula 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Dune 2000 | Requires `FullscreenWindowMode` for mouse cursor to work | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Europa 1400: Gold Edition | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Gangsters: Organized Crime | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Geneforge Saga 1 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Geneforge Saga 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Geneforge Saga 3 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Geneforge Saga 4 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
God of Nea | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Heroes of Might & Magic 3 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Heroes of Might & Magic 4 | Requires fullscreen mode in game settings | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
InkBall | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Interstate 76 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Interstate 82 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Invictus: In the Shadow of Olympus | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Jagged Alliance 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Jagged Alliance 2: Unfinished Business | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Jagged Alliance 2: Wildfire | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Jazz Jackrabbit 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
King's Quest 8 | Requires running in DirectDraw (Software) mode, can be configured by modifying `Options.cs` and setting this line `assignGModeName Software` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Konung 1 | Requires `FullscreenWindowMode` for movies | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Konung 2 | Requires `FullscreenWindowMode` for movies | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Lionheart: Legacy of the Crusader | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Majesty Gold HD | Requires windowed mode to be disabled in the MajXPrefs under `%userprofile%\Documents\My Games\MajestyHD\` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Metal Gear Solid | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Monster Truck Madness 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Moto Racer | Requires "DirectX 3D" option disabled and `EnableVSync` enabled to slow down menu animation | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Moto Racer 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Nethergate Resurrection | Part of the background is cut off on some of the menus when starting a new game | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
NOX | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Outlaws + A Handful of Missions | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Pacific General | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Patrician 3 | Requires running in Windows 7 compatibility mode with admin rights and setting `DdrawLimitDisplayModeCount` to `145` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Pax Imperia Eminent Domain | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Pharaoh Gold | Requires `UseNativeResolution` | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Populous: The Beginning | Requires the non-3D version and `DdrawEmulateSurface`, videos are not clear | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Port Royale | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Port Royale 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Pro Pinball Big Race USA | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Pro Pinball Fantastic Journey | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Rage of Mages | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Rage of Mages II | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Return of TIM | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Requiem: Avenging Angel | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Runaway: A Road Adventure | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Septerra Core | Recommended to enable `DdrawEmulateSurface` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SimCity 3000 | Landscape is missing items | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
SimCopter | Requires `FullscreenWindowMode` for intro movies | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Shadow Watch | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Shogo | Requires software rendering and `DdrawEmulateSurface` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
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
SWAT 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Throne of Darkness | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
TIM Even More Contraptions | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Tomb Raider 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Total Annihilation | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Twisted Metal 2 | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Uprising: Join or Die | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Uprising 2: Lead and Destroy | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
War Wind | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
War Wind II | Minor corruption in the intro video | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Warcraft 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
[WarGames](https://github.com/elishacloud/dxwrapper/wiki/WarGames) | Requires "Software Rasterizer" and `SingleProcAffinity` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
[Warhammer 40K: Final Liberation](https://github.com/elishacloud/dxwrapper/wiki/Final-Liberation:-Warhammer-Epic-40,000) | Requires `DdrawEmulateSurface` | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Warhammer 40K: Rites of War | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Warlords Battlecry | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Warlords Battlecry 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Warlords Battlecry 3 | Crashes when clicking `More Info` | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Warlords III: Darklords Rising | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
William’s Pinball Classics | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Wing Commander IV | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
WinQuake | Does not work with in-game windowed mode | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Worms 2 | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Worms Armageddon | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Zeus and Poseidon | Requires `UseNativeResolution` | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial

_Note: To view the status of the **DirectDraw to Direct3D9 Conversion** check out the [Status Page](/elishacloud/dxwrapper/wiki/DirectDraw-to-Direct3D9-Conversion-Status)._