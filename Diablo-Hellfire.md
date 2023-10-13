![Diablo Hellfire](https://github.com/elishacloud/wiki-attachments/raw/master/dxwrapper/Games/Diablo%20Hellfire/Diablo%20Hellfire.png)
### Status

_Supported on Windows 10/11_

I am using the retail CD version of Diablo Hellfire.

_Patch updated: October 13th, 2023_

### Problem

The first problem I had with Diablo Hellfire was that the colors looked messed up on Windows 10/11.

### Initial Solution

There are other patches for Diablo Hellfire like this one [here](http://khanduras.net/repo/diablopatchfinal-rar/).  However I found out that Diablo Hellfire also worked fine with the DdrawCompat libraries.

### Current Solution

The current solution no longer requires DDrawCompat. Instead I am using [Dd7to9](https://github.com/elishacloud/dxwrapper/wiki/DirectDraw-to-Direct3D9-Conversion), which is able to convert the DirectDraw APIs to Direct3D 9.

### Installation

In order to install the Windows 10/11 patch for Diablo Hellfire you can follow these steps:  
 1. Download the fix below.  
 2. Unzip the files to your Diablo Hellfire installation folder (where the `hellfire.exe` file exists).  
 3. Start the game and enjoy!  

If you run into issues check the compatibility settings.  I am running with the all the compatibility settings disabled.

![Compatibility Settings](https://github.com/elishacloud/wiki-attachments/raw/master/dxwrapper/Games/Diablo%20Hellfire/Compatibility.png)

### Download

Here is the [Download](https://github.com/elishacloud/wiki-attachments/raw/master/dxwrapper/Games/Diablo%20Hellfire/hellfire-fix.zip) for the patch to fix Diablo Hellfire on Windows 10/11.  

This download contains 3 files:  
 - ddraw.dll
 - dxwrapper.dll
 - dxwrapper.ini

### Other Links

Also check out the [Diablo DirectDraw Patch](http://www.strangebytes.com/index.php/projects/1-diablo-1-windows-7-vista-patch).