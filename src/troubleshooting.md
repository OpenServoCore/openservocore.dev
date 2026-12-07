# Troubleshooting and FAQ

## Troubleshooting

**The dev board stays in reset after JP201 was closed.** The option byte was not set first. Open JP201 again and run `wlink unprotect`. Then close the jumper. See [Flash the firmware](first-servo/flash.md).

**`osc-bus discover` finds no servo.** Check the servo's power, the `DATA` and ground wires, the pull-up at the adapter and the adapter's 3V3 output (`osc-bus rails`). Then try `osc-bus rescue`. [A servo that stops answering](updates.md#a-servo-that-stops-answering) has the full list.

**Several new servos answer as id 1.** New servos all come up at id 1. Give each one its own id by its UID with `osc-bus assign <uid> <id>`. See [Ids and bus rates](using/ids-and-rates.md).

**Torque on in `Position`, `Velocity` or `Current` latches the `CONFIG` fault.** The servo has no current limit or speed ceiling yet, so it refuses the closed-loop modes. Run [osc-ident](first-servo/identify.md), or use `OpenLoop`.

**A save is refused.** Torque is on. Turn it off with `osc-bus --id <id> set torque_enable off` and save again.

**Changes are gone after a reboot.** They were not saved. See [Saved and volatile changes](using/saving.md).

**The servo stops driving and does not start again.** A fault latched: a stall, an overcurrent, the winding cutoff, a position error, a sensor jump or the bus dead-man. `osc-bus --id <id> status` names it. Turning torque off and on again clears it. An overtemperature fault clears only once the winding estimate is under the cutoff. See [Limits and protections](using/protections.md).

**`osc-bus flash` refuses the image.** The bootloader accepts only an image built for its own board revision. It checks the compatibility key. That key is `<name>/<revision>` from the `[board]` table of the board config.

**The adapter disappears from USB and comes back.** The adapter resets itself when its main loop hangs or an exception occurs. Its INFO record carries the cause of the last reset.

**A tool stops when it connects, with `the adapter speaks adapter protocol version N, this client speaks version 1: update the adapter's firmware`.** The tools and the adapter firmware must speak the same adapter protocol version. N is the version that the adapter firmware speaks. `osc-bus bootloader` puts an adapter of any protocol version into the WCH loader. Then flash the current adapter image with `wlink-iap -f`, as in [Turn a WCH-LinkE into the adapter](first-servo/adapter.md).

**A tool finds no OSC adapter, although the WCH-LinkE is plugged in.** The message `no OSC adapter on the bus: 1209:0001 has no interface of class ff/4f/00: an adapter with older firmware, or another device on the shared test PID` means that the device on the adapter's USB id does not speak the adapter protocol. Put the WCH-LinkE into the WCH loader with the tool that matches the firmware it runs. For the stock probe firmware, that tool is `wlink-iap -i`, as on the adapter page. Then flash the adapter image with `wlink-iap -f`, as in [Turn a WCH-LinkE into the adapter](first-servo/adapter.md).

**The stock WCH-LinkE does not power the board's motor.** The stock probe firmware starts with its 5 V output off. `wlink set-power enable5v` turns it on.

## FAQ

**Does a converted servo still take hobby PWM pulses?** No. It takes commands over the bus only.

**Can osc-ident identify an SG90?** Not yet. The steps that drive the motor are for metal-gear servos only. The firmware itself runs on a plastic-gear servo in open loop.

**Does osc-web run in Firefox or Safari?** No. It needs WebUSB, which only Chromium-based browsers have.

**Is there firmware for the swap board?** Not yet. The servo firmware runs on the dev board.

**Does one WCH-LinkE do both jobs?** Yes. It flashes the servo board as a stock probe and runs the bus as the adapter, and it switches between the two over USB.

**Which crates are on crates.io?** tinymem, dma-buffers, control-table, osc-protocol and the tinyboot crates. The rest install or build from their git repositories.
