# Adapting OpenServoCore

## Sensors on the dev board

The dev board has inputs beyond the stock potentiometer:

- J401 takes an analog-output magnetic encoder in place of the potentiometer, or a dual-output (sin / cos) transducer on `POS1` and `POS2`.
- The Qwiic connector J202 takes an I2C magnetic encoder.
- J402 and the flex landing J404 take an IR quadrature encoder, sampled by the ADC.
- J403 takes an external thermistor, picked with the jumper JP401.

> [!NOTE]
> The firmware reads one position channel, which is the potentiometer. It does not read the encoder inputs yet. The [control theory](https://github.com/OpenServoCore/osc-servo-core/blob/main/docs/control-theory.md#sensor-options) document describes how better sensors fit into the design.

The [board reference](https://github.com/OpenServoCore/osc-dev-v006/blob/main/docs/board-reference.md) has every connector and jumper.

## Another servo model

The constants of a servo are in its control table, so another servo model needs no new firmware. It needs a servo profile of its own for osc-ident: the maker's data, the gear ratio, the travel, the motor and the winding's heat model. The [osc-ident README](https://github.com/OpenServoCore/osc-ident/blob/main/README.md#concepts) describes the profile and the tuning policy.

## A new board

A board repository, such as [osc-dev-v006](https://github.com/OpenServoCore/osc-dev-v006), holds the KiCad design in `hardware/`. The firmware of each board revision is built in [osc-servo-firmware](https://github.com/OpenServoCore/osc-servo-firmware) from one board config. That board config is the file `boards/<board>/<revision>.toml`. The board configs of osc-dev-v006 are the examples to start from.

- **The board config describes the board revision.** It holds the pins, the sense chain, the protection limits and the bus defaults, with the reason for each value as a comment. [osc-board-spec](https://github.com/OpenServoCore/osc-board-spec) reads it when the image builds, and a value that breaks a rule causes a compile error.
- **`[board] name` and `revision` key the bootloader.** The app and the bootloader both take the compatibility key `<name>/<revision>` from the board config. The bootloader refuses an app with another key.
- **The simulation reads the same files.** [osc-integration](https://github.com/OpenServoCore/osc-integration) seeds its simulated servos from the board configs of osc-servo-firmware, so it checks a new board config too.

The [driver pattern](https://github.com/OpenServoCore/osc-servo-drivers/blob/main/docs/driver-pattern.md#26-the-role--abstraction-grid-this-project) document describes every table of the board config, its units and its checks. The [osc-servo-firmware README](https://github.com/OpenServoCore/osc-servo-firmware#adding-a-board-revision) describes how to add a board revision.

The [osc-sg90-v006](https://github.com/OpenServoCore/osc-sg90-v006) swap board is a second board, 13 x 10 mm, that fits inside an SG90 or MG90 case in place of the factory board. It has the same chip, motor driver and sense chain as the dev board, on other pins.

> [!NOTE]
> osc-servo-firmware has a board config for Rev. 1A of the swap board. The board config has the swap board's own pin map.

## A new chip

The kernel and the drivers hold no chip code. A chip crate implements their traits over one family of microcontrollers and runs the kernel from the chip's interrupts. [osc-servo-ch32](https://github.com/OpenServoCore/osc-servo-ch32) is the chip crate for the CH32V006. It is the only chip crate so far, and it is the reference for a new one.

- The [driver pattern](https://github.com/OpenServoCore/osc-servo-drivers/blob/main/docs/driver-pattern.md) document describes the layers of a chip crate, the traits and the providers.
- The [osc-servo-core README](https://github.com/OpenServoCore/osc-servo-core/blob/main/README.md#concepts) lists the traits the kernel needs. The [osc-servo-drivers README](https://github.com/OpenServoCore/osc-servo-drivers/blob/main/README.md) lists the traits the bus driver needs.
- The bootloader has its own [porting guide](https://openservocore.github.io/tinyboot/porting.html).

[osc-dev-m007](https://github.com/OpenServoCore/osc-dev-m007) is a development board for the CH32M007, for brushed and BLDC motors. The CH32M007 is a chip with a built-in gate driver. The board has no OpenServoCore firmware.
