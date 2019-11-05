This is the expected process of development, each Component will have its own [project](https://github.com/reissGRVS/gb-step/projects) and will have the main tasks outlined, finer detail of tasks for each Component will be seen on their respective project boards. Development will likely not follow each stage linearly as many of them can be worked on in parallel. However CPU is crucial to be mostly complete before progressing to any other stage.

## Component 1 - CPU
### Tasks
Top level model of system
* Implement all required Memory
* Implement Common Interface for Reading and Writing to Memory
* Implement reading of supplied ROM image

Implement basics of CPU
* Fetch Decode Execute Pipeline
* ARM instruction set
* Thumb instruction set
* _Finer details_

### Completion criteria
Passing significant portion of [ArmWrestler](https://github.com/reissGRVS/Emu-Docs/blob/master/Game%20Boy%20Advance/test_roms/arm_wrestler/armwrestler.gba) test ROM image

[Note that this will require GPU output]

## Component 2 - PPU and Display
### Tasks
Each subsection of GBATEK [LCD Video Controller](https://problemkaputt.de/gbatek.htm#gbalcdvideocontroller) specs
* Registers
* VRAM
* Sprites

Graphics Interface
* Specify interface for displaying graphics  
* Choose GFX framework and implement display

### Completion Criteria
_Pokemon Emerald_ has playable graphics (not necessarily perfect). NB Pokemon Emerald is chosen here as it is the only game I currently have access to and from discussion within emulator development communities doesn't expose many edge cases or unusual hardware behaviour

## Component 3 - Input Device
### Tasks
Allow for basic inputs using keyboard mapping to the GBAs 4 Direction Keys and 6 Buttons  
Bonus tasks are 
* Allow for live config of input mapping
* Allow for use of gamepads (or other non keyboard input device)

### Completion Criteria
_Pokemon Emerald_ reacts as expected to input

# Extra Components

## Component 4 - APU and Audio
### Tasks
* Implement APU
* Implement Audio Device for output
* Add Audio controls (Volume)

### Completion Criteria
_Pokemon Emerald_ audio is as expected. Minor bugs and inconsistencies accepted.

## Component 5 - Link Cable
### Tasks
Allow for intra emulator process link cable networking possibly extending to LAN based. From community discussion I have gleaned that many games will timeout networking easily causing difficulties in anything beyond LAN based link cable functionality. This may be an area to explore if time permits.

### Completion Criteria
_Pokemon Emerald_ trading works correctly. This does not time out easily so will be a relatively lax first test of link cable functionality.