# Find the servo

With the servo board powered and the adapter on a USB port, the computer can find the servo.

## osc-bus

[osc-bus](https://github.com/OpenServoCore/osc-bus) is the command line tool for the bus. Install it from git:

```sh
cargo install --git https://github.com/OpenServoCore/osc-bus
```

Then list the servos and look at one:

```sh
osc-bus discover          # every servo on the bus, with its id and UID
osc-bus --id 1 status     # identity, health and stored state of servo 1
osc-bus --id 1 dump       # the whole control table, one decoded line per register
```

A new servo answers at id 1 and 1 Mbit/s. These are the defaults in the board config. `discover` tries every bus rate, so the host does not need to know the rate. `osc-bus --help` lists every command, and `osc-bus <command> --help` describes one.

## osc-web

[osc-web](https://github.com/OpenServoCore/osc-web) is a browser GUI for the same jobs. It talks to the adapter over WebUSB, so it runs in a Chromium-based browser only. It discovers the servos on the bus and reads and writes their control tables.

> [!NOTE]
> The hosted osc-web at app.openservocore.dev is not live yet. Until it is, osc-web runs locally from its repository, as its README describes.

osc-web can also run with a simulated fleet of servos and no adapter. Its README explains how.
