# Advanced Configuration for the DxWrapper

The default [`Settings.ini`](https://github.com/elishacloud/dxwrapper/blob/master/Settings/Settings.ini) file has limited configuration options to make it easy to use DxWrapper.  In most cases all of the things that are needed can be configured from here.  However in rare cases you may need to enable an advanced option.  Too see the advanced options you can open the [`AllSettings.ini`](https://github.com/elishacloud/dxwrapper/blob/master/Settings/AllSettings.ini) file and add setting from there.  This page covers those advanced settings that are not commonly needed.

When DxWrapper loads it tries to read the ini file.  It looks for an ini file with the same name as the dll file.  For example if you are using the `winmm.dll` file then it will look for a file called `winmm.ini`.  Make sure to rename the ini file to match the dll name.

Also see: [Configuration](Configuration)
Also see: [Configuration (stub)](Configuration-(stub))

**Table of Contents:**

* [General](#general)
* [Plugins](#plugins)
* [Compatibility](#compatibility)
* [DDrawCompat](#ddrawcompat)
* [ddraw](#ddraw)
* [Dd7to9](#dd7to9)
* [d3d9](#d3d9)
* [FullScreen](#fullscreen)
* [dinput8](#dinput8)
* [dsound](#dsound)
* [AppCompatData](#AppCompatData)
* [WriteMemory](#WriteMemory)
* [Sample](#sample)

Below are advanced settings for DxWrapper:

## General

**`RealDllPath`**

See the [Configuration](Configuration) page for details.

**`WrapperMode`**

See the [Configuration](Configuration) page for details.

**`LoadCustomDllPath`**

See the [Configuration](Configuration) page for details.

**`ExcludeProcess`**

See the [Configuration](Configuration) page for details.

**`IncludeProcess`**

See the [Configuration](Configuration) page for details.

**`RunProcess`**

See the [Configuration](Configuration) page for details.

**`WaitForProcess`**

See the [Configuration](Configuration) page for details.

**`DisableLogging`**

See the [Configuration](Configuration) page for details.

## Plugins

**`LoadPlugins`**

See the [Configuration](Configuration) page for details.

**`LoadFromScriptsOnly`**

See the [Configuration](Configuration) page for details.

## Compatibility

**`Dd7to9`**

See the [Configuration](Configuration) page for details.

**`D3d8to9`**

See the [Configuration](Configuration) page for details.

**`DDrawCompat`**

See the [Configuration](Configuration) page for details.

**`DdrawResolutionHack`**

More data to come...


**`Dinputto8`**

See the [Configuration](Configuration) page for details.

**`DisableHighDPIScaling`**

More data to come...

**`DisableGameUX`**

See the [Configuration](Configuration) page for details.

**`DxWnd`**

See the [Configuration](Configuration) page for details.

**`EnableDdrawWrapper`**

See the [Configuration](Configuration) page for details.

**`EnableDinput8Wrapper`**

See the [Configuration](Configuration) page for details.

**`EnableDsoundWrapper`**

See the [Configuration](Configuration) page for details.

**`ForceTermination`**

More data to come...

**`HandleExceptions`**

See the [Configuration](Configuration) page for details.

**`ResetScreenRes`**

More data to come...

**`SingleProcAffinity`**

See the [Configuration](Configuration) page for details.

## DDrawCompat

**`DDrawCompat20`**

See the [Configuration](Configuration) page for details.

**`DDrawCompat21`**

See the [Configuration](Configuration) page for details.

**`DDrawCompatExperimental`**

See the [Configuration](Configuration) page for details.

**`DDrawCompatDisableGDIHook`**

See the [Configuration](Configuration) page for details.

**`DDrawCompatNoProcAffinity`**

See the [Configuration](Configuration) page for details.

## ddraw

**`ConvertToDirectDraw7`**

See the [Configuration](Configuration) page for details.

**`ConvertToDirect3D7`**

See the [Configuration](Configuration) page for details.

**`DdrawOverrideBitMode`**

See the [Configuration](Configuration) page for details.

## Dd7to9

**`AutoFrameSkip`**

See the [Configuration](Configuration) page for details.

**`DdrawEmulateSurface`**

See the [Configuration](Configuration) page for details.

**`DdrawReadFromGDI`**

See the [Configuration](Configuration) page for details.

**`DdrawWriteToGDI`**

See the [Configuration](Configuration) page for details.

**`DdrawLimitDisplayModeCount`**

See the [Configuration](Configuration) page for details.

**`DdrawUseNativeResolution`**

See the [Configuration](Configuration) page for details.

**`DdrawClippedWidth`**

See the [Configuration](Configuration) page for details.

**`DdrawClippedHeight`**

See the [Configuration](Configuration) page for details.

**`DdrawOverrideWidth`**

See the [Configuration](Configuration) page for details.

**`DdrawOverrideHeight`**

See the [Configuration](Configuration) page for details.

**`DdrawOverrideRefreshRate`**

See the [Configuration](Configuration) page for details.

**`DdrawIntegerScalingClamp`**

See the [Configuration](Configuration) page for details.

**`DdrawMaintainAspectRatio`**

See the [Configuration](Configuration) page for details.

## d3d9

**`AnisotropicFiltering`**

See the [Configuration](Configuration) page for details.

**`AntiAliasing`**

See the [Configuration](Configuration) page for details.

**`CacheClipPlane`**

More data to come...

**`EnableVSync`**

See the [Configuration](Configuration) page for details.

**`EnableWindowMode`**

See the [Configuration](Configuration) page for details.

**`ForceVsyncMode`**

See the [Configuration](Configuration) page for details.

**`FullscreenWindowMode`**

See the [Configuration](Configuration) page for details.

**`WindowModeBorder`**

See the [Configuration](Configuration) page for details.

## FullScreen

**`FullScreen`**

See the [Configuration](Configuration) page for details.

**`ForceWindowResize`**

See the [Configuration](Configuration) page for details.

**`SendAltEnter`**

More data to come...

**`WaitForWindowChanges`**

See the [Configuration](Configuration) page for details.

**`LoopSleepTime`**

More data to come...

**`WindowSleepTime`**

More data to come...

**`SetFullScreenLayer`**

More data to come...

**`SetNamedLayer`**

More data to come...

**`IgnoreWindowName`**

More data to come...

## dinput8

**`FilterNonActiveInput`**

See the [Configuration](Configuration) page for details.

## dsound

See the [Configuration](Configuration) page for details.

**`Num2DBuffers`**

See the [Configuration](Configuration) page for details.

**`Num3DBuffers`**

See the [Configuration](Configuration) page for details.

**`ForceCertification`**

See the [Configuration](Configuration) page for details.

**`ForceExclusiveMode`**

See the [Configuration](Configuration) page for details.

**`ForceSoftwareMixing`**

See the [Configuration](Configuration) page for details.

**`ForceHardwareMixing`**

See the [Configuration](Configuration) page for details.

**`ForceHQ3DSoftMixing`**

See the [Configuration](Configuration) page for details.

**`ForceNonStaticBuffers`**

See the [Configuration](Configuration) page for details.

**`ForceVoiceManagement`**

See the [Configuration](Configuration) page for details.

**`ForcePrimaryBufferFormat`**

See the [Configuration](Configuration) page for details.

**`PrimaryBufferBits`**

See the [Configuration](Configuration) page for details.

**`PrimaryBufferSamples`**

See the [Configuration](Configuration) page for details.

**`PrimaryBufferChannels`**

See the [Configuration](Configuration) page for details.

**`AudioClipDetection`**

See the [Configuration](Configuration) page for details.

**`AudioFadeOutDelayMS`**

More data to come..

**`FixSpeakerConfigType`**

More data to come..

**`StoppedDriverWorkaround`**

More data to come..

## AppCompatData

**`LockEmulation`**

More data to come..

**`BltEmulation`**

More data to come..

**`ForceLockNoWindow`**

More data to come..

**`ForceBltNoWindow`**

More data to come..

**`LockColorkey`**

More data to come..

**`FullscreenWithDWM`**

More data to come..

**`DisableLockEmulation`**

More data to come..

**`EnableOverlays`**

More data to come..

**`DisableSurfaceLocks`**

More data to come..

**`RedirectPrimarySurfBlts`**

More data to come..

**`StripBorderStyle`**

More data to come..

**`DisableMaxWindowedMode`**

More data to come..

## WriteMemory

**`VerificationAddress`**

More data to come..

**`VerificationBytes`**

More data to come..

**`ResetMemoryAfter`**

More data to come..

**`AddressPointer`**

More data to come..

**`BytesToWrite`**

More data to come..

# Sample

Below is a sample configuration for DxWrapper:

```ini
;; Config file for DirectX DLL Wrapper
[General]
RealDllPath                = AUTO
WrapperMode                = AUTO
LoadCustomDllPath          = sample.dll
ExcludeProcess             = 
IncludeProcess             = 
RunProcess                 = powershell.exe "Mount-DiskImage 'sample.iso'"
WaitForProcess             = 1
DisableLogging             = 0

[Plugins]
LoadPlugins                = 0
LoadFromScriptsOnly        = 0

[Compatibility]
Dd7to9                     = 0
D3d8to9                    = 0
DDrawCompat                = 1
Dinputto8                  = 0
DisableGameUX              = 0
DxWnd                      = 0
EnableDdrawWrapper         = 0
EnableDinput8Wrapper       = 0
EnableDsoundWrapper        = 0
HandleExceptions           = 0
SingleProcAffinity         = 0

[DDrawCompat]
DDrawCompat20              = 0
DDrawCompat21              = 0
DDrawCompatExperimental    = 0
DDrawCompatDisableGDIHook  = 0
DDrawCompatNoProcAffinity  = 0

[ddraw]
ConvertToDirectDraw7       = 0
ConvertToDirect3D7         = 0
DdrawOverrideBitMode       = 0

[Dd7to9]
AutoFrameSkip              = 0
DdrawEmulateSurface        = 0
DdrawReadFromGDI           = 0
DdrawWriteToGDI            = 0
DdrawLimitDisplayModeCount = 0
DdrawUseNativeResolution   = 0
DdrawClippedWidth          = 0
DdrawClippedHeight         = 0
DdrawOverrideWidth         = 0
DdrawOverrideHeight        = 0
DdrawOverrideRefreshRate   = 0
DdrawIntegerScalingClamp   = 0
DdrawMaintainAspectRatio   = 0

[d3d9]
AnisotropicFiltering       = 0
AntiAliasing               = 0
EnableVSync                = 0
EnableWindowMode           = 0
ForceVsyncMode             = 0
FullscreenWindowMode       = 0
WindowModeBorder           = 0

[FullScreen]
FullScreen                 = 1
ForceWindowResize          = 0
WaitForWindowChanges       = 0

[dinput8]
FilterNonActiveInput       = 0

[dsound]
Num2DBuffers               = 0
Num3DBuffers               = 0
ForceCertification         = 0
ForceExclusiveMode         = 0
ForceSoftwareMixing        = 0
ForceHardwareMixing        = 0
ForceHQ3DSoftMixing        = 0
ForceNonStaticBuffers      = 0
ForceVoiceManagement       = 0
ForcePrimaryBufferFormat   = 0
PrimaryBufferBits          = 16
PrimaryBufferSamples       = 44100
PrimaryBufferChannels      = 2
AudioClipDetection         = 0
```
