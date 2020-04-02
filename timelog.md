# Timelog

* Game Boy Advance Emulator
* Reiss Greaves
* 2253147G
* Jeremy Singer

## Week 1

### 23 Sep 2019

* *0.5 hours* Read the project guidance notes
* *0.5 hours* Investigate costs of Atlassian suite (Bitbucket, Jira, Confluence, Bamboo)
* *0.5 hours* Setup GitHub repository, create and populate timelog file, setup Zotero
* *1.5 hours* Find emulator development communities and find appropriate documents for GBA emulation
* *4 hours* Skim through technical documents (ARM manual, GBATEK) to find necessary components and outline a rough plan

### 24 Sep 2019

* *4 hours* Attend introduction lectures for team project

### 25 Sep 2019

* *0.5 hours* W1 Meeting
* *3.5 hours* Investigate different emulation options see https://github.com/reissGRVS/gb-step/wiki/notes/1e2de86db090adf6f047cf29099ec002b445af50

### 26 Sep 2019

* *2 hours* Further investigation of emulation options as above

### 27 Sep 2019

* *3.5 hours* Investigating use of unicorn

### 28 Sep 2019

* *1 hours* Investigating use of unicorn
* *3 hours* Researching cycle accurate emulation 
* *1 hours* Looking into cycle calculations for arm IS

### 29 Sep 2019

* *0.5 hours* Summer status report
* *2 hours* Sketch rough system diagram

## Week 2

### 01 Oct 2019

* *1 hours* W2 Meeting and Minutes

### 03 Oct 2019

* *2 hours* Define initial finer level tasks for meeting CPU emulation

### 04 Oct 2019

* *3 hours* Setting up gba skeleton and beginning memory struct, allowing loading of bios and rom image. Also picked logging solution

### 05 Oct 2019

* *3 hours* Created full model of registers, with banking and status register utilities

### 06 Oct 2019

* *0.5 hours* Condition checking implemented\
* *1.5 hours* Planning tasks for CPU implementation and continued reading of the ARM instruction set docs in preparation
* *3 hours* Deciding on how to handle memory writing and reading, first implementation written

## Week 3

### 09 Oct 2019

* *3 hours* Implementation of mode switching and pipeline
* *2 hours* Planning approach towards implementing instruction sets

### 10 Oct 2019

* *3 hours* Experiment with static initialisation of function array for instruction sets, and benchmarking
* *1.5 hours* Further planning of approach towards implementing instruction sets

### 12 Oct 2019

* *1 hours* Investigate suitability of bit fields for helping decode opcodes
* *5 hours* Write initial instruction decoding solution

### 13 Oct 2019

* *3 hours* Data Processing Opcodes implementation

## Week 4

### 15 Oct 2019

* *4 hours* Further Data Processing Opcodes implementation - including flag setting

## Week 5

### 22 Oct 2019

* *1 hours* Adding Multiply Ops
* *3 hours* Adding Single Data Transfer Ops

### 23 Oct 2019

* *2 hours* Adding Single Data Swap and Branches
* *5 hours* Adding Halfword and Blocks Data Transfers
* *0.5 hours* Adding SWI and Undefined

### 24 Oct 2019

* *1 hours* Adding clang format and simple PC advancement/calling instructions
* *0.5 hours* Logging error locations 
* *0.5 hours* Modify existing open source emulator for comparison of instructions executed in BIOS
* *4 hours* Fixing bugs when attempting to run BIOS

### 27 Oct 2019

* *1.5 hours* Find appropriate disassembly tool - Chose ghidra
* *0.5 hours* Identify issues with BIOS running - no PSR Transfers, Thumb Mode or Condition Checking
* *3.5 hours* Finding and fixing BIOS running bugs, getting to point where it tries to switch to Thumb Mode
* *1 hour* Planning approach for mapping ARM -> Thumb mode

## Week 6

### 29 Oct 2019

