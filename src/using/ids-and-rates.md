# Ids and bus rates

## Ids

Every servo on a bus needs its own id, from 1 to 249. Commands that address one servo take `--id`, which is 1 by default. Each servo also has a UID. The UID is a 16-byte value made from the chip's factory id, and it never changes.

Every new servo comes up at id 1. On a bus of new servos, each servo gets its own id by its UID:

1. `osc-bus discover` lists every servo with its id and UID.
2. `osc-bus assign <uid> <id>` gives the servo with that UID a new id. It works even when several servos share an id, because it addresses the servo by its UID.
3. `osc-bus --id <id> save` stores the new id. See [Saved and volatile changes](saving.md).

## Bus rates

A servo offers four bus rates: 0.5, 1, 2 and 3 Mbit/s. A new dev board comes up at 1 Mbit/s. All servos on one bus use the same rate.

- Every osc-bus command finds the bus rate by itself. `--baud <rate>` gives it and skips the search.
- `osc-bus baud <rate> --ids 1,2,3` moves the listed servos to a new rate. Each servo then needs a save to keep it.
- A write of a new id or a new rate takes effect after the servo's reply.

With the rescue pulse, a host can find a servo at an unknown rate or with a forgotten id. [Updates and recovery](../updates.md) describes it.
