# Basic Configuration for the DxWrapper

The default `Settings.ini` file has limited configuration options to make it easy to use DxWrapper.  In most cases all of the things that are needed can be configured from here.  However in rare cases you may need to enable an advanced option.  Too see the advanced options you can open the `AllSettings.ini` file.  More details on that later.

When DxWrapper loads it tries to read the ini file.  It first looks for an ini file with the same name as the dll file.  For example if you are using the `winmm.dll` file then it will look for a file called `winmm.ini`.  If it cannot find that file it will look for a file called `Settings.ini`.  In most cases it is recommended to rename the ini file to match the dll name.  This way if you have more than one dll file you can associate each ini file with each dll file.

Below are basic settings for DxWrapper:

[General]
- `LoadCustomDllPath`: This will load additional dlls into the program.  This is useful if there are specific dlls that need to be loaded, for example the program keeps loading a system dll and you want the program to load a custom dll.  This technique comes in handy in a few games like Warhammer 40,000 Chaos Gate and Star Wars Battlefront.  To use this you can specify just the dll name or the full path and name.
- `RunProcess`: This will run a process when the application starts up.  This is useful if you want something to happen when the program starts up, for example if you want to mount an ISO or change a registry key.  To use this you just need to type the command that you want to run.
- `WaitForProcess`: This will pause the loading of the game until the process finishes.  You can use this if the process needs to complete before the program will function.  For instance if you need to mount an ISO for the game to run.  This can be set to '0' for off or '1' for on.

[Compatibility]
- `D3d8to9`: This enables ReShade's [d3d8to9](https://github.com/crosire/d3d8to9) module that is intended to improve compatibility and stability in games using Direct3D 8 by converting all API calls to equivalent Direct3D 9 ones. It also opens those games up to the new possibilities from proven tools and wrappers written for Direct3D 9.  This can be set to '0' for off or '1' for on.
- `DDrawCompat`: This enables the [DDrawCompat](https://github.com/narzoul/DDrawCompat/) library.  This can be enabled when wrapping any dll, however most of its functions will only work if the game uses `ddraw.dll`.  This can be set to '0' for off or '1' for on.
- `DSoundCtrl`: This enables [DSoundCtrl](http://www.bockholdt.com/dsc/) a wrapper which allows tweaking of some function calls of games to Microsoft DirectSound (part of DirectX).  It can "work around" some driver and application limitations and bugs.  It can also enhance the sound quality in many ways, for example by enabling 3D sound with games that disables this functionality by default.  This can be set to '0' for off or '1' for on.

[Window]
- `FullScreen`: This will monitor the main window of the program and set that window to full screen.  It does this by updating the screen resolution to match the window resolution and then placing the window coordinates at the upper left and lower right to ensure that the window fills the screen.  This can be set to '0' for off or '1' for on.
- `ForceWindowResize`: This is intended to be use along side the `FullScreen` setting.  It will allow DxWraper to change the resolution of Windows or stretch the game window to match the resolution size.  This can be set to '0' for off or '1' for on.
- `WaitForWindowChanges`: This is intended to be use along side the `FullScreen` setting.  In most cases DxWrapper will set the window to full screen immediately after detecting a window that needs to be set to full screen.  However in some cases the application has not yet finished setting the window.  In this case you can have DxWrapper wait until it detects that the window has finished before setting the window to `FullScreen`.  This can be set to '0' for off or '1' for on.

Below is a sample configuration for DxWrapper:


    ;; Config file for DirectX DLL Wrapper
    [General]
    LoadCustomDllPath        = sample.dll
    RunProcess               = powershell.exe "Mount-DiskImage 'sample.iso'"
    WaitForProcess           = 1

    [Compatibility]
    D3d8to9                  = 0
    DdrawCompat              = 1
    DSoundCtrl               = 0

    [Window]
    FullScreen               = 1
    ForceWindowResize        = 0
    WaitForWindowChanges     = 0