* *1.5 hours* Deciding on best approach for implementing Thumb and updating CMake to allow C++17. Experiment with templating.
* *2 hours* Implement Thumb Decoder. Seperate ARM instructions into versions that accept a vector of args and normal args.
* *2 hours* Set up fetching and binding of Thumb instructions

### 31 Oct 2019

* *4 hours* Implement all thumb opcodes/mappings
* *2.5 hours* Fixing bugs

## Week 7

### 5 Nov 2019

* *3 hours* Added SFML Window Creation and Screen interface
* *1 hour* Consolidate understanding of memory access cycles and requirements to run ARMWrestler
* *2 hours* Implementing IRQs
* *3 hours* Hunting bugs to get ArmWrestler to run

### 6 Nov 2019

* *4 hours* More bug hunting, squashed enough to get ArmWrestler to display! Hooray
* *0.5 hours* Added joypad input

### 7 Nov 2019

* *4 hours* More bug hunting, now using ArmWrestler to identify fault ALU ops
* *1 hour* Fixed all ALU ops https://github.com/reissGRVS/gb-step/commit/6fd007a841df1cc36cf433c3825298e78ca481d5

### 8 Nov 2019

* *2 hours* Fixed LDs in Armwrestler, all appropriate arm tests now pass. Thumbwrestler is currently broken.

## Week 8

### 12 Nov 2019

* *2 hours* Adding BGMode 4 to PPU
* *2 hours* Researching gdb stubs and planning debugger

### 13 Nov 2019

* *6 hours* Debugger implementation

### 14 Nov 2019

* *5 hours* Further Debugger implementation and refactoring to allow for this

## Week 9

### 18 Nov 2019

* *5 hours* Fixed Thumb ALU mapping and no pipeline flush after pop. Thumbwrestler is now no longer blocked from booting

### 19 Nov 2019

* *1 hour* Fixed Thumb ADD and NEG instructions
* *1 hour* Fixed ROR and RRX
* *2 hours* Fixed Thumb Loads and reduced duplication of code. Thumbwrestler now fully passing.
* *2.5 hours* Rough implementation of BG Mode 0

### 20 Nov 2019

* *5 hours* Design and first implementation of DMA controller and channels

## Week 11

### 2 Dec 2019

* *10 hours* Timer implementation and bug investigation

### 3 Dec 2019

* *3 hours* Further bug investigation and fixing CMP op

### 4 Dec 2019

* *6 hours* Fixed Mode changes, interrupt LR set, LS comparison, Thumb Byte load and store with immediate offset

## Week 12

### 12 Dec 2019
* *6 hours* Researching and implementing proper instruction timing

### 14 Dec 2019
* *8 hours* Fix Thumb LS Sign Ext,  Fixed Thumb IRQs, made BGLine drawing more generic, Fixed IRQ acknowledgments, Fixed DMA increments

### 15 Dec 2019
* *6 hours* Find and fix Thumb SWI bug

## Week 13

### 17 Dec 2019
* *7 hours* Add Text Mode support to PPU, including screens, scrolling, tile flipping and palette resolution.

### 18 Dec 2019
* *6 hours* Added simple OBJ drawing implementation

### 20 Dec 2019
* *1 hour* Status report
* *2 hours* PPU background ordering implementation and horizontal flip bug fix
* *3 hours* Fixing and tidying up timer implementation
* *1 hour* Adding Waitstate timings
* *6 hours* Bug investigation for running Pokemon Emerald

### 21 Dec 2019
* *1 hour* Research Cart Backup types and behaviour
* *1.5 hours* Fix DMA details per channel. Add detection of cart backup types.
* *1.5 hours* Implement Flash Backup Type. Pokemon now boots :1st_place_medal:
* *3 hours* Set DMA memory access timings. Fix frame selection, sprite palette selection and added correct sprite draw order.

### 22 Dec 2019
* *0.5 hours* Add standard SRAM implementation
* *0.5 hours* Add VCounter interrupts
* *2 hours* Made DMA implementation more complete, allowing proper handling for blank DMAs. Solved inconsistent start up rendering. 
* *0.5 hours* Set proper background colour. 

