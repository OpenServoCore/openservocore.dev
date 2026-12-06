# Control modes

The `mode` register picks one of four modes. `torque_enable` turns the drive on and off in that mode.

| Mode | The servo | Goal register |
|---|---|---|
| `OpenLoop` | applies a duty, with the motor current still limited | `goal_duty`, a signed share of full scale (32767 is full) |
| `Current` | holds a motor current | `goal_current` |
| `Velocity` | holds a speed | `goal_velocity`, in position counts per second |
| `Position` | moves to a position and holds it | `goal_position`, in position counts |

- **Write the mode first.** A change of mode puts every goal at rest, so the goals are written after it.
- **Closed-loop modes need constants.** `Current`, `Velocity` and `Position` are refused while the current limit (`current_limit_counts`) or the speed ceiling (`speed_ceiling_cps`) is unset, as on a new servo. Turning torque on in a refused mode latches the `CONFIG` fault. `refused_modes` lists the refused modes, and `osc-bus status` shows them. [osc-ident](../first-servo/identify.md) sets both values. Open loop is never refused.
- **`goal_current` caps the closed loops.** In `Velocity` and `Position` it caps the current, and 0 means no cap. A change of mode sets it to 0, so a capped move writes it after the mode.
- **Position moves follow a profile.** `velocity_limit_cps` is the speed of a move (0 is the speed ceiling). `accel_limit_q88` is its acceleration. The soft limits `pos_min_soft_counts` and `pos_max_soft_counts` narrow the travel inside the physical limits. A goal outside the soft limits moves to the soft limit. A goal outside the physical limits is refused.

The servo reads a new mode or torque setting within 0.5 ms. [Building a bus](../bus.md) shows how several servos take a goal at the same instant.
