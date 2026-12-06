# Troubleshooting and FAQ

## Troubleshooting

**The dev board stays in reset after JP201 was closed.** The option byte was not set first. Open JP201 again and run `wlink unprotect`. Then close the jumper. See [Flash the firmware](first-servo/flash.md).

**`osc-bus discover` finds no servo.** Check the servo's power, the `DATA` and ground wires, the pull-up at the adapter and the adapter's 3V3 output (`osc-bus rails`). Then try `osc-bus rescue`. [A servo that stops answering](updates.md#a-servo-that-stops-answering) has the full list.

**Several new servos answer as id 1.** New servos all come up at id 1. Give each one its own id by its UID with `osc-bus assign <uid> <id>`. See [Ids and bus rates](using/ids-and-rates.md).

**Torque on in `Position`, `Velocity` or `Current` latches the `CONFIG` fault.** The servo has no current limit or speed ceiling yet, so it refuses the closed-loop modes. Run [osc-ident](first-servo/identify.md), or use `OpenLoop`.

**A save is refused.** Torque is on. Turn it off with `osc-bus --id <id> set torque_enable off` and save again.

**Changes are gone after a reboot.** They were not saved. See [Saved and volatile changes](using/saving.md).

**The servo stops driving and does not start again.** A fault latched: a stall, an overcurrent, the winding cutoff, a position error, a sensor jump or the bus dead-man. `osc-bus --id <id> status` names it. Turning torque off and on again clears it. An overtemperature fault clears only once the winding estimate is under the cutoff. See [Limits and protections](using/protections.md).

**`osc-bus flash` refuses the image.** The bootloader accepts only an image built for its own board. It checks the `compat` key from the board config.

**The adapter disappears from USB and comes back.** The adapter resets itself when its main loop hangs or an exception occurs. Its INFO record carries the cause of the last reset.

**The stock WCH-LinkE does not power the board's motor.** The stock probe firmware starts with its 5 V output off. `wlink set-power enable5v` turns it on.

## FAQ

**Does a converted servo still take hobby PWM pulses?** No. It takes commands over the bus only.

**Can osc-ident identify an SG90?** Not yet. The steps that drive the motor are for metal-gear servos only. The firmware itself runs on a plastic-gear servo in open loop.

**Does osc-web run in Firefox or Safari?** No. It needs WebUSB, which only Chromium-based browsers have.

**Is there firmware for the swap board?** Not yet. The servo firmware runs on the dev board.

**Does one WCH-LinkE do both jobs?** Yes. It flashes the servo board as a stock probe and runs the bus as the adapter, and it switches between the two over USB.

**Which crates are on crates.io?** control-table and tinymem. The rest install or build from their git repositories.
