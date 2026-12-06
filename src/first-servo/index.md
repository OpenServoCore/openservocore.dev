# The first servo

This chapter takes one servo from parts to its first move. The path uses the [osc-dev-v006](https://github.com/OpenServoCore/osc-dev-v006) development board, a metal-gear hobby servo such as an MG90 and one WCH-LinkE. The same WCH-LinkE does two jobs. It flashes the board as a stock debug probe, and then it becomes the USB adapter of the bus.

1. [Parts and tools](what-you-need.md)
2. [Get the board](board.md): order the dev board from JLCPCB, solder its pin headers and leave one solder jumper for later.
3. [Open the servo and connect it](connect.md): take out the servo's own board and wire its motor and potentiometer to the dev board.
4. [Flash the firmware](flash.md): write the bootloader and the servo image with the WCH-LinkE.
5. [Turn a WCH-LinkE into the adapter](adapter.md): flash the adapter firmware and wire the bus.
6. [Find the servo](find.md): list the servos on the bus with the osc-bus command line tool or the osc-web browser GUI.
7. [Identify the servo](identify.md): measure the servo with the osc-ident identification tool, and install the constants that its position, speed and current control need.
8. [Move it](move.md): drive the servo from the command line with osc-bus.

Each step links to the repository that holds its full instructions.