## Week 14

### 23 Dec 2019
* *3 hours* Large refactor and formatting overhaul
* *8 hours* Redesign of IO registers

### 24 Dec 2019
* *4 hours* Finish redesign of IO registers
* *2 hours* Investigating unusual segfault

### 25 Dec 2019
* *2 hours* Changed ToSize functions to safer implementation with reporting of errors.
* *0.5 hours* Implement HALT. BIOS now completes! :100: 


## Week 14

### 19 Jan 2020

* *1 hour* Fixing build issues for clang
* *2 hours* Bug hunting. Fixed issue with interrupt handling skipping an instruction. Pokemon Emerald now runs.
* *0.5 hours* Stripped out most logging to improve performance.
* *0.5 hours* Research profiling tools

## Week 15

### 22 Jan 2020

* *1 hour* Added exit using ESC and save functionality for Flash
* *1 hour* Redesigned parameter parsing to minimise memory allocs
* *2 hours* Improved RegisterSet efficiency e.g. by reducing shifts
* *4 hours* Made CPU fully compliant with eggvance gba-suite arm tests

### 23 Jan 2020

* *2 hours* Made CPU fully compliant with eggvance gba-suite arm tests
* *0.5 hours* Add SRAM save files

### 24 Jan 2020

* *0.5 hours* Further performance improvements, reducing copies, cutting logging
* *2.5 hours* Redesign PPU Text Mode to increase performance
* *0.5 hours* Made compatible with AppleClang

### 25 Jan 2020

* *1 hour* Fixed sprite bug at edge of display

### 26 Jan 2020

* *5 hours* Implement blending effects
* *5 hours* Implement RotScale backgrounds

## Week 16

### 27 Jan 2020

* *1 hour* Fixes for RotScale backgrounds
* *0.5 hour* Fixed obj transparency to only apply on correct layers
* *2 hours* PPU object and affine refactoring. Initial attempt at affine objects.
* *4 hours* Add affine sprite support
* *0.5 hours* Fix HFlip bug
* *0.5 hours* Improve Timers performance. Reducing unnecessary calls to each Timer.
* *0.5 hours* Minor PPU speedups.
* *2 hours* Added Operation caching.

### 28 Jan 2020
* *0.5 hours* Improve OBJ rendering efficiency
* *1 hour* Meeting with Jeremy to discuss plan for dissertation

### 29 Jan 2020
* *1 hour* Developing Evaluation plan, including emulators to compare against and ROMs to compare with
* *1 hour* Read hall of fame dissertation evaluations

### 30 Jan 2020
* *4 hours* Selecting and modifying emulators to allow for benchmarking.

### 31 Jan 2020
* *7 hours* Modifying emulators to allow for benchmarking, writing scripts to evaluate and extract data, running evaluations

### 2 Feb 2020
* *4 hours* Developing outline of evaluation and benchmarking pokemon on laptop

### 3 Feb 2020
* *120 hours* Throughout February/May working on dissertation. Not listed individually

## Week 18

### 12 Feb 2020
* *3 hours* Pregenerate DataProc Shift details. Minimise DMA controller checking.

### 15 Feb 2020
* *4 hours* Reintroduce memory interface and extract IRQ to own interface

## Week 18

### 21 Feb 2020
* *3 hours* PPU Refactoring, including object drawing and SFX
* *1 hour* Added Controller support

## Week 21

### 15 Mar 2020
* *3 hours* Laid out base for APU IO, APU, and DMA APU Requests

## Week 22

### 16 Mar 2020
* *5 hours* Implement Audio Digital Channels

### 17 Mar 2020
* *3 hours* Find and fix Timer overflow

## Week 23

### 23 Mar 2020
* *8 hours* Window effect implemented and fixing OBJ effects

### 24 Mar 2020
* *3 hours* Mosaic effect implemented

## Week 24

### 1 Apr 2020
* *3 hours* Reintroduce logging and properly encapsulate logging and joypad