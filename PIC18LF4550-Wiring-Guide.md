_**Check back later for a finished article, still working on documentation...**_  

### Circuit Overview
At minimum the only things you need to run the microcontroller (MCU) is the MCU itself, a couple ceramic capacitors and a crystal (explained more in the #Clock section). The 3.3V used to power the MCU, and the GND, will come from the console itself via the controller port. If you are programming the MCU yourself, you can either power the MCU via the programmer at 5V or simply power it via the console. In the former case, be sure to disconnect the MCU/programmer from the console to avoid possibly sending 5V back to the console. In the latter, be sure that you have disabled the programmer's power supply to the MCU during programming.

For practical applications however, you will want to add additional components for each button input, in order to reduce/eliminate switch bouncing.

### Clock
The PIC18LF4550 by itself can produce an 8MHz clock speed, but this isn't fast enough. A crystal and two ceramic capacitors are required in order to produce the max clock speed for this device (48MHz). The firmware is currently set up such that it expects an 8MHz crystal to be used. The two capacitors should be at least 22pF. A higher capacitance will increase the stability of the oscillator but also increases the start up time. 27pF is known to work well.



It can come in three different packages: PDIP (through-hole), TQFP (surface mounted), and QFN (surface mounted). The PDIP has 40 pins, the two latter packages have 4 extra pins for optional dedicated programming pins.