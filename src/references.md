# Reference links

## Specifications

- [OSC protocol specification](https://github.com/OpenServoCore/osc-protocol/blob/main/docs/specification.md): the frames, the instructions, the management plane and the timing rules of the bus.
- [OSC adapter protocol](https://github.com/OpenServoCore/osc-adapter-protocol/blob/main/docs/specification.md): how a host talks to the adapter over USB.
- [The control table](https://github.com/OpenServoCore/osc-servo-abi/blob/main/docs/table.md): the regions, the layout versions and the units.
- [Descriptors](https://github.com/OpenServoCore/osc-servo-abi/blob/main/docs/descriptors.md): the JSON files that name the registers.
- [Device facts](https://github.com/OpenServoCore/osc-servo-abi/blob/main/docs/device.md): what the servo states where the specification leaves the choice to the device.

## Boards

- [OSC Dev V006 board reference](https://github.com/OpenServoCore/osc-dev-v006/blob/main/docs/board-reference.md): pinout, connectors, jumpers, LEDs, probe pads and the first boot.
- [OSC Dev V006 fabrication](https://github.com/OpenServoCore/osc-dev-v006/blob/main/docs/fabrication.md): the JLCPCB order and the checks on a first board.
- [OSC Dev V006 sense chain](https://github.com/OpenServoCore/osc-dev-v006/blob/main/docs/sense-chain.md): the design of the current, voltage, position and temperature sensing.
- [OSC SG90 V006 board reference](https://github.com/OpenServoCore/osc-sg90-v006/blob/main/docs/board-reference.md): the swap board's parts, pinout and fit in the case.

## Firmware

- [Control theory](https://github.com/OpenServoCore/osc-servo-core/blob/main/docs/control-theory.md): the control path, the estimators and the limits.
- [Servo kernel](https://github.com/OpenServoCore/osc-servo-core/blob/main/docs/osc-servo-kernel.md): the tick, the interrupt priorities and the cycle budget.
- [Servo transport](https://github.com/OpenServoCore/osc-servo-drivers/blob/main/docs/osc-servo-transport.md): the servo's side of the bus.
- [Driver pattern](https://github.com/OpenServoCore/osc-servo-drivers/blob/main/docs/driver-pattern.md): the layers of a chip crate and the board config.
- [V006 performance](https://github.com/OpenServoCore/osc-servo-ch32/blob/main/docs/v006-performance.md): the performance rules for the servo firmware on the CH32V006, and how to measure a change.
- [Testing](https://github.com/OpenServoCore/osc-integration/blob/main/docs/testing.md): the unit tests, the simulation and the bench tests.
- [tinyboot handbook](https://openservocore.github.io/tinyboot/): the bootloader's guide, CLI and porting notes.

## Tools

- [osc-bus](https://github.com/OpenServoCore/osc-bus/blob/main/README.md), [osc-ident](https://github.com/OpenServoCore/osc-ident/blob/main/README.md), [osc-web](https://github.com/OpenServoCore/osc-web/blob/main/README.md), [osc-client](https://github.com/OpenServoCore/osc-client/blob/main/README.md) and [osc-bench](https://github.com/OpenServoCore/osc-bench/blob/main/README.md).
- [Adapter board README](https://github.com/OpenServoCore/osc-adapter-ch32/blob/main/boards/osc-adapter-wchlinke/README.md): flashing the WCH-LinkE, the bus wiring and recovery.
- [How the repositories fit together](https://github.com/OpenServoCore/.github/blob/main/docs/repositories.md): the path from a host program to a servo, and the dependencies between the crates.

## Inspiration

OpenServoCore grew from two earlier open projects.

- [ServoProject](https://github.com/adamb314/ServoProject) by Adam Bäckström gets better control out of a hobby servo with a second encoder, a Kalman filter and system identification. The control design of OpenServoCore builds on it.
- The [Smarter Micro Servo (SMS) Mod](https://hackaday.io/project/176678-smarter-micro-servo-sms-mod) by pat92fr ([source](https://github.com/pat92fr/SMSMod)) puts a controller board inside an MG90S, on a serial bus. The current sensing of OpenServoCore and its ADC sampling timed by center-aligned PWM come from it.
