# Flash the firmware

The servo board runs two images. The [tinyboot](https://github.com/OpenServoCore/tinyboot) bootloader sits in the chip's system flash and installs new app images over the bus later. The app image is the servo firmware. On a new board, the WCH-LinkE writes both images once, while it still runs its stock probe firmware.

## Get the images

Firmware releases are on the [osc-servo-firmware releases page](https://github.com/OpenServoCore/osc-servo-firmware/releases). Each release is tagged `vX.Y.Z`. It has one zip for each board revision, such as `osc-dev-v006-3A-firmware-X.Y.Z.zip` for a Rev. 3A dev board. The zip holds the app and the bootloader as `app.bin`, `app.elf`, `boot.bin` and `boot.elf`. It also holds the board config they were built from, the firmware changelog and a `SHA256SUMS` file. The board revision is printed on the board's silkscreen.

> [!NOTE]
> No firmware release is tagged yet. Until the first one, build the images from source:
>
> ```sh
> git clone https://github.com/OpenServoCore/osc-servo-firmware
> cd osc-servo-firmware
> rustup component add llvm-tools
> scripts/build-image.sh HEAD osc-dev-v006/3A
> ```
>
> The build needs nightly Rust with `rust-src`, which `rust-toolchain.toml` selects. The script writes the images to a folder and prints its path. The default folder is `~/.cache/osc-build/out/<commit>/`. In that folder, the images are named `osc-dev-v006-3A-boot.bin` and `osc-dev-v006-3A-app.bin` in place of `boot.bin` and `app.bin`.

## Write the images and do the first boot

The chip's reset pin is also the current-sense amplifier input. A new chip treats the pin as reset, so the solder jumper JP201 stays open until an option byte makes the pin a GPIO.

1. Connect the WCH-LinkE to J201 (`VPROG` / `GND` / `SWDIO`). The WCH-LinkE alone powers the board. If the board stays dark, `wlink set-power enable5v` turns on the probe's 5 V output.
2. Check that JP201 is open.
3. From the folder with the images, write the bootloader into system flash and the app into user flash:

   ```sh
   wlink flash --address 0x1FFF0000 boot.bin
   wlink flash --address 0x08000000 app.bin
   ```

4. Run `wlink unprotect` to set the option byte. The option byte makes the reset pin a GPIO.
5. Close JP201 with a small solder blob. Current sense works from this step on.

If JP201 is closed before step 4, the chip stays in reset. Open the jumper again to recover it.

The [osc-servo-firmware README](https://github.com/OpenServoCore/osc-servo-firmware/blob/main/README.md) covers the build and the flash in full.
