# Building a bus

Several servos share one bus. The bus has three wires (ground, power and data), the same pin count as a hobby servo cable. It chains from servo to servo.

## Wiring

- The dev board has three bus connectors on the same nets: J501 (pin header) and J502 and J503 (JST-PH 3P). The pin order is `G` / `V` / `D`, with `V` in the middle, so a reversed plug swaps only data and ground. One connector takes the cable in and another takes it on to the next servo.
- The swap board takes the servo's own three-wire cable, which chains the same way.
- `DATA` is one wire for both directions. Every servo only pulls it low. The pull-up that holds it high is at the adapter end, 680 ohm to the adapter's 3V3, and there is one pull-up per bus.
- The pull-up and the capacitance of the wiring set the highest rate the bus carries. A long or heavily loaded bus may need a lower rate.

## Power

- On the dev board, `V+` is the board's supply, with no protection. A board that powers the bus puts its full input voltage on every board down the chain, up to 8.4 V from a 2S battery. Everything on the bus must take that voltage.
- The dev board takes a 1S or 2S LiPo on J101. Its motor driver limits the motor rail to 11 V, so the dev board does not support 3S. The swap board takes 2S Li-ion, up to 8.4 V, over its cable.
- The adapter shares only `DATA` and ground with the bus. `osc-bus rails` reads the state of the adapter's own 3V3 and 5V outputs, and `osc-bus 3v3 on|off` and `osc-bus 5v on|off` switch them.
- While servos on the bus have power, keep the adapter's 3V3 on. With 3V3 off, the pull-up holds the line low, and every servo takes that as a rescue pulse.

## Setting up the servos

1. Connect new servos one at a time, or all at once. `osc-bus discover` lists them by UID either way.
2. Give each servo its own id with `osc-bus assign <uid> <id>`, and save it. [Ids and bus rates](using/ids-and-rates.md) has the steps.
3. Move the whole bus to one rate with `osc-bus baud <rate> --ids <list>`, and save each servo.

## Moving several servos at once

A write with HOLD is staged in each servo and applies only at the next COMMIT, which every servo takes at the same instant. A group write sends the same data to several servos in one frame:

```sh
osc-bus gwrite <addr> <hex bytes> --ids 1,2,3 --hold
osc-bus commit
```

`osc-bus set <name> <value> --hold` stages one register by name in the same way.

The [OSC protocol specification](https://github.com/OpenServoCore/osc-protocol/blob/main/docs/specification.md) has the physical layer, the group instructions and the timing rules. The [protocol's hardware notes](https://github.com/OpenServoCore/osc-protocol/blob/main/docs/hardware.md) describe the wiring of a host and a servo.
