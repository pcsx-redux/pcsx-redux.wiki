# Background
In order to have more power over the behavior of the console, some changes are sometimes necessary. The currently most popular change that involves the PIO port is the installation of a [Switch Board](https://ps-io.com/switch_board/) for the [PSIO](https://ps-io.com/about/) cart. We are also proposing a second modification that also involves the PIO port.

# PSIO & Switch Board
The PSIO cart is emulating the CD-Rom controller of the PlayStation. Thus it requires two signals from the motherboard: `!CS5` and `!IN2`. These are the Chip Select and Interrupt lines of the CD-Rom controller respectively. Since the CD-Rom controller is connected on the same bus, no other signal are required to be redirected.

The idea behind cybdyn's Switch Board is that it acts as a physical dual pole double throw ([http://www.learningaboutelectronics.com/Articles/Double-pole-double-throw-switch-DPDT](DPDT)) switch. When the PSIO cart isn't plugged in, or when the PSIO is disabled, the "EN" signal of the Switch Board is asserted low using a pull down resistor. In this mode, the `!CS5` and `!IN2` signals from the CD-Rom controller are connected to the PSX CPU. When the "EN" signal is asserted high, then the PSX CPU `!CS5` and `!IN2` are connected to the PIO's pins 65 and 31 respectively.

The Switch Board schematics are fairly straightfoward to understand:

[[https://ps-io.com/wp-content/uploads/SCHEME.png]]

Thus, the [PIO Breakout board](https://github.com/grumpycoders/pcsx-redux/wiki/PIO-Breakout) indicates pins 31 and 65 as `!CS5` and `!IN2` respectively.

# PIODev board & Switch Board
In order to replace the BIOS of the machine from the PIO port, a similar modification is required.