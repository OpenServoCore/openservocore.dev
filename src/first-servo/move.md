# Move it

A host moves a servo by writing its control table: the control mode, then `torque_enable`, then a goal. A change of mode puts every goal at rest, so the host always writes the mode first. `osc-bus set` writes a register by name, and `osc-bus get` reads one.

## Open loop, before identification

Open loop drives the motor at a fixed duty, with no position or speed control. It is the one mode that a servo with no constants accepts. `goal_duty` is a signed share of full scale, where 32767 is full duty. A small duty is enough to see the shaft turn:

```sh
osc-bus --id 1 set mode OpenLoop
osc-bus --id 1 set torque_enable on
osc-bus --id 1 set goal_duty 3000
osc-bus --id 1 set goal_duty 0
osc-bus --id 1 set torque_enable off
```

Positive duty raises the position reading. In open loop the servo does not stop at a target. It runs until the duty goes back to 0, until it meets an end stop, or until a protection turns the drive off. The servo still holds the motor current under its limit in open loop, so a stalled shaft does not draw the full stall current.

## Position, after identification

After [osc-ident](identify.md) installs and saves the constants, the closed-loop modes are available. The physical limits of travel, which osc-ident measured, bound every position goal:

```sh
osc-bus --id 1 get pos_min_phys_counts
osc-bus --id 1 get pos_max_phys_counts
```

Pick a goal between the two and move to it:

```sh
osc-bus --id 1 set mode Position
osc-bus --id 1 set torque_enable on
osc-bus --id 1 set goal_position <counts>
```

A goal outside the physical limits is refused. `osc-bus --id 1 set torque_enable off` turns the drive off again.

[Control modes](../using/modes.md) describes the four modes. [Limits and protections](../using/protections.md) describes what the servo does when something goes wrong.
