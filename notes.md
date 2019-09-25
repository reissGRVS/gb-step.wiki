OPTIONS FOR EMULATION

Write own software interpreter. Could also try implementing dynamic translation (complicated).
- Advantages
	Learn about ARMv4T and workings of ARM7TDMI
	Above may lead to better understanding of system and codebase as a whole
- Disadvantages
	Unlikely to reach same level of accuracy as other options in the time frame

Use just QEMU for CPU.
- Advantages 
	Already has dynamic translation, 
	Can likely base off of an existing processor impl
	Likely to be very accurate and more performant than my solution
- Disadvantages
	Need to familiarise with QEMU (possibly more complicated than just implementing own interpreter)
	The above disadvantage but again because QEMU looks disgusting to work with


Potential to narrow targeted platforms initially to RaspPi would 
allow for development of an OS for RPi that emulates GBA. 
This would be possible on ARM11 processor based RPis (and I think all others, not currently certain) due to compatibility with ARM7TDMI, allowing for no software instruction decoding.
- Advantages
	Performance should be excessively good
	Opens up route to play with hardware directly
- Disadvantages
	Lack of portability
	Overkill (whether this is actually a disadvantage is a mindset :) )
