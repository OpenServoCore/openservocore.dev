# Saved and volatile changes

A write changes the control table in the servo's RAM only. It is lost at the next reboot, unless the host saves it. This holds for a new id from `assign`, a new rate from `baud`, a value from `set` or `write`, and the constants that `osc-ident run` installs.

- `osc-bus --id <id> save` stores CONFIG, CALIB and the profile slots in flash. Torque must be off. The save takes about 26 ms, and the servo runs no control and sends nothing in that time.
- CONTROL is never saved. A servo always boots with torque off.
- `osc-bus --id <id> status` shows whether the servo has unsaved changes, and whether it booted on the board defaults because no saved configuration or calibration was found.
- `osc-bus --id <id> factory` erases everything that was saved. The servo reboots on the board defaults. Torque must be off.
- `osc-bus --id <id> recover` reports what the servo has stored. With `--from <file>` it restores a saved table and saves it.
- `osc-bus --id <id> reboot` restarts the servo.

`osc-ident save` backs up the stored state before it saves, and `osc-ident restore` puts that backup back.
