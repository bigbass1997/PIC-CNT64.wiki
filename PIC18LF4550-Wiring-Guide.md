_**Check back later for a finished article, still working on documentation...**_  

The PIC18LF4550 by itself can produce an 8MHz clock speed, but this isn't fast enough. A crystal and two ceramic capacitors are required in order to produce the max clock speed for this device (48MHz). The firmware is currently set up such that it expects an 8MHz crystal to be used. The two capacitors should be at least 22pF. A higher capacitance will increase the stability of the oscillator but also increases the start up time. 27pF is known to work well.



It can come in three different packages: PDIP (through-hole), TQFP (surface mounted), and QFN (surface mounted). The PDIP has 40 pins, the two latter packages have 4 extra pins for optional dedicated programming pins.