# CPU Board
## U65
### LVT16244 - 3.3v 16-bits buffers/drivers with 3-state outputs
[Download datasheet](datasheets/sn54lvth16244a.pdf) - [Online datasheet](http://www.ti.com/lit/ds/symlink/sn54lvth16244a.pdf)

Note that the datasheet is about the H variant of the chip, which has a Bus Hold mechanism. This isn't the case on the original chip. See the [LVT-to-LVTH Conversion](https://www.ti.com/lit/an/scea010/scea010.pdf) document for more details.

# PIO Board
## U732
### LVT16245 - 3.3-V 16-bus bus transceivers with 3-state outputs
[Download datasheet](datasheets/sn54lvth16245a.pdf) - [Online datasheet](http://www.ti.com/lit/ds/symlink/sn54lvth16245a.pdf)

Note that the datasheet is about the H variant of the chip, which has a Bus Hold mechanism. This isn't the case on the original chip. See the [LVT-to-LVTH Conversion](https://www.ti.com/lit/an/scea010/scea010.pdf) document for more details.

This chip is responsible for gating the following components on the PIO board:
- The BIOS
  - Note that 15 out of the 16 data lines are connected to the bios, and IO15/A-1 of the bios is used as an address line, as !BYTE is always asserted low, which feels like a waste of routing.
- The U730 PLA
  - Only the first 8 bits are connected.
- The CDRom controller
  - Only the first 8 bits are connected.
- The ISA FIFOs

## U737
### LVT16244 - 3.3v 16-bits buffers/drivers with 3-state outputs
[Download datasheet](datasheets/sn54lvth16244a.pdf) - [Online datasheet](http://www.ti.com/lit/ds/symlink/sn54lvth16244a.pdf)

Note that the datasheet is about the H variant of the chip, which has a Bus Hold mechanism. This isn't the case on the original chip. See the [LVT-to-LVTH Conversion](https://www.ti.com/lit/an/scea010/scea010.pdf) document for more details.
