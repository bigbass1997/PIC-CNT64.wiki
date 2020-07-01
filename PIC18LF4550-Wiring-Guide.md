_**Check back later for a finished article, still working on documentation...**_  

### Circuit Overview
At minimum the only things you need to run the microcontroller (MCU) is the MCU itself, a couple ceramic capacitors and a crystal (explained more in the #Clock section). The 3.3V used to power the MCU, and the GND, will come from the console itself via the controller port. If you are programming the MCU yourself, you can either power the MCU via the programmer at 5V or simply power it via the console. In the former case, be sure to disconnect the MCU/programmer from the console to avoid possibly sending 5V back to the console. In the latter, be sure that you have disabled the programmer's power supply to the MCU during programming.  

This is the minimum required to make a working controller. Although technically not all inputs need to be hooked up, they should not be left floating. When an input pin is floating, the slightest bit of static or interference can cause it to trigger (even just touching it with your finger for example). Thus, whether you have a switch hooked up or not, each input should be pulled down to ground.  
<a href="https://raw.githubusercontent.com/bigbass1997/PIC-CNT64/master/images/mcu-pinout.png" target="_blank"><img src="https://raw.githubusercontent.com/bigbass1997/PIC-CNT64/master/images/mcu-pinout.png" width="540"></a>
<a href="https://raw.githubusercontent.com/bigbass1997/PIC-CNT64/master/images/without-debounce-inputs.png" target="_blank"><img src="https://raw.githubusercontent.com/bigbass1997/PIC-CNT64/master/images/without-debounce-inputs.png" width="320"></a>  
_(Please refer to the KiCad files for the most up-to-date schematic)_

### Clock
The PIC18LF4550 by itself can produce an 8MHz clock speed, but this isn't fast enough. A crystal and two ceramic capacitors are required in order to produce the max clock speed for this device (48MHz). The firmware is currently set up such that it expects an 8MHz crystal to be used. The two capacitors should be at least 22pF. A higher capacitance will increase the stability of the oscillator but also increases the start up time. 27pF is known to work well.

### Cycle Timing
PIC microcontrollers require 4 steps or "cycles" for most instructions (which is much slower than AVR's, such as Arduino's). However, note that when reading the datasheets it will say 1 cycle for such instructions, not 4, as it defines a cycle differently than AVR.

Thus the effective speed of the program is 1/4th that of the clock. Because our clock runs at 48MHz, most often, 12 instructions will take exactly 1us. Some instructions like GOTO and CALL will use more time.