# The Command-Line Emulator

The SAP1 Emulator has two interfaces, a Command-Line Interface (CLI) and a Graphical-User Interface (GUI).
As of release 1.0.8-beta, only the CLI has been release and the GUI is still under development.  <br>
Once the GUI is release, a separate page in the wiki will be created to cover its use.

## Calling the Emulator
The only difference between the Windows and Linux/MacOSX versions of the CLI is how to call them from the command line.
Note the difference between calling the program from the different OS's.

Make sure the directory (folder) that your command prompt is in is the same directory that you downloaded the SAP1Emu Project to.  See []() page for more information.
Windows 10:
```cmd
SAP1Emu.exe <options>
```

Linux / MacOSX
```bash
./SAP1Emu <options>
```

As you can see only the start of the invocation is different.  The **<options>** part of the command will be the same for all operating systems.

**Note, for the rest of this tutorial, we will assume the Windows invocation of the SAP1 program.  Linux users please adjust accordingly.**

## Flags and Options
If you run the SAP1 with the **--help** flag, you should see the following:

```bash
C:\>SAP1Emu.exe --help
SAP1Emu 1.0.8
Copyright (C) 2020 Bob Baker

  -s, --source-file     Required.
                        <FileName>.s Input file containing assembly code.
                        <FileName>.b Input file containing compilied binary.

  -o, --output-file     (Default: a.out) Place the output into <file>.

  -v, --verbose         Set output to verbose.
                        (inlcudes debug statements from the engine)

  -V, --very-verbose    Set output to very verbose.
                        (includes debug statements from the engine and the input file in output)

  -f, --fframe          Include final frame in the output file.

  -F, --Fframe          Include all frames in the output file.

  -d, --debug           Turns on Debug Mode

  --help                Display this help screen.

  --version             Display version information.


C:\Users\007ds\Documents\GitHub\SAP1EMU\SAP1EMU.Engine-CLI\bin\Release\netcoreapp3.1>**Note, for the rest of this tutorial, we will assume the Windows invocation of the SAP1 program.  Linux users please adjust accordingly**
'**Note' is not recognized as an internal or external command,
operable program or batch file.


See the [Assembly File](./SAP1Emu-Assembly-File-Format) page for more details on how to properly structure a SAP1Emu Assembly File.


Stuff about infinite loop detection