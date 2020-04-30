## Download the Files
To get started download the latest release for your system at the [Releases](../releases/latest) page. <br>
The following platforms will be supported:
* Linux-x64
* Linux-ARM (Raspberry Pi)
* Linux-MUSL-x64 (not common)

If you already have the proper .Net Runtimes installed on your machine, you can use the regular download for your platform.  If you do not have the proper runtimes installed or you are seeing runtime errors, try the Self-Contained version of your platform's release.

In addition to the command-line programs, the SAP1Emu Project will also support a single GUI using Electron.NET, a wrapper around Electron allowing for ASP.NET Core Linkage. <br>
This GUI should be able to run on Windows, Linux, and OSX with x64-bit architecture. ARM will most likely not be supported.

The GUI program is still under development, but instructions for installing it will be found here.

## Extracting the Files
The files come in .tar file to save space when uploading. You will need _tar_ installed on you system to extract the files.

Run the following commands
```bash
wget https://github.com/rbaker26/SAP1EMU/releases/download/1.0.6-beta/SAP1Emu-CLI-linux-x64-self-contained.tar
tar -xvf ./SAP1Emu-CLI-linux-x64-self-contained.tar
mv linux-x64-self-contained/ SAP1Emu-CLI-linux-x64-self-contained/
cd SAP1Emu-CLI-linux-x64-self-contained/
ls -l
```

You should see the following output:
```bash
rbaker@DESKTOP-EUK8SOJ:~/SAP1Emu-CLI-linux-x64-self-contained$ ls -l
total 76880
-rwxr-xr-x 1 rbaker rbaker  204800 Jan  1 19:01 CommandLine.dll
-rwxr-xr-x 1 rbaker rbaker  810368 Feb 28 20:55 Microsoft.CSharp.dll
-rwxr-xr-x 1 rbaker rbaker 1200000 Feb 28 20:55 Microsoft.VisualBasic.Core.dll
-rwxr-xr-x 1 rbaker rbaker   17280 Feb 28 20:55 Microsoft.VisualBasic.dll
-rwxr-xr-x 1 rbaker rbaker   20352 Feb 28 20:55 Microsoft.Win32.Primitives.dll
-rwxr-xr-x 1 rbaker rbaker   59256 Feb 28 20:55 Microsoft.Win32.Registry.dll
-rwxr-xr-x 1 rbaker rbaker    7168 Apr 30 14:16 SAP1EMU.Assembler.dll
-rwxr-xr-x 1 rbaker rbaker    1676 Apr 30 14:16 SAP1EMU.Assembler.pdb
-rwxr-xr-x 1 rbaker rbaker    7168 Apr 30 14:16 SAP1EMU.Engine.dll
-rwxr-xr-x 1 rbaker rbaker    1644 Apr 30 14:16 SAP1EMU.Engine.pdb
-rwxr-xr-x 1 rbaker rbaker   20992 Apr 30 14:16 SAP1EMU.Lib.dll
-rwxr-xr-x 1 rbaker rbaker    8332 Apr 30 14:16 SAP1EMU.Lib.pdb
-rwxr-xr-x 1 rbaker rbaker   86424 Apr 30 14:16 SAP1Emu
... (etc)
```
Finally, use the links below to install the .Net Core Runtimes:
* [Linux](https://docs.microsoft.com/en-us/dotnet/core/install/runtime?pivots=os-linux)
* [Ubuntu 19.04](https://docs.microsoft.com/en-us/dotnet/core/install/linux-package-manager-ubuntu-1910)

## Testing the Download

From the _SAP1Emu-CLI-linux-x64-self-contained/_ directory, the the following:
```bash
./SAP1Emu 
```

You should see the following output
```bash
```
The test files will inform you if there are any problems running the binaries on your particular system.

Once the test file passes, you are ready to run your first SAP1Emu Program.

