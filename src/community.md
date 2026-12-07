# Community

## Discussions

Questions, ideas and builds go to [Discussions](https://github.com/orgs/OpenServoCore/discussions). The [control theory](https://github.com/OpenServoCore/osc-servo-core/blob/main/docs/control-theory.md) document asks for review of the control design there.

## Contributing

- Bug reports and pull requests go to the repository they concern.
- Each repository's README has a Contributing section. It lists the checks that CI runs on a pull request, so a contributor can run them locally first.
- Where a README states style rules, such as docs in the third person and the present tense, or commit subjects of the form `area: lowercase imperative`, a pull request follows them.

## AI use

Most of the code and most of the documentation in OpenServoCore are written with AI assistance. AI is a force multiplier, and it has sped up the project tremendously.

Every change passes the same checks, whatever tool wrote it. The maintainer reviews every change before it is merged. CI builds and tests every crate. A discrete-event simulation runs the production crates, and it found more than a dozen real bugs before they reached silicon. The turnaround times in the [servo transport](https://github.com/OpenServoCore/osc-servo-drivers/blob/main/docs/osc-servo-transport.md) document were measured on the bench.

As a result of that speed, some code and some docs still have sharp edges in readability. The maintainer plans to improve them over time. The priority is to get OpenServoCore into the hands of users, so that they can use the new capabilities of their servos.

Pull requests that make any part of the code or the docs easier to read and understand are very welcome, written by hand or with AI.

## The repositories

OpenServoCore is split into one repository per board, per crate and per tool.

**Boards** (KiCad)

- [osc-dev-v006](https://github.com/OpenServoCore/osc-dev-v006): the CH32V006 development board.
- [osc-sg90-v006](https://github.com/OpenServoCore/osc-sg90-v006): the swap board that fits inside an SG90 or MG90.
- [osc-dev-m007](https://github.com/OpenServoCore/osc-dev-m007): a CH32M007 development board, with no OpenServoCore firmware.

**Servo firmware**

- [osc-servo-firmware](https://github.com/OpenServoCore/osc-servo-firmware): the board configs, and the servo image and the bootloader built for each board revision.
- [osc-servo-core](https://github.com/OpenServoCore/osc-servo-core): the chip-independent kernel, with the control loops, estimators, protections and bus services.
- [osc-servo-drivers](https://github.com/OpenServoCore/osc-servo-drivers): the chip-independent bus, telemetry and LED drivers.
- [osc-servo-ch32](https://github.com/OpenServoCore/osc-servo-ch32): the CH32V006 chip layer.
- [osc-board-spec](https://github.com/OpenServoCore/osc-board-spec): reads and checks a board config for the firmware build.
- [osc-integration](https://github.com/OpenServoCore/osc-integration): the simulation and the integration tests.

**Bus controller and USB adapter**

- [osc-bus-controller](https://github.com/OpenServoCore/osc-bus-controller): the bus controller. It runs the wire and keeps the protocol timing. The adapter or a robot's own controller runs it.
- [osc-adapter-protocol](https://github.com/OpenServoCore/osc-adapter-protocol): the records of the OSC adapter protocol that a client exchanges with the adapter, and their specification.
- [osc-adapter-core](https://github.com/OpenServoCore/osc-adapter-core): the chip-independent part of the adapter.
- [osc-adapter-ch32](https://github.com/OpenServoCore/osc-adapter-ch32): the adapter firmware for a WCH-LinkE.

**Host tools**

- [osc-bus](https://github.com/OpenServoCore/osc-bus): the command line tool for discovery, ids, rates, registers and firmware updates.
- [osc-web](https://github.com/OpenServoCore/osc-web): the browser GUI.
- [osc-client](https://github.com/OpenServoCore/osc-client): the Rust library for host programs.
- [osc-client-web](https://github.com/OpenServoCore/osc-client-web): osc-client in the browser over WebUSB.
- [osc-ident](https://github.com/OpenServoCore/osc-ident): identification, calibration and tuning.
- [osc-ident-web](https://github.com/OpenServoCore/osc-ident-web): the identification run in the browser.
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

tinymem, dma-buffers, control-table, osc-protocol and the tinyboot crates are on crates.io. The other crates are used as git dependencies. [How the repositories fit together](https://github.com/OpenServoCore/.github/blob/main/docs/repositories.md) shows the dependencies between them.

## License

The firmware, libraries and tools are licensed under the Apache License 2.0 or the MIT license, at the user's option. The board designs are licensed under the CERN Open Hardware Licence Version 2 - Permissive. Each repository holds its license files.
