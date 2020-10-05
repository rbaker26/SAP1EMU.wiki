# A lot of this is outdated. Documentation is slowly moving over to [sap1emu.net/Docs/Docs](https://sap1emu.net/Docs/Docs)
# SAP1Emu Project Releases
This briefly summarized the changes made in each release.  <br>
For more info, check out the Release and its related Pull Requests.

## [1.14.0 - SAP1Emu](../releases/tag/1.14.0)
 * Implemented JNQ, JLT and JGT Jump Instructions 
 * Updated OpCodes to fix broken jumps ( #52 fixes #44 )

## [1.13.2 - SAP1Emu](../releases/tag/1.13.2)
 * Fixed Bug in Infinite Loop Detection
 * Added Debug Logs

## [1.13.1 - SAP1Emu](../releases/tag/1.13.1)
 * Fixed Bug in Load from File in GUI
 * Added Save to File in GUI

## [1.13.0 - SAP1Emu](../releases/tag/1.13.0)
 * Added Ben Eater OpCodes for GUI
 * Added support for "Load from File" for GUI

## [1.12.1 - SAP1Emu](../releases/tag/1.12.1)
* Added Ben Eater Opcodes.
* LDI not yet implamented.

## [1.12.0 - SAP1Emu](../releases/tag/1.12.0)
* Added additional OpCode Support via JSON config file

## [1.11.0 - SAP1Emu-CLI (beta)](../releases/tag/1.11.0)
* Parser Update - Comment Support and other fixes

## [1.10.2 - SAP1Emu-CLI (beta)](../releases/tag/1.10.2-beta)
* Bug Fix - Infinite Loop Detector

## [1.10.1 - SAP1Emu-CLI (beta)](../releases/tag/1.10.1-beta)
* SamVer Fix

## [1.10.0 - SAP1Emu-CLI (beta)](../releases/tag/1.10.0-beta)
* Added -O Flag to set output to only the Output Register contents at each T6

## [1.9.2 - SAP1Emu-CLI (beta)](../releases/tag/1.9.2-beta)
* Changed default output file from a.out to a.txt for clarity 

## [1.9.1 - SAP1Emu-CLI (beta)](../releases/tag/1.9.1-beta)
* Large Codebase Refactor
 
## [1.9.0 - SAP1Emu-CLI (beta)](../releases/tag/1.9.0-beta)
* Added JIC (Jump-If_Carry) Instruction Support
* Optimized Engine 


## [1.8.0 - SAP1Emu-CLI (beta)](../releases/tag/1.8.0-beta)
* Added Infinite Loop Detection to Engine
* Updated Frame Output to print all 8-bits of IReg instead of the just the upper nibble


## [1.7.0 - SAP1Emu-CLI (beta)](../releases/tag/1.0.7-beta)
* Added support for the JEQ instruction


## [1.6.0 - SAP1Emu-CLI (beta)](../releases/tag/1.0.6-beta)
* Started consistent naming for Releases
* Added support for STA and JMP instructions


## [1.5.0 SAP1Emu Beta (CLI Only)](../releases/tag/1.0.5)
* Bug Fix - [Nested Directories in Release Binaries](../../issues/17)


## [1.4.0 - Added Debug mode to CLI](../releases/tag/1.0.4)
* Added Debug mode, allows single-stepping through TStates
* Added -d Flag to Engine CLI to enable Debug mode


## [1.3.0 - SAP1Emu - Frame Support Added](../releases/tag/1.0.3)
* Added Debug Frames to Engine
* Updated Engine CLI to include -f and -F flags to toggle Frame output


## [1.2.0 - SAP1Emu - First Major Pre-Release](../releases/tag/1.0.2)
* First release of the Engine CLI
* Supports Malvino's Instruction Set
  * LDA 
  * ADD
  * SUB
  * OUT
  * HLT