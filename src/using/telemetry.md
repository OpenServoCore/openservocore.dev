# Telemetry

The TELEMETRY region holds what the servo measures and estimates. It updates on its own, and a host only reads it. Its registers include these:

- `fault_flags`, `fault_code` and `status_flags`: the latched faults, the last fault, and the stored state.
- `mode_active`, `limit_flags` and `refused_modes`: the mode that runs, the limit that binds, and the modes the servo refuses.
- `theta_hat_q16` and `omega_hat_q16`: the position and speed estimates. `pos` is the raw position reading.
- `vbus_counts`, `current_raw`, `vmotor_a` and `vmotor_b`: the supply, the motor current and the motor terminal voltages.
- `t_winding_cc` and `t_ntc_cc`: the winding temperature estimate and the board's thermistor, in hundredths of a degree Celsius.
- Counters of bus errors and of the control loop's load.

Most values are raw device counts, such as ADC counts, and not volts or amps. The firmware converts nothing. The CALIB region holds the board facts that a host needs to convert them: the shunt resistance, the amplifier gain, the dividers, the supply voltage and the tick rate. The suffix of a name gives its unit. [Units and names](https://github.com/OpenServoCore/osc-servo-abi/blob/main/docs/table.md#units-and-names) lists them.

## Ways to read it

- **One register or the whole table.** `osc-bus --id 1 get t_winding_cc` reads one register, and `osc-bus --id 1 dump` reads the whole table. `osc-bus --id 1 status` shows identity and health.
- **Read profiles.** A profile slot lists several spans of the table, and one read returns them all. `osc-bus profile set <slot> <addr:count>,...` sets a slot, and `osc-bus profile get <slot>` reads it.
- **Group reads.** One GREAD reads the same span from several servos, which answer one after the other. The command is `osc-bus gread <addr> <count> --ids 1,2,3`.
- **Telemetry bursts.** A servo can stream a bounded run of rows on its own, one row per control tick. A row is a copy of up to two spans of the table. A program arms a burst by writing the five `tel_*` registers. The [specification, sec 4.4](https://github.com/OpenServoCore/osc-protocol/blob/main/docs/specification.md#44-telemetry-stream-tel-bursts) describes the stream.

`osc-bus clear` sets the transport counters back to zero.
