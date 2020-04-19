## Malvino's SAP-1 Instruction Set
The SAP-1 Computer outlined by Malvino supported only five instructions:
```c++
LDA addr   // A Register = RAM[addr] 
ADD addr   // A Register = A Register + RAM[addr]
SUB addr   // A Register = A Register - RAM[addr]
OUT 0x0    // Output Register = A Register
HLT 0x0    // Halt Execution
```

## SAP1Emu's Expanded Instruction Set
The SAP1Emu Project expands on this by adding more instructions.  It is still fully compatible with Malvino's instruction set without any side effects. If you don't want to use the expanded instruction set, you simply don't use them in your program.
```c++
LDA addr   // A Register = RAM[addr] 
ADD addr   // A Register = A Register + RAM[addr]
SUB addr   // A Register = A Register - RAM[addr]
STA addr   // RAM[addr] = A Register
JMP addr   // Program Counter = RAM[addr]
OUT 0x0    // Output Register = A Register
HLT 0x0    // Halt Execution
NOP 0x0    // No Operation (must come after HLT)
```
With this expanded instruction set, the SAP1Emu emulator can run much more sophisticated programs.

### Macros
The SAP1Emu Instruction Set also has one macro:
```c++
...        // Fill with NOP's until the data section
```
Its usage is covered in the [Assembly File](./SAP1Emu-Assembly-File-Format) page.