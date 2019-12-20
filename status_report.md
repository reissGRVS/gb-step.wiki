
## Game Boy Advance Emulator
#### Reiss Greaves 
#### 2253147G 

## Proposal
### Motivation
The purpose of developing this emulator is to allow for the large library of GameBoy Advance games to continue to be played, well past the hardwares lifetime. This can be looked at as the preservation of the artforms history
Whilst there are already existing emulation efforts, no emulator so far gives full support for all of the original hardwares functionality. Whilst this will be out of scope for the length of this project, the end product of this should be easily able to be developed upon to further completion.



### Aims
* Accurately emulate ARM7TDMI as a single detachable component, this will be measured using various test ROMs.
* Provide simple debugging facilities, allow for simple breakpoints and viewing of current state (registers and memory).
* Emulate necessary components to run games. This includes, PPU, DMA Channels, Timers, Internal Memory, and GamePak cartridges. (Notably APU has been left out as games can run without sound initially). Completion criteria for this is to be able to play Pokemon Emerald, due to this being the only game I owned at the time of starting the project.
* Ensure emulation is efficient enough to run at full speed of the original hardware on modern systems (I will be using my own desktop to benchmark).

## Progress
* ARM7TDMI is emulated and passes all appropriate tests in the ARMWrestler test rom.
* Simple debugging in the form of register content breakpoints, and memory access breakpoints, as well as memory modification, and state views with registers and memory.
* Memory is modelled but currently does not implement Waitstates properly
* GamePak cartridges allow for reading but not writing, so no save files are available
* DMA and Timers have an initial implementation that works for some simple cases but needs further development
* PPU has basic Tile based and Bitmap based rendering implemented. Requires further work for OBJ rendering and special effects (alpha bleeding, mosaic, scaling and rotating)
* A variety of test ROMs work, although Pokemon Emerald current crashes at start up due to unsupported writes. Kirbys Nightmare in Dreamland sometimes allows for progress through into the levels, and whilst it has its issues with crashes looks promisingly close to full support.
* Emulator has currently not been benchmarked

## Problems and risks
### Problems
* The most significant problems have been CPU implementation bugs. These were mitigated by the simple debugging facilities and use of other open source emulators as reference.

### Risks
* Bugs arising from the interoperation of components, such as DMA timings, and Timer behaviour triggering interrupts before the appropriate data has been transfered.
This will be mitigated by further use of test suite ROMs, specifically mgba_suite (a test suite created by the developer of the current most accurate emulator) as this has a large number of tests to a very high level of detail.


## Plan
* Pre Semester 2 I plan to further the PPU, DMA and Timers development to a point of Pokemon Emerald running correctly.
* Till the end of January I plan to continue with PPU, DMA and Timers development, depending on which area needs most attention, as well as increasing test acceptance from mgba-suite.
* First half of February should be work on efficiency improvement of the emulator, including benchmarking and writing of this section of the evaluation.
* The remaining time until the deadline should be focused on writing the dissertation.
* If there is spare time additional functionality can be added.