# Get the board

The [osc-dev-v006](https://github.com/OpenServoCore/osc-dev-v006) dev board is a 50 x 40 mm board built around the CH32V006, a 48 MHz RISC-V microcontroller. It sits outside the servo. It drives the servo's motor through an H-bridge and measures the motor current in both directions, both motor terminal voltages, the supply voltage, the position and the temperature.

1. Open `hardware/osc-dev-v006.kicad_pro` in KiCad 10.
2. Order the board from JLCPCB with these options: 4 layers, 1.6 mm, the default stackup, HASL or ENIG, and Economic assembly on the top side. Do not select OSP, because OSP forces Standard assembly. JLCPCB fits the SMD parts and the three JST connectors.
3. Solder the 2.54 mm pin headers by hand.
4. Leave the solder jumper JP201 open. The last step of [Flash the firmware](flash.md) closes it.

[Fabricating the OSC Dev V006](https://github.com/OpenServoCore/osc-dev-v006/blob/main/docs/fabrication.md) has the full order options and the checks on a first board. The [board reference](https://github.com/OpenServoCore/osc-dev-v006/blob/main/docs/board-reference.md) has the pinout, the connectors, the jumpers and the LEDs.

> [!NOTE]
> The repository holds the Rev. 3A design. The servo firmware is built for each board revision from that revision's board config. The first firmware release targets Rev. 3A. Rev. 3A moves four ADC inputs to other pins and changes the current-sense gain. Thus an image built for another revision does not match a Rev. 3A board. The [hardware changelog](https://github.com/OpenServoCore/osc-dev-v006/blob/main/hardware/CHANGELOG.md) gives the state of each revision.
