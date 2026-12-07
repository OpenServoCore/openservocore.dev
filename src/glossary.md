# Glossary

**Adapter.** The USB device that connects the servo bus to a computer. It is a WCH-LinkE with the osc-adapter-ch32 firmware. It runs the bus controller.

**Board config.** The file in which a servo board revision states its pins, sense chain, protection limits and bus defaults. The board config of a revision is `boards/<board>/<revision>.toml` in osc-servo-firmware.

**Bootloader.** tinyboot, which sits in the chip's system flash and installs new app images over the bus.

**Break.** A low on the data line of at least 10 bit-times. Every frame starts with one.

**Bus controller.** The part that runs the wire. It sends every frame and keeps every timing rule of the bus. The adapter runs one bus controller. A robot's main controller can run one for each bus.

**Bus rate.** The bit rate of the bus: 0.5, 1, 2 or 3 Mbit/s.

**Closed loop.** The `Current`, `Velocity` and `Position` modes, in which the servo controls a measured quantity. They need the constants that osc-ident installs.

**Compatibility key.** The key `<name>/<revision>` from the `[board]` table of the board config. The bootloader accepts only an app with its own key.

**Constant set.** The values that osc-ident computes for one servo: calibration, motor model, limits and loop gains.

**Control table.** The 1024 bytes of registers through which a host reads and controls a servo.

**Descriptor.** A JSON file that names every register of one table layout, with its address, width and rules.

**Dev board.** osc-dev-v006, the development board that sits outside the servo.

**Fault.** A protection that latched and turned the drive off. `fault_flags` holds the latched faults.

**Group read, group write.** GREAD and GWRITE, one instruction for several servos.

**HOLD and COMMIT.** A write with HOLD is staged in the servo, and the next COMMIT applies the staged writes of every servo at the same instant.

**Id.** The address of a servo on the bus, from 1 to 249.

**Identification.** The measurement of a servo by osc-ident, from which its constant set is computed.

**Open loop.** The `OpenLoop` mode, which applies a duty to the motor with no position or speed control. It is the one mode a servo accepts before identification.

**OSC protocol.** The bus protocol of OpenServoCore.

**Profile slot.** A list of spans of the table that one read returns together.

**Rescue pulse.** A low of 1 ms or more on the data line. It moves every servo to 0.5 Mbit/s until its next reboot.

**SAVE.** The command that stores the configuration and calibration in flash. Torque must be off.

**Servo profile.** The file that describes a servo model to osc-ident: the maker's data, the gears, the travel, the motor and its heat model.

**Swap board.** osc-sg90-v006, the board that fits inside an SG90 or MG90 case.

**Telemetry burst.** A run of rows that a servo streams on its own, one per control tick.

**Torque.** The state in which the servo drives its motor. `torque_enable` turns it on and off.

**Tuning policy.** The file that tells osc-ident how hard a run may drive the servo.

**UID.** The 16-byte unique id of a servo, made from its chip's factory id.

**Volatile.** A change in the servo's RAM only, which a reboot undoes.

**WCH-LinkE.** WCH's debug probe for its RISC-V chips. It flashes the servo board, and with the osc-adapter-ch32 firmware it is the adapter.
