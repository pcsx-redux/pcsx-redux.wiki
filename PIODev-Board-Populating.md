When building a [PIO Dev Board](https://github.com/grumpycoders/pcsx-redux/wiki/PIODev-Board), while ordering on jlcpcb, the top layer will not be populated. Here are instructions to populate it.

There are 14 bypass capacitors to install. All of them are 603 capacitors, and you can use any generic 25V or 50V capacitor for them. They are all marked with "BP".

Overall view of the top layer of the PCB:

[[images/PIO-Dev/overall.png]]

The 12Mhz oscillator and its bypass capacitor go here:

[[images/PIO-Dev/clock.png]]

There are 12 bypass capacitor right on top of the FT2232H. There also 3 ferrite beads, marked with "FB", and 2 ESD diodes, placed vertically on this picture. And finally, there is one 4.7uF tentalum polarized capacitor for the FT2232H's built in vcore regulator.

[[images/PIO-Dev/ft2232h-top.png]]

Here is the location for the 5v regulator, with its 10uF input tentalum polarized capacitor, and its 22uF output tentalum polarized capacitor. It has one bypass capacitor on the input side.

[[images/PIO-Dev/regulator.png]]

And near the PIO plug, there is a SOD-123 schottky diode and a 10uF tentalum polarized capacitor on the 3.3v power line.

[[images/PIO-Dev/power-in.png]]