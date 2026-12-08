# Testing a change

OpenServoCore has tests at five levels, in several repositories. The lower four run on a desktop computer with no hardware. Only the bench needs an adapter, a dev board and a servo. On each pull request, CI runs every level except the bench in the repository of that level.

## The levels

| Level | Repository | Runs against | Command |
|---|---|---|---|
| Unit tests | each crate | the crate alone | `cargo test` |
| The simulation | [osc-integration](https://github.com/OpenServoCore/osc-integration) | a simulated bus and simulated motors | `cargo test` |
| The full stack | [osc-client](https://github.com/OpenServoCore/osc-client) | the simulation, through the fake adapter | `cargo test --no-default-features --features fake-adapter` |
| The web app | [osc-web](https://github.com/OpenServoCore/osc-web) | a simulated fleet in the browser | `npm test`, `npm run test:e2e` |
| The bench | [osc-bench](https://github.com/OpenServoCore/osc-bench) | a real adapter, dev board and servo | `cargo +nightly test --test hardware -- --test-threads=1` |

**Unit tests** check each piece alone. The pieces are the codecs, the CRC vectors, the control table rules and the driver internals. The chip crate osc-servo-ch32 runs its unit tests with `cargo test --features ch32v006x8x6 --lib`, and osc-bench runs them with `cargo test --lib`. A pass says nothing about how the pieces work together.

**The simulation** runs the real code of several crates together in one process. These are the bus driver of osc-servo-drivers, the kernel of osc-servo-core, and the bus engine and protocol server of the adapter (osc-bus-controller, osc-adapter-core). A discrete-event model of the wire runs this code at 0.5, 1, 2 and 3 Mbit/s. The model is built from measurements of the chip's bus peripherals. The crate builds on nightly Rust, and its `rust-toolchain.toml` selects that toolchain. CI also makes two runs with a feature that their tests need:

```sh
cargo test --features loop-margin --test loop_margin
cargo test --features instrument --test adapter_protocol
```

The tests of the simulation are in two groups.

- *The bus and system tests* cover the protocol, group reads and writes, framing faults, the hot loop, telemetry bursts, rescue, clock trim, saving, the bootloader exchange and the adapter protocol. The simulated servo is the osc-dev-v006 Rev. 2A board, and its board config gives the starting values. The interrupt handlers of the simulated servo take no CPU time, except in the timing tests. The timing tests charge every cost at its maximum from the budget table `osc_servo_core::budget`. This table holds the costs of the CH32V006 on the dev board. A pass proves that the parts work together at every bus rate. It also proves that the timing fits, as long as the chip stays inside the table. It does not prove interrupt latency, real turnaround times or clock drift.
- *The control tests* run the kernel against simulated motors. They cover position holds, the torque limit, stalls and yields, the current reading, the loop margins and a scorecard of moves. The motors model the MG90S class on the current sense chain of the dev board. Several tests use the constants identified on one MG90S. A pass proves the control on that model. The numbers in these tests are for that one servo.

The `kernel_trace` test compares the output of the kernel on every tick with a recorded trace. Any change to what the kernel computes makes the test fail, even an intended one. The [osc-integration README](https://github.com/OpenServoCore/osc-integration#using-the-tests) says when to record the trace again, and [Testing](https://github.com/OpenServoCore/osc-integration/blob/main/docs/testing.md) describes each group of tests in detail.

**The full stack** runs the client library through the protocol server and bus engine of the adapter to the simulated servos, in simulated time. These tests are in osc-client, because osc-client takes the fake adapter from osc-integration. They prove the requests, resends, discovery, id and rate changes, saving and firmware update path of the client from end to end. They do not use USB. osc-bus and osc-ident also run tests over the same fake adapter.

**The web app** runs its unit tests. It also runs its browser tests in Chromium against the dev server. The browser tests drive a simulated fleet that runs in the page. The fleet is built from the fake adapter of osc-client. These tests prove the pages and do not prove WebUSB. The [osc-web README](https://github.com/OpenServoCore/osc-web#readme) lists the toolchain and the sibling checkouts that the tests need.

**The bench** needs the rig that [The bench](developing.md#the-bench) describes. The servo image is built as in [Building images](developing.md#building-images) and flashed as in [Flash the firmware](first-servo/flash.md). The `hardware` suite checks every bus instruction, group reads, discovery, rescue, clock trim, turnaround and the hot loop at all four bus rates. It uses the capture of every edge on the wire that the adapter makes. The `usb_session` suite checks the USB sessions of the adapter:

```sh
cargo +nightly test --test usb_session -- --test-threads=1
```

Tests marked ignored run with `--ignored`. They need more of the rig. The `budgets` test checks that the chip stays inside the budget table that the simulation charges. It needs the extra hardware that [The bench](developing.md#the-bench) lists. Two tests move the motor. The `drive` test gives one open-loop pulse to check the drive direction. The `budgets` test holds, steps and sweeps the motor. The other tests do not turn the torque on. The bench does not check the control loops.

The `hardware` suite runs [FACTORY](using/saving.md) on the servo. FACTORY erases everything that was saved. The suite puts the id and the bus rate back and saves them. However, the saved calibration and constants of the servo are lost, and the servo needs [identifying](first-servo/identify.md) again. CI runs only the unit tests of osc-bench, so the hardware suites run only on a rig.

## Which tests depend on what

| Level | Chip | Board | Servo type |
|---|---|---|---|
| Unit tests | the chip crate's tests | no | a few kernel tests use one servo's constants |
| Simulation, bus and system | CH32V006: the wire model and the timing tests | osc-dev-v006 Rev. 2A | no |
| Simulation, control | no | osc-dev-v006 sense chain | MG90S class |
| Full stack and web app | no | the dev board's data as seed | no |
| Bench | CH32V006 | osc-dev-v006 | no, but two tests need a motor that moves |

The simulated servo is always the Rev. 2A. The `board_files` test checks the config of a new board only against the control table's rules.

## What to run for a change

osc-integration and osc-client take the other OpenServoCore crates from their `main` branches. `Cargo.lock` pins the revisions after the first build. `cargo update` moves them to the newest commits. To run the tests against a change that is not on `main` yet, point Cargo at the local checkout. Do this in the `Cargo.toml` of each repository whose tests run:

```toml
[patch."https://github.com/OpenServoCore/osc-servo-core"]
osc-servo-core = { path = "../osc-servo-core" }
```

- **The servo firmware core** (osc-servo-core): its unit tests, osc-integration with its two feature runs, and the full stack of osc-client. For a change to the bus code or to the work of a kernel tick, also the bench.
- **A chip driver**: the unit tests of the crate. For the bus driver in osc-servo-drivers, also osc-integration. Then the bench, because the simulation does not run the chip crate osc-servo-ch32.
- **The adapter**: for osc-adapter-core and osc-bus-controller, their unit tests, osc-integration and the full stack of osc-client. For the adapter firmware osc-adapter-ch32, the bench suites `usb_session` and `hardware`.
- **The client or a tool**: the unit tests and the full stack of osc-client, and the tests of each tool that uses it (osc-bus, osc-ident, osc-bench). Also the osc-web tests, if the change reaches osc-client-web.
- **The web app**: `npm test` and `npm run test:e2e` in osc-web.
- **A shared crate** (osc-protocol, osc-servo-abi, control-table): its unit tests, then the levels for the servo firmware core.
- **A board config**: osc-integration. Its `board_files` test reads every board config of osc-servo-firmware through the `osc-board-config` crate. To test a board config that is not on `main`, add a `[patch]` for osc-servo-firmware.
