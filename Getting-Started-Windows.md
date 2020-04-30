## Download the Files
To get started download the latest release for your system at the [Releases](../releases/latest) page. <br>
The following Windows platforms will be supported:
* Windows10-x64 
* Windows10-ARM (not common - for low budget Windows tablets)

If you already have the proper .Net Runtimes installed on your machine, you can use the regular download for your platform.  If you do not have the proper runtimes installed or you are seeing runtime errors, try the Self-Contained version of your platform's release.

In addition to the command-line programs, the SAP1Emu Project will also support a single GUI using Electron.NET, a wrapper around Electron allowing for ASP.NET Core Linkage. <br>
This GUI should be able to run on Windows, Linux, and OSX with x64-bit architecture. ARM will most likely not be supported.

The GUI program is still under development, but instructions for installing it will be found here.

## Extracting the Files
The files come as .zip files to save space when uploading. Windows10 should natively support .zip files.

1. Download the SAP1Emu-CLI-win10-x64-self-contained.zip file from the [Releases](../releases/latest) page
2. Right-Click the .zip file and select _Extract All_  [![](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to1.png?raw=true)](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to1.png?raw=true)
3. On the popup window, click _Extract_ [![](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to2.png?raw=true)](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to2.png?raw=true)
4. A new folder should appear next to the .zip file with the same name as the .zip file [![](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to3.PNG?raw=true)](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to3.PNG?raw=true)
5. Click on this new folder, and you should see the following files  [![](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to4.PNG?raw=true)](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to4.PNG?raw=true)
6. Use this installer from [Microsoft Docs](https://dotnet.microsoft.com/download/dotnet-core/thank-you/runtime-desktop-3.1.3-windows-x64-installer) to install the .Net Core Runtime. for Windows10-x64


## Testing the Download
The SAP1Emu command-line tools are "run in place".  This means, once downloaded, you can just run the files without running an installer.  

The SAP1Emu GUI will have an all-in-one installer.

To test the download, follow these steps:
1. Open the folder where the .zip file was extracted to (SAP1Emu-CLI-win10-x64/)
2. Open Command Prompt in this location by clicking the URL Bar at the top of the File Explorer and enter 
```cmd 
cmd
```
  and click _Enter_
[![](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to5.PNG?raw=true)](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to5.PNG?raw=true)
[![](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to6.PNG?raw=true)](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to6.PNG?raw=true)

3. Once the Command Prompt window opens, type in the following and _enter_
```cmd 
SAP1Emu.exe
```

You should see the following output:
[![](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to7.PNG?raw=true)](https://github.com/rbaker26/SAP1EMU/blob/master/wiki/windows-how-to7.PNG?raw=true)

If you see an error message regarding the .Net Core Runtime, please install using the link about (Extracting the Files, Step #6)

## You're Done
Please see the [Your First Program](./Writting-Your-First-Program) page to learn how to make the assembly files.

