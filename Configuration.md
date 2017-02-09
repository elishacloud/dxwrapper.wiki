# Basic Configuration for the DxWrapper

The default `dgame.ini` file has limited configuration options to make it easy to use DxWrapper.  In most cases all of the things that are needed can be configured from here.  However in rare cases you may need to enable an advanced option.  Too see the advanced options you can open the `allsettings.ini` file.  More details on that later.

When DxWrapper loads it tries to read the ini file.  It first looks for an ini file with the same name as the dll file.  For example if you are using the `winmm.dll` file then it will look for a file called `winmm.ini`.  If it cannot find that file it will look for a file called `dgame.ini`.  In most cases it is recommended to rename the ini file to match the dll name.  This way if you have more than one dll file you can associate each ini file with each dll file.

Below are basic settings for DxWrapper:

[General]
- `LoadCustomDllPath`: This will load additional dlls into the program.  This is useful if there are specific dlls that need to be loaded, for example the program keeps loading a system dll and you want the program to load a custom dll.  This technique comes in handy in a few games like Warhammer 40,000 Chaos Gate and Star Wars Battlefront.  To use this you can specify just the dll name or the full path and name.
- `RunProcess`: This will run a process when the application starts up.  This is useful if you want something to happen when the program starts up, for example if you want to mount an ISO or change a registry key.  To use this you just need to type the command that you want to run.
- `WaitForProcess`: This will pause the loading of the game until the process finishes.  You can use this if the process needs to complete before the program will function.  For instance if you need to mount an ISO for the game to run.  This can be set to '0' for off or '1' for on.

[Compatibility]
- `DdrawCompat`: This enables the [DdrawCompat](https://github.com/narzoul/DDrawCompat/) library.  This can be enabled when wrapping any dll, however most of its functions will only work when wrapping `ddraw.dll`.  This can be set to '0' for off or '1' for on.
- `ForceTermination`: This enables DxWrapper to try and detect when the application has hung and close the application automatically.  Some games like Might and Magic IX and Outpost 2 will hang on exit and requires this.  DxWrapper uses two different means to detect when then application has hung.  The first is detecting when the main windows has either closed or is very small.  The second is by monitoring the threads and detecting when the DxWrapper thread has closed.  This can be set to '0' for off or '1' for on.
- `SingleProcAffinity`: This will set the program to use only 1 CPU core and each thread that is attached to the DxWrapper will also be set to only use 1 CPU core.  This can be set to '0' for off or '1' for on.

[Window]
- `FullScreen`: This will monitor the main window of the program and set that window to full screen.  It does this by updating the screen resolution to match the window resolution and then placing the window coordinates at the upper left and lower right to ensure that the window fills the screen.  This can be set to '0' for off or '1' for on.
- `WaitForWindowChanges`: This is intended to be use along side the `FullScreen` setting.  In most cases DxWrapper will set the window to full screen immediately after detecting a window that needs to be set to full screen.  However in some cases the application has not yet finished setting the window.  In this case you can have DxWrapper wait until it detects that the window has finished before setting the window to `FullScreen`.  This can be set to '0' for off or '1' for on.

Below is a sample configuration for DxWrapper:


    ;; Config file for DirectX DLL Wrapper
    [General]
    LoadCustomDllPath        = sample.dll
    RunProcess               = powershell.exe "Mount-DiskImage 'sample.iso'"
    WaitForProcess           = 1

    [Compatibility]
    DdrawCompat              = 1
    ForceTermination         = 0
    SingleProcAffinity       = 0

    [Window]
    FullScreen               = 1
    WaitForWindowChanges     = 0



