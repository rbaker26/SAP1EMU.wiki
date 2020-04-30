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
STB addr   // RAM[addr] = B Register
JMP addr   // Program Counter = RAM[addr]
JEQ addr   // If A=0, Program Counter = RAM[addr]     // Not yet implemented as of 1.0.6-beta
JNQ addr   // If A!=0, Program Counter = RAM[addr]    // Not yet implemented as of 1.0.6-beta
JLT addr   // If A<0, Program Counter = RAM[addr]     // Not yet implemented as of 1.0.6-beta
JGT addr   // If A>0, Program Counter = RAM[addr]     // Not yet implemented as of 1.0.6-beta
OUT 0x0    // Output Register = A Register
HLT 0x0    // Halt Execution
NOP 0x0    // No Operation (must come after HLT)
```
With this expanded instruction set, the SAP1Emu emulator can run much more sophisticated programs.

#### Memory Referenced Intructions
A memory referenced instruction is an instruction that takes a memory address as its operand.
All memory address in SAP1Emu Assembly must be a 4-bit hex value in the form 0xH. <br>
LDA, ADD, SUB, STA, and JMP are all memory referenced instructions.

#### Non-Memory Referenced Instruction
A non-memory referenced instruction still needs an operand, but it does not do anything.
By convention, it is suggested to use 0x0 after a non-memory referenced instruction.<br>
OUT, HLT and NOP are all non-memory referenced instructions.



### Macros
The SAP1Emu Instruction Set also has one macro:
```c++
...        // Fill with NOP's until the data section
```
Its usage is covered in the [Assembly File](./SAP1Emu-Assembly-File-Format) page.