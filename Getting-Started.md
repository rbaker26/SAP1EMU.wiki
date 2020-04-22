## Download the Files
To get started download the latest release for your system at the [Releases](../releases) page. <br>
The following platforms will be supported:
* Windows10-ARM
* Windows10-x64
* OSX.10.14-x64
* Linux-ARM
* Linux-x64
* Linux-MUSL-x64

Note, at this time the project only plans to support a GUI Application for the Windows10-x64 platform because, at this time, WPF does not support .Net Core on non-Windows machines.  
If a Linux/OSX GUI is made, it will probably be an ASP.Net Core WebApp + Electron, but that is not even on the schedule yet.



The SAP1EMU Project was written in C#'s .Net Core framework.  This means Linux and macOS versions will be possible, but x86_64 Windows10 binaries will be the first to be supported.  

If you need a particular binary that is not yet listed, either submit an issue via the [Issues](../issues) page or clone the repo and build your own binary.

Please note: <br>
While the SAP1Emu Project may run on older versions of Windows, it is not supported and Issues regarding its compatibility will be closed.

## Testing the Download
Once you have unpacked the files, run the following to ensure everything works:

Windows10:
```bash
test.bat
```

Linux:
```bash
sudo chmod +x test.sh
./test.sh
```
The test files will inform you if there are any problems running the binaries on your particular system.

Once the test file passes, you are ready to run your first SAP1Emu Program.

