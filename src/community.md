# Community

## Discussions

Questions, ideas and builds go to [Discussions](https://github.com/orgs/OpenServoCore/discussions). The [control theory](https://github.com/OpenServoCore/osc-servo-core/blob/main/docs/control-theory.md) document asks for review of the control design there.

## Contributing

- Bug reports and pull requests go to the repository they concern.
- Each repository's README has a Contributing section. It lists the checks that CI runs on a pull request, so a contributor can run them locally first.
- Where a README states style rules, such as docs in the third person and the present tense, or commit subjects of the form `area: lowercase imperative`, a pull request follows them.

## The repositories

OpenServoCore is split into one repository per board, per crate and per tool.

**Boards** (KiCad)

- [osc-dev-v006](https://github.com/OpenServoCore/osc-dev-v006): the CH32V006 development board, with the servo firmware image and its bootloader.
- [osc-sg90-v006](https://github.com/OpenServoCore/osc-sg90-v006): the swap board that fits inside an SG90 or MG90.
- [osc-dev-m007](https://github.com/OpenServoCore/osc-dev-m007): a CH32M007 development board, with no OpenServoCore firmware.

**Servo firmware**

- [osc-servo-core](https://github.com/OpenServoCore/osc-servo-core): the chip-independent kernel, with the control loops, estimators, protections and bus services.
- [osc-servo-drivers](https://github.com/OpenServoCore/osc-servo-drivers): the chip-independent bus, telemetry and LED drivers.
- [osc-servo-ch32](https://github.com/OpenServoCore/osc-servo-ch32): the CH32V006 chip layer.
- [osc-board-spec](https://github.com/OpenServoCore/osc-board-spec): reads and checks a board's board config (`board.toml`) for the firmware build.
- [osc-integration](https://github.com/OpenServoCore/osc-integration): the simulation and the integration tests.

**USB adapter**

- [osc-host-ch32](https://github.com/OpenServoCore/osc-host-ch32): the adapter firmware for a WCH-LinkE, and the link crate a client uses.

**Host tools**

- [osc-bus](https://github.com/OpenServoCore/osc-bus): the command line tool for discovery, ids, rates, registers and firmware updates.
- [osc-web](https://github.com/OpenServoCore/osc-web): the browser GUI.
- [osc-client](https://github.com/OpenServoCore/osc-client): the Rust library for host programs, with WebUSB bindings.
- [osc-ident](https://github.com/OpenServoCore/osc-ident): identification, calibration and tuning.
- [osc-bench](https://github.com/OpenServoCore/osc-bench): hardware tests and wire measurement tools.

**Protocol and libraries**

- [osc-protocol](https://github.com/OpenServoCore/osc-protocol): the OSC bus protocol, its specification and its frame crate.
- [osc-servo-abi](https://github.com/OpenServoCore/osc-servo-abi): the servo's control table, bus rates and identity values, with the JSON descriptors.
- [control-table](https://github.com/OpenServoCore/control-table): a register table library built by derive macros.
- [dma-buffers](https://github.com/OpenServoCore/dma-buffers): ring and queue buffers for DMA transfers.
- [tinymem](https://github.com/OpenServoCore/tinymem): small `memcpy`, `memmove`, `memset` and `memcmp` routines.
- [tinyboot](https://github.com/OpenServoCore/tinyboot): the bootloader that updates the servo firmware over the bus.

**Research**

- [notebooks](https://github.com/OpenServoCore/notebooks): the measurements and experiments behind the firmware.

control-table and tinymem are on crates.io. The other crates are used as git dependencies. [How the repositories fit together](https://github.com/OpenServoCore/.github/blob/main/docs/repositories.md) shows the dependencies between them.

## License

The firmware, libraries and tools are licensed under the Apache License 2.0 or the MIT license, at the user's option. The board designs are licensed under the CERN Open Hardware Licence Version 2 - Permissive. Each repository holds its license files.
