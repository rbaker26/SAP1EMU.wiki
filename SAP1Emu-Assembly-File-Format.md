## SAP1Emu Files
The SAP1Emu Emulator can either take Assembly files or binary files to import the program to execute.
The Assembly language has a one-to-one mapping into binary so it is possible to write your own binary files if you want.

The SAP1Emu Project also contains an Assembler so you can assemble your assembly files into binary and then run them should you want to.
For more about SAP1Emu Binary files, visit the [Binary File](./SAP1Emu-Binary-File-Format) page
All SAP1Emu Assembly Files must end with the ".s" extension.

## The Assembly File
The following is an example of a SAP1Emu Assembly File.
```c++
LDA 0xD
ADD 0xE
ADD 0xF
OUT 0x0
HLT 0x0
...",
0x2 0x8
0x0 0xF
0x0 0xD
```