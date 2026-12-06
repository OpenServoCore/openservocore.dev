# Limits and protections

The servo protects its motor, its gears and its supply on its own, in every mode. A protection either limits the motor current or latches a fault. A latched fault turns the drive off.

## Limits on the current

- **The peak cap**, `current_limit_counts`, is the motor's rated stall current. No other setting raises it.
- **The goal cap**, `goal_current`, is the application's own limit in the closed-loop modes.
- **The rail fold** lowers the current as the supply sags toward the lowest level the board can read, so a weak battery or a long lead folds the torque before the chip browns out. No fault watches the supply. The application decides when to stop draining a battery.
- **The end stops.** At a position limit, current that pushes further out is cut, and current that pulls back in is allowed. The servo can always move away from a limit.

## What a stall does

A press is a current held over `yield_current_counts` while the shaft stands still, for `stall_time_ticks`. `stall_response` picks what happens then:

- `Fault`, the default, latches the `STALL` fault and the drive goes off.
- `Yield` folds the current limit down to the yield current, so the servo gives way and keeps holding. The fold lets go once the current drops under `stall_release_counts`.

The servo also has a collision trip on the load estimate. It is off on a new servo, and osc-ident sets it from the noise it measures.

## What heat does

The servo estimates its winding temperature from the motor current and the board's thermistor. When the estimate, `t_winding_cc`, reaches `cutoff_cc`, the `OVER_TEMP` fault latches and the drive goes off. The fault cannot be cleared until the estimate drops under the cutoff again. Below the cutoff the estimate changes nothing. A host that wants a softer approach lowers `goal_current` or `current_limit_counts` as `t_winding_cc` rises.

## The other faults

| Fault | Cause |
|---|---|
| `OVER_CURRENT` | The current stayed over `oc_trip_counts` for `oc_trip_ticks` readings in a row. |
| `POSITION_ERROR` | In `Position`, the shaft stayed too far from the planned move for too long. |
| `SENSOR` | The position reading jumped too far, too often. |
| `CONFIG` | Torque went on in a refused mode. |
| `DEADMAN` | The bus dead-man ran out. `bus_deadman_ticks` was set, and no instruction reached the servo in that time. It is off at 0. |

On the dev board, the board config sets the starting values: an overcurrent trip at 2.2 A and a winding cutoff of 90 °C. The motor driver chip also has its own overcurrent trip and thermal shutdown.

## Clearing a fault

`fault_flags` holds the latched faults and `fault_code` the last one. Every reply from a servo with a latched fault carries an alert bit, and `osc-bus status` names the fault. Turning torque off and on again clears the latched faults.

The [control theory](https://github.com/OpenServoCore/osc-servo-core/blob/main/docs/control-theory.md#limits) document explains each limit in depth.
