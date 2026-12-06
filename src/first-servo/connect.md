# Open the servo and connect it

The dev board uses the motor, the gears and the potentiometer of a hobby servo. The servo's own controller board comes out.

1. Open the servo case.
2. Unsolder the factory controller board from the motor and the potentiometer.
3. Connect the motor to J301 on the dev board.
4. Connect the potentiometer to J401: `+3V3`, `GND` and `POS1`, with the wiper on `POS1`.

The other position inputs on J401, J402 and the Qwiic connector J202 are for other sensors. [Adapting OpenServoCore](../making-it-yours.md) covers them.

The battery input J101 takes a 1S or 2S LiPo only (3.0 to 8.4 V). The motor driver limits the motor rail to 11 V, so the board does not support 3S. The board also runs from the 5 V of a WCH-LinkE on J201, and the two sources can be connected together.

The [board reference](https://github.com/OpenServoCore/osc-dev-v006/blob/main/docs/board-reference.md) has every connector and jumper.
