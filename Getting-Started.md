## Download the Files
To get started download the latest release for your system at the [Releases](../releases/latest) page. <br>
The following platforms will be supported:
* Windows10-ARM
* Windows10-x64
* OSX.10.14-x64
* Linux-ARM
* Linux-x64
* Linux-MUSL-x64

If you already have the proper .Net Runtimes installed on your machine, you can use the regular download for your platform.  If you do not have the proper runtimes installed or you are seeing runtime errors, try the Self-Contained version of your platform's release.

In addition to the command-line programs, the SAP1Emu Project will also support a single GUI using Electron.NET, a wrapper around Electron allowing for ASP.NET Core Linkage. <br>
This GUI should be able to run on Windows, Linux, and OSX with x64-bit architecture. ARM will most likely not be supported.

## FAQ

### How do I install the correct .Net Runtimes?
This is only needed if you want to run the non-self-contained binaries.  

Microsoft Docs contain all the information you will need to get the proper .Net Runtimes installed.
Click on your platform to be taken to the correct Microsoft Docs Page.
* [Windows10](https://docs.microsoft.com/en-us/dotnet/core/install/runtime?pivots=os-windows)
* [mac-OSX](https://docs.microsoft.com/en-us/dotnet/core/install/runtime?pivots=os-macos)
* [Linux](https://docs.microsoft.com/en-us/dotnet/core/install/runtime?pivots=os-linux)
* [Ubuntu 19.04](https://docs.microsoft.com/en-us/dotnet/core/install/linux-package-manager-ubuntu-1910)

### What if my Platform is not supported?
If you need a particular binary that is not yet listed, either submit an issue via the [Issues](../issues) page or clone the repo and build your own binary.

### Will this run on older versions of Windows? 
Maybe, but it will not be supported.  Any issues submitted regarding older versions of Windows will be closed.

## Testing the Download
If you wish to download some premade SAP1Emu Programs and test files, you can download them [here](https://github.com/rbaker26/SAP1EMU/tree/master/test_install)

Windows10:
```bash
test.bat
```

Linux/OSX:
```bash
sudo chmod +x test.sh
./test.sh
```
The test files will inform you if there are any problems running the binaries on your particular system.

Once the test file passes, you are ready to run your first SAP1Emu Program.

