# A lot of this is outdated. Documentation is slowly moving over to [sap1emu.net/Docs/Docs](https://sap1emu.net/Docs/Docs)

### Table of Contents 
* [Home](./home)
* [The SAP-1 Computer](./The-SAP1-Computer)
* Getting Started
  * [SAP1Emu.net](./Web-App)
  * [Windows10](./Getting-Started-Windows)
  * [Mac OSX](./Getting-Started-Mac-OSX)
  * [Linux](./Getting-Started-Linux)
  * [Your First Program](./Writing-your-First-Program)
  * [FAQ](./Getting-Started-FAQ)
* SAP1Emu
  * [Instruction Set](./SAP1Emu-Instruction-Set)
  * [Assembly File](./SAP1Emu-Assembly-File-Format)
  * [Binary File](./SAP1Emu-Binary-File-Format)
  * [Assembler](./SAP1Emu-Assembler)
  * [Emulator](./SAP1Emu-Emulator)
  * [Version History](./Version-History)

# The SAP1Emu Project 
[![Build Status](https://travis-ci.org/rbaker26/SAP1EMU.svg?branch=master)](https://travis-ci.org/rbaker26/SAP1EMU) 
![.NET Core](https://github.com/rbaker26/SAP1EMU/workflows/.NET%20Core/badge.svg) 
[![codecov](https://codecov.io/gh/rbaker26/SAP1EMU/branch/master/graph/badge.svg)](https://codecov.io/gh/rbaker26/SAP1EMU)
![GitHub All Releases](https://img.shields.io/github/downloads/rbaker26/SAP1EMU/total?color=blue) 
![GitHub language count](https://img.shields.io/github/languages/count/rbaker26/SAP1EMU) 
![GitHub top language](https://img.shields.io/github/languages/top/rbaker26/SAP1EMU)
![GitHub](https://img.shields.io/github/license/rbaker26/SAP1EMU)
![GitHub tag (latest SemVer)](https://img.shields.io/github/v/tag/rbaker26/SAP1EMU)

SAP1Emu is a project designed to emulate the SAP-1 Computer featured in the textbook _Digital Computer Electronics_ by Malvino & Brown.

SAP-1 stands for "Simple As Possible Computer v1" and it is a common project for college students in Intro to Computer Architecture & Machine Language or Intro to Computer Electronics courses. This project seeks to create a set of applications that can help students debug their programs before running them on a physical SAP-1 computer.

The original SAP-1, as outlined by Malvino contains eleven components and has five instructions, but this project will allow the addition of more instructions simply by adding more microcode to the Sequencer.

Before running any programs on this emulator, it is important to know how the SAP-1 Computer works and the SAP-1 Assembly Language.
Make sure to check out our tutorials on these before trying to write a SAP-1 Program.
This the SAP1Emu Project supports a broader instruction set than Malvino's SAP-1.