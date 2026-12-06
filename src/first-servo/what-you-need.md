# Parts and tools

## Hardware

- An osc-dev-v006 board. [Get the board](board.md) describes the order.
- A hobby servo with metal gears, such as an MG90, to take apart. The firmware also runs a plastic-gear servo such as an SG90, but osc-ident cannot identify one yet.
- A WCH-LinkE. It flashes the servo board first, and then becomes the USB adapter of the bus. It can switch back to a stock probe at any time.
- A 680 ohm resistor for the bus pull-up, and wires with 2.54 mm and JST-PH connectors.
- A power source: a 1S or 2S LiPo battery, or the 5 V of the WCH-LinkE.
- A soldering iron for the pin headers and one solder jumper.

## Software

- Rust, installed with [rustup](https://rustup.rs). The servo firmware, the adapter firmware and osc-ident need nightly Rust. osc-bus builds on stable Rust.
- [wlink](https://github.com/ch32-rs/wlink), to flash the servo board over the WCH-LinkE. Install it with `cargo install --git https://github.com/ch32-rs/wlink`.
- [wlink-iap](https://github.com/cjacker/wlink-iap), to switch the WCH-LinkE between the stock probe and the adapter.
- [KiCad 10](https://www.kicad.org), to open the board design and make the order files.
- A Chromium-based browser (Chrome, Edge, Brave or Arc), for osc-web only.

> [!NOTE]
> The host tools are not on crates.io yet. They install from their git repositories, as each step shows.
