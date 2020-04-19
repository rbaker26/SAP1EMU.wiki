## Malvino's SAP-1 Instructions
The SAP-1 Computer outlined by Malvino supported only five instructions:
```c++
LDA addr   // A Register = RAM[addr] 
ADD addr   // A Register = A Register + RAM[addr]
SUB addr   // A Register = A Register - RAM[addr]
OUT 0x0    // Output Register = A Register
HLT 0x0    // Halt Execution
```