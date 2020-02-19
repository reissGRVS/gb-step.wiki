# Launching the program

To launch the program run the following in your terminal:  
./gb-step PATH_TO_GBA_BIOS PATH_TO_GBA_GAME 

# Controls

The GBA arrow keys are bound to WASD  
GBA : Keyboard  
A : K  
B : L  
RightBumper : O  
LeftBumper : I  
Start : 1  
Select : 2  

The Esc key will close the program and save the current game to file. 

These bindings can be changed via joypad.cpp, a rebuild will be necessary.

# Debug Mode

In debug mode pressing Space will cause a breakpoint.

From the debug terminal the following commands are available:  

Perform a number of CPU ops: step {numberOfOps}  
Continue program: run  
Toggle logging level: log  
Set breakpoint on register: bp R{registerNumber} {registerValue}  
Set breakpoint on memory write: bp M{memoryAddress}  
Print register contents and register breakpoints: registers  
Print section of memory: memory {address} {optional: numberOfBytes default: 4}  
Print current memory breakpoints: membps  
Write to memory half: write {address} {value}  
Clear all breakpoints: cbp  
Print backtrace of operations: backtrace
