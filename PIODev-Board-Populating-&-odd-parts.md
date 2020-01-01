# Odd parts and replacements
While most of the parts on the boards are quite off the shelve and easy to procure, there's a few things that need special attention.

## Debugging headers
The 2x8 and 2x5 debugging headers mentioned in the BoM file are expensive for what they are, and the plastic shell makes it difficult to solder them properly. They can easily be replaced with SMD headers, [such as these](https://www.ebay.com/itm/2x40-Dual-Row-2-54mm-SMD-Surface-Mount-Straight-Male-Pin-Header-Pack-of-5/302024251425?ssPageName=STRK%3AMEBIDX%3AIT&_trksid=p2060353.m2749.l2649).

## The Flash socket
This is the only part that seems to only be sourceable through [eBay and others](https://www.ebay.com/itm/1PCS-TSOP48-TSOP-48-Socket-For-Programmer-NAND-FLASH-IC-NEW-S/182395938731?ssPageName=STRK%3AMEBIDX%3AIT&_trksid=p2057872.m2749.l2649).

## The PIO plug
It is virtually impossible to source the port as is. There is a page dedicated to [talk about replacing it](https://github.com/grumpycoders/pcsx-redux/wiki/PIO-port-replacement). Other alternatives might include vampirizing the plug from an older cheat cart, such as the [MP3Station](https://www.amazon.com/mentalKase%C2%AE-MP3Station-Player-Gameshark-Enhancer-PlayStation/dp/B0147WIIKA/ref=cm_cr_arp_d_product_top?ie=UTF8). Also, the last known active manufacturer for PlayStation carts is [cybdyn](https://cybdyn-systems.com.au/) with their [PSIO](https://ps-io.com/) cart. They might be keen on parting with a few pieces if asked nicely.

# JLCPCB aftercare
When building a [PIO Dev Board](https://github.com/grumpycoders/pcsx-redux/wiki/PIODev-Board), while ordering on jlcpcb, the top layer will not be populated. Here are instructions to populate it.

There are 14 bypass capacitors to install. All of them are 603 capacitors, and you can use any generic 25V or 50V 0.1uF capacitor for them. They are all marked with "BP" or "BYPASS".

Overall view of the top layer of the PCB:

[[images/PIO-Dev/overall.png]]

The 12Mhz oscillator and its bypass capacitor go here. This also the location of the two pcb jumpers:

[[images/PIO-Dev/clock.png]]

There are 12 bypass capacitor right on top of the FT2232H. There also 3 ferrite beads, marked with "FB", and 2 ESD diodes, placed vertically on this picture. Note that the silkscreen is indicating polarity for the ESD diodes, but these components aren't actually polarized. This is to help with installing the diodes, to indicate the left/right positioning. And finally, there is one 4.7uF tentalum polarized capacitor for the FT2232H's built in vcore regulator.

[[images/PIO-Dev/ft2232h-top.png]]

Here is the location for the 5v regulator, with its 10uF input tentalum polarized capacitor, and its 22uF output tentalum polarized capacitor. It has one bypass capacitor on the input side.

[[images/PIO-Dev/regulator.png]]

And near the PIO plug, there is a SOD-123 schottky diode and a 10uF tentalum polarized capacitor on the 3.3v power line. The diode is polarized the same way as the capacitor.

[[images/PIO-Dev/power-in.png]]

Overall view of the bottom side of the PCB:
[[images/PIO-Dev/overall-back.png]]

Hopefully, the bottom side would've been populated. If missing, here is where to solder the memory chips:
[[images/PIO-Dev/memories.png]]

Also, the CPLD's dip switches will most likely not have been soldered, and go here:
[[images/PIO-Dev/dip-switches.png]]