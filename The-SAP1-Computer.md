The SAP-1 Computer has 11 components that work together to move around 8-bit words in a logical path. T
The components are the following:
* Program Counter
* Memory Address Register (MAR)
* RAM
* Instruction Register
* Controller/Sequencer 
* Accumulator / A Register
* Adder/Subtractor
* B Register
* Output Register
* Binary Display

The block diagram of their connections can be seen below.
![SAP1 Diagram](https://github.com/rbaker26/SAP1EMU/raw/master/wiki/sap1_diagram.jpeg)

It is the job of the Controller/Sequencer to produce the correct microcode to properly control the other components via their control lines. A control line with a line above it is active low.  This means, that the particular function occurs when the Controller/Sequencer sends a low signal to it. Since there is no support for overlining and subscripts in GitHub Wiki, we will refer to these control signals as X_.

For example, the signal for load-B-register will be represented as LB_.

The SAP1Emu program makes some simplification to the SAP-1 from Malvino, but it accomplishes the same thing.