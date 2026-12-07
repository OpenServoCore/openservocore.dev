# Turn a WCH-LinkE into the adapter

The adapter connects the servo bus to a computer over USB. It runs the bus controller. The bus controller sends every frame, keeps every timing rule of the bus protocol and collects the replies. Thus a program on the computer never times anything on the wire. The adapter is a stock WCH-LinkE with the [osc-adapter-ch32](https://github.com/OpenServoCore/osc-adapter-ch32) firmware.

[wlink-iap](https://github.com/cjacker/wlink-iap) flashes the adapter firmware through WCH's own loader. The loader stays in place. Thus the same WCH-LinkE switches between the stock probe and the adapter over USB, in both directions. A second probe is not necessary. [Back to the stock probe](#back-to-the-stock-probe) gives the steps for the way back.

> [!NOTE]
> The adapter firmware has no release yet. It is built from source.

## Build the adapter image

The image needs the nightly toolchain that its `rust-toolchain.toml` names, with the RISC-V target and `llvm-tools`:

```sh
git clone https://github.com/OpenServoCore/osc-adapter-ch32
cd osc-adapter-ch32
rustup target add --toolchain nightly-2026-11-19 riscv32imc-unknown-none-elf
rustup component add --toolchain nightly-2026-11-19 llvm-tools
cargo image
llvm-objcopy -O binary \
    target/riscv32imc-unknown-none-elf/release/osc-adapter-wchlinke \
    osc-adapter.bin
```

## Flash it

The flash tool is [wlink-iap](https://github.com/cjacker/wlink-iap). Its README gives the steps to build and install it.

```sh
wlink-iap -i                  # stock probe -> the WCH loader
wlink-iap -f osc-adapter.bin  # flash the adapter
```

After the flash the WCH-LinkE comes up as the adapter (USB `1209:0001`). The tools and the adapter firmware must speak the same adapter protocol version. [Troubleshooting](../troubleshooting.md) says what to do when the versions differ.

## Wire the bus

- Tie the header's TX (PB10) and RX (PB11) pins together. That node is `DATA`.
- Put a 680 ohm pull-up from `DATA` to the header's 3V3 pin. The bus pull-up is always at the adapter end.
- Connect `DATA` and `GND` to the servo board's bus connector (J501, J502 or J503, pin order `G` / `V` / `D`).

While a separately powered servo is on the bus, keep the adapter's 3V3 on. With the rail off, the pull-up becomes a pull-down, and the servo takes the low line as a rescue pulse.

## Back to the stock probe

wlink and WCH's own tools need the stock probe firmware. The same WCH-LinkE takes it back over USB.

1. Get the stock firmware image, `FIRMWARE_CH32V305.bin`. It is in the install directory of WCH's [WCH-LinkUtility](https://www.wch.cn/downloads/WCH-LinkUtility_ZIP.html). The [wlink-iap repository](https://github.com/cjacker/wlink-iap/tree/main/firmwares) holds older versions of it.
2. Put the adapter into the WCH loader and flash the stock firmware:

```sh
osc-bus bootloader                  # adapter -> the WCH loader
wlink-iap -f FIRMWARE_CH32V305.bin  # flash the stock probe
```

The WCH-LinkE comes up as the stock probe (USB `1a86:8010`), and `wlink list` shows it. The stock firmware starts with the 5 V output off. `wlink set-power enable5v` turns it on.

The [adapter board README](https://github.com/OpenServoCore/osc-adapter-ch32/blob/main/boards/osc-adapter-wchlinke/README.md) has the tools, the recovery steps and the diagnostics.
