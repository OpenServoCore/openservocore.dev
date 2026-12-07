# Using the servos

A host sees a servo as a control table. The control table is 1024 bytes of registers that the host reads and writes by address. Tools show the registers by name. The names come from a descriptor. A descriptor is a JSON file per table layout, and [osc-servo-abi](https://github.com/OpenServoCore/osc-servo-abi) publishes the descriptors. osc-bus has the newest descriptor built in.

The table has regions with different rules:

| Region | What it holds | Written by a host | Saved |
|---|---|---|---|
| IDENTITY | Model number, firmware version, capabilities | no | - |
| TELEMETRY | Measurements, estimates, faults and counters | no (counters can be cleared) | - |
| CONTROL | Torque, mode, goals | yes | no |
| CONFIG | Id, bus rate, limits, gains | yes | yes |
| CALIB | Calibration, and the board's facts (read only) | yes | yes |
| PROFILE | Read-profile slots | yes | yes |
| BURST | A fast capture of raw motor current and other ADC samples, read one page at a time | no | - |

This chapter has these pages:

- [Ids and bus rates](ids-and-rates.md)
- [Saved and volatile changes](saving.md)
- [Telemetry](telemetry.md)
- [Control modes](modes.md)
- [Limits and protections](protections.md)

[The control table](https://github.com/OpenServoCore/osc-servo-abi/blob/main/docs/table.md) in osc-servo-abi describes every region, the units and the rules of a write.
