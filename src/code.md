# Driving servos from code

## Rust

[osc-client](https://github.com/OpenServoCore/osc-client) is the Rust library that osc-bus and osc-ident are built on. It opens a session to the adapter and gives typed calls for the bus instructions, discovery, ids, bus rates, saving and firmware updates.

```toml
[dependencies]
osc-client = { git = "https://github.com/OpenServoCore/osc-client", branch = "main" }
```

- `osc_client::Client` is the async client. `osc_client::blocking::Client` wraps it for synchronous programs.
- Calls read and write the control table by address. For register names, a program passes the JSON text of a descriptor file to `osc_client::descriptor::Descriptor::parse`.
- The `fake-adapter` feature runs the real adapter code and servo firmware in a simulation, so a program and its tests run with no hardware. It needs nightly Rust.
- osc-bus is a full example of how to use the library.

The [osc-client README](https://github.com/OpenServoCore/osc-client/blob/main/README.md) has a first program, the feature flags and the error types. `cargo doc --open` in the repository shows the API.

## In the browser

[osc-client-web](https://github.com/OpenServoCore/osc-client-web) is osc-client in the browser over WebUSB. It builds the npm package `@openservocore/client` with wasm-pack. [osc-ident-web](https://github.com/OpenServoCore/osc-ident-web) builds the identification run as the npm package `@openservocore/client-ident` in the same way. osc-web is built on both.

> [!NOTE]
> The npm packages are not published yet. They are built from the repositories with wasm-pack.

## Other languages

A program in another language talks to the adapter over USB and needs three documents:

- The [OSC adapter protocol specification](https://github.com/OpenServoCore/osc-adapter-protocol/blob/main/docs/specification.md): sessions and records between the host and the adapter.
- The [OSC protocol specification](https://github.com/OpenServoCore/osc-protocol/blob/main/docs/specification.md): the frames, the instructions and the management plane.
- The [descriptors](https://github.com/OpenServoCore/osc-servo-abi/blob/main/docs/descriptors.md): a JSON file per table layout, with the address, width and rules of every register.
