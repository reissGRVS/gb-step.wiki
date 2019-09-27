## OPTIONS FOR EMULATION

Write own software interpreter. Could also try implementing dynamic translation (complicated).
- Advantages  
	Learn about ARMv4T and workings of ARM7TDMI  
	Above may lead to better understanding of system and codebase as a whole  
	Have access to extensive test suite ROM image (ArmWrestler) which should allow for relatively high confidence in emulation and faster development  
- Disadvantages  
	Unlikely to reach same level of accuracy as other options in the time frame  

Use just QEMU for CPU. or alternative QEMU based CPU emulation lib https://github.com/unicorn-engine/unicorn
- Advantages   
	Already has dynamic translation  
	Can likely base off of an existing processor impl  
	Likely to be very accurate and more performant than my solution  
- Disadvantages  
	Need to familiarise with QEMU (possibly more complicated than just implementing own interpreter). Unicorn engine has better documentation and is more focused on this task, however also has higher potential to be buggy.  
	The above disadvantage but again because QEMU looks disgusting to work with  
	Complexity of syncing dynamic recompilation whilst maintaining the performance benefits of it is extremely high
	There does not seem to be any concept of keeping track of cycles within unicorn, accurate cycle info is required for syncing with other components.


Potential to narrow targeted platforms initially to early RaspPis that run using armel images (https://wiki.debian.org/RaspberryPi) would allow for development of an OS for RPi that emulates GBA.
- Advantages  
	Performance should be excessively good  
	Opens up route to play with hardware directly  
	No instruction decoding required due to compatible CPUs instruction sets  
- Disadvantages  
	Lack of portability  
	Overkill (whether this is actually a disadvantage is a mindset :) )  
