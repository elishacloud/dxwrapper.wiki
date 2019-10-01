# Dd7to9 Introduction
[dxwrapper](https://github.com/elishacloud/dxwrapper) has an option called `Dd7to9` to convert DirectDraw and Direct3D (ddraw) APIs to Direct3D9 (d3d9).  So far most of the DirectDraw APIs have been implemented, while almost none of the Direct3D APIs have been implemented.

## Supported Games

Game | Notes | Support
-- | -- | --
Abe's Oddysee | Requires `DdrawEmulateSurface` to allow alt+tab | Full
Age of Wonders Shadow Magic | Only works if Direct3D is disabled | Full
Age of Wonders 2 | Only works if Direct3D is disabled | Full
Alien Nations | Requires "Hardware Accelerator" option to be disabled | Full
Anno 1602 Creation of a New World | | Full
Arcanum Of Steamworks and Magick Obscura | | Full
Atlantis The Lost Tales (DirectDraw1) | Textures on faces missing | Partial
Atlantis 3 The New World | May requires running with admin rights on some systems | Full
Beyond Atlantis | | Full
Caesar 3 | Requires `UseNativeResolution` | Full
Call To Power 2 | Into video just shows black screen | Partial
Castle Adventure | | Full
Chris Sawyer's Locomotion | | Full
Close Combat 3 | | Full
Close Combat IV | | Full
Command & Conquer Gold | | Full
Command & Conquer Tiberian Sun | | Full
Command & Conquer Red Alert | | Full
Command & Conquer Red Alert 2 | | Full
Commandos 2 | | Full
Commandos BCD | | Full
Dark Reign | | Full
Diablo CD | Corrupted images in menu, requires `DdrawEmulateSurface` to prevent crashing on some systems | Full
Diablo Hellfire | Recommended to enable `DdrawEmulateSurface` | Full
Diablo Spawn | Recommended to enable `DdrawEmulateSurface` | Full
Digger XP | | Full
Dune 2000 | Requires `FullscreenWindowMode` for movies | Full
Geneforge Saga 1 | | Full
Geneforge Saga 2 | | Full
Geneforge Saga 3 | | Full
Geneforge Saga 4 | | Full
Jagged Alliance 2 | | Full
Jagged Alliance 2 Unfinished Business | | Full
Jagged Alliance 2 Wildfire | | Full
Jazz Jackrabbit 2 | | Full
Konung 1 | Requires `FullscreenWindowMode` for movies | Full
Konung 2 | Requires `FullscreenWindowMode` for movies | Full
Lionheart Legacy of the Crusader | | Full
Majesty Gold HD | Requires windowed mode to be disabled in the MajXPrefs under `%userprofile%\Documents\My Games\MajestyHD\` | Full
Moto Racer | Requires `EnableVSync` to slow down menu animation | Full
Outlaws + A Handful of Missions | | Full
Pacific General | | Full
Patrician 3 | Requires running with admin rights and setting `DdrawLimitDisplayModeCount` to `145` | Full
Pax Imperia Eminent Domain | | Full
Populous The Beginning | Requires the non-3D version and `DdrawEmulateSurface`, videos are not clear | Partial
Rage of Mages | | Full
Rage of Mages II | | Full
Return of TIM | | Full
Septerra Core | Recommended to enable `DdrawEmulateSurface` | Full
SimCity 3000 | Landscape is missing items | Partial
SimCopter | Text is messed up and requires `FullscreenWindowMode` for intro movies | Partial
Shogo | Requires `DdrawEmulateSurface` | Full
Star Wars Galactic Battlegrounds | | Full
Star Wars Jedi Knight Dark Forces 2 | Requires 3D acceleration disabled and if using GOG version requires launching JK directly and bypassing GOG | Full
Star Wars Jedi Knight Mysteries of the Sith | Requires 3D acceleration disabled and if using GOG version requires launching JK directly and bypassing GOG | Full
StarCraft | | Full
StarCraft Broodwars | | Full
Stronghold | Note: if display looks messed up in the game try changing the resolution. | Full
Stronghold Crusader | Note: if display looks messed up in the game try changing the resolution. | Full
Stronghold Crusader Extreme HD | Note: if display looks messed up in the game try changing the resolution. | Full
Stronghold HD | Note: if display looks messed up in the game try changing the resolution. | Full
Throne of Darkness | | Full
TIM Even More Contraptions | | Full
Total Annihilation | | Full
War Wind | | Full
War Wind II | Minor corruption in the intro video | Full
Warcraft 2 | | Full
WarGames | Requires "Software Rasterizer" and `SingleProcAffinity` | Full
Warhammer 40K Rites of War | | Full
WH40K Final Liberation | Requires `DdrawEmulateSurface` | Full
WinQuake | Does not work with in-game windowed mode | Full
Worms Armageddon | | Full
Zeus and Poseidon | Requires `UseNativeResolution` | Full

More details to come later...