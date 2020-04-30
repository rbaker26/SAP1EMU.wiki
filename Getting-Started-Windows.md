## Download the Files
To get started download the latest release for your system at the [Releases](../releases/latest) page. <br>
The following platforms will be supported:
* Windows10-x64
* Windows10-ARM (not common)
* OSX.10.14-x64
* Linux-ARM (Raspberry Pi)
* Linux-x64
* Linux-MUSL-x64 (not common)

If you already have the proper .Net Runtimes installed on your machine, you can use the regular download for your platform.  If you do not have the proper runtimes installed or you are seeing runtime errors, try the Self-Contained version of your platform's release.

In addition to the command-line programs, the SAP1Emu Project will also support a single GUI using Electron.NET, a wrapper around Electron allowing for ASP.NET Core Linkage. <br>
This GUI should be able to run on Windows, Linux, and OSX with x64-bit architecture. ARM will most likely not be supported.

The GUI program is still under development, but instructions for installing it will be found here.

## Extracting the Files
The files come in .zip or .tar file to save space when uploading. You may need some program to unzip them depending on your OS.

**Windows 10-x64**
1. Download the SAP1Emu-CLI-win10-x64-self-contained.zip file from the [Releases](../releases/latest) page
2. Right-Click the .zip file and select _Extract All_  [![](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to1.png?raw=true)](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to1.png?raw=true)
3. On the popup window, click _Extract_ [![](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to2.png?raw=true)](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to2.png?raw=true)
4. A new folder should appear next to the .zip file with the same name as the .zip file [![](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to3.PNG?raw=true)](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to3.PNG?raw=true)
5. Click on this new folder, and you should see the following files  [![](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to4.PNG?raw=true)](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to4.PNG?raw=true)
6. Use this installer from [Microsoft Docs](https://dotnet.microsoft.com/download/dotnet-core/thank-you/runtime-desktop-3.1.3-windows-x64-installer) to install the .Net Core Runtime. for Windows10-x64





## Testing the Download
If you wish to download some premade SAP1Emu Programs and test files, you can download them [here](https://github.com/rbaker26/SAP1EMU/tree/master/test_install)

Windows10:
```bash
test.bat
```


The test files will inform you if there are any problems running the binaries on your particular system.

Once the test file passes, you are ready to run your first SAP1Emu Program.

