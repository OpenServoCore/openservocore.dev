# Developing with the dev board

This chapter is for work on the servo firmware. It gives the path through the repositories, and each section links to the document with the details.

## Toolchain

- **Rust nightly with `rust-src`.** The firmware crates and osc-servo-firmware select it in their `rust-toolchain.toml`. The adapter firmware pins a dated nightly in its own. The protocol and table libraries (osc-protocol, osc-servo-abi, control-table), the bus controller and the adapter protocol crate (osc-adapter-protocol) build on stable Rust 1.92 or newer.
- **`llvm-tools`** (`rustup component add llvm-tools`), for the image script and for the adapter's `.bin`.
- **[wlink](https://github.com/ch32-rs/wlink)** for the WCH-LinkE: `cargo install --git https://github.com/ch32-rs/wlink`.
- **KiCad 10** for the boards.

## Board assembly and first boot

[Get the board](first-servo/board.md) and [Flash the firmware](first-servo/flash.md) cover the order, the hand soldering and the first boot with the JP201 jumper. The [board reference](https://github.com/OpenServoCore/osc-dev-v006/blob/main/docs/board-reference.md) has the probe pads and the LEDs, and [Fabricating the OSC Dev V006](https://github.com/OpenServoCore/osc-dev-v006/blob/main/docs/fabrication.md) the checks on a first board.

## Building images

[osc-servo-firmware](https://github.com/OpenServoCore/osc-servo-firmware) builds the app image and the bootloader image of each board revision from the revision's board config:

```sh
git clone https://github.com/OpenServoCore/osc-servo-firmware
cd osc-servo-firmware
cargo xtask build osc-dev-v006 3A
```

- `cargo xtask build` prints the path of each ELF file. `cargo xtask boards` lists the board revisions.
- `scripts/build-image.sh HEAD`, from the repository root, builds one commit from a clean export and writes the ELF, the `.bin` and a hash of each image. Images that are measured or released come from this script, because it builds from one fixed path and so gives the same layout every time.
- Feature flags of the app build the measurement images, such as the `bench` image with timing probes and the `experiment` image. `cargo xtask build` and the script have a flag for each.
- The firmware crates come from the `main` branches of their repositories, and `Cargo.lock` pins the revisions.

An image is built in layers: the board config, the chip crate [osc-servo-ch32](https://github.com/OpenServoCore/osc-servo-ch32), the drivers in [osc-servo-drivers](https://github.com/OpenServoCore/osc-servo-drivers) and the kernel in [osc-servo-core](https://github.com/OpenServoCore/osc-servo-core). [How the repositories fit together](https://github.com/OpenServoCore/.github/blob/main/docs/repositories.md) shows every layer and dependency.

## The simulation and the tests

Three kinds of tests cover the firmware:

- **Unit tests** run in each repository with `cargo test`, on a desktop computer.
- **The simulation.** [osc-integration](https://github.com/OpenServoCore/osc-integration) runs the real bus driver, the real kernel and the adapter's bus engine together on a discrete-event simulation of the bus. The simulation has simulated motors and runs at every bus rate. It needs no hardware:

  ```sh
  git clone https://github.com/OpenServoCore/osc-integration
  cd osc-integration
  cargo test
  ```

- **The bench** (next section).

The fake adapter of osc-client and the simulated fleet of osc-web use the same simulation. [Testing](https://github.com/OpenServoCore/osc-integration/blob/main/docs/testing.md) describes what each kind proves.

## The bench

[osc-bench](https://github.com/OpenServoCore/osc-bench) runs hardware tests against a real servo. The adapter captures the time of every edge on the bus, and the tests check what happened on the wire. A rig is an adapter on a USB port and one dev board on its bus, at id 1 and 1 Mbit/s:

```sh
cargo +nightly test --test hardware -- --test-threads=1
cargo +nightly run --release --bin tool-ping -- --id 1 --count 100
```

The `budgets` test also needs the `bench` image of the servo and a second WCH-LinkE as a debug probe on J201. The osc-bench README lists what each suite needs.

## Further reading

- [Servo kernel](https://github.com/OpenServoCore/osc-servo-core/blob/main/docs/osc-servo-kernel.md): the tick and its phases, the interrupt priorities and the cycle budget.
- [Control theory](https://github.com/OpenServoCore/osc-servo-core/blob/main/docs/control-theory.md): the control path from the sensors to the loops, the estimators and the limits.
- [Servo transport](https://github.com/OpenServoCore/osc-servo-drivers/blob/main/docs/osc-servo-transport.md): the servo's side of the bus.
- [V006 feature budget](https://github.com/OpenServoCore/osc-dev-v006/blob/main/docs/v006-feature-budget.md): what each firmware feature costs in flash, RAM, stack and CPU.
