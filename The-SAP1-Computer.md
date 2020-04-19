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

It is the job of the Controller/Sequencer to produce the correct microcode to properly control the other components via their control lines. A control line with a line above it is active low.  This means, that the particular function occurs when the Controller/Sequencer send a low signal to it.  For example <p text-decoration: overline>Lb</p>
The SAP1Emu Emulator 