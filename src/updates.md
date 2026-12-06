# Updates and recovery

## Firmware updates over the bus

Every servo has the [tinyboot](https://github.com/OpenServoCore/tinyboot) bootloader, so new servo firmware installs over the bus with no probe. The image is the app's raw `.bin`, from a [firmware release](first-servo/flash.md#get-the-images) or a build.

1. Rest the robot. Every servo goes limp during an update.
2. Install the image on every servo of the bus in one session:

   ```sh
   osc-bus flash osc-dev-v006-app.bin --rate 1000000
   ```

   `--rate` is the bus rate the bootloaders use for the session. At the end osc-bus resets every servo into its new app.
3. `osc-bus discover` shows the servos again, and `osc-bus --id <id> ping` shows each one's firmware version.

`osc-bus flash` installs one image on a bus of one board type. The bootloader refuses an image built for another board. `osc-bus boot` runs the same update one step at a time, for mixed buses and for servos that wait in their bootloader. `osc-bus boot --help` gives the procedure.

A new image boots on trial and confirms itself once it runs. An image that never confirms falls back to the bootloader after its trials, so a bad image does not leave a servo without a way back.

## The rescue pulse

With the rescue pulse, a host can find a servo at an unknown rate or with a forgotten id. The rescue pulse is a low of 1 ms or more on the data line. Every servo that sees it switches to 0.5 Mbit/s and keeps its id. The switch is volatile, and a reboot returns the servo to its saved rate.

```sh
osc-bus rescue                              # pulse, then list the servos at 0.5 Mbit/s
osc-bus rescue --set-baud 1000000 --save    # pulse, move them back to 1 Mbit/s and save
```

`--save` needs torque off. A servo does not see the pulse while it transmits or while it saves.

## A servo that stops answering

Work down this list:

1. **Power and wiring.** Check that the servo has power, that `DATA` and ground reach the adapter, that the pull-up is in place and that the adapter's 3V3 is on.
2. **Another rate.** `osc-bus discover` tries every bus rate.
3. **The rescue pulse.** `osc-bus rescue`, as above.
4. **The bootloader.** A servo whose app failed to install, or whose new image never confirmed, waits in its bootloader and does not answer osc-bus's normal commands. `osc-bus boot check` exits 0 only when no app answers, and `osc-bus boot list --rate <rate>` lists the bootloaders. A board with only the bootloader on it waits at 0.5 Mbit/s. A servo that fell back on its own waits at the rate that its last reboot into the bootloader named, which is the `--rate` of the last update. Install an image with `osc-bus boot flash <image.bin> --rate <rate> <uid>`. Then start it with `osc-bus boot reset --rate <rate>`.
5. **The probe.** Switch the WCH-LinkE back to the stock probe, connect it to J201 and write both images again, as in [Flash the firmware](first-servo/flash.md).

## The adapter

The adapter resets itself when its main loop hangs or when it hits an exception, and it comes back on USB by itself. Its INFO record carries the cause of the last reset. An interrupted adapter flash leaves the WCH loader in place, so `wlink-iap -f` writes the image again. The [adapter board README](https://github.com/OpenServoCore/osc-host-ch32/blob/main/boards/osc-adapter-wchlinke/README.md#recovery) has the details.
