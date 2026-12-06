# Identify the servo

A new servo runs open loop only. Its closed-loop modes need constants that belong to that one servo: the position sensor's calibration, the motor's resistance, inductance and back-EMF, the friction, the inertia, the limits and the loop gains. [osc-ident](https://github.com/OpenServoCore/osc-ident) measures the servo over the bus, computes the constants and installs them.

> [!NOTE]
> The osc-ident steps that drive the motor are for servos with metal gears only. Identification of plastic-gear servos such as the SG90 is not worked out yet.

## Before the run

- The servo's output must turn freely between its end stops, with no load on it. Some steps press the shaft against the end stops.
- osc-ident reads two files. The servo profile describes the servo model: the maker's data, the gear ratio, the travel, the motor and its heat model. The tuning policy says how hard the run may drive the servo. The repository has a [profile of an MG90](https://github.com/OpenServoCore/osc-ident/blob/main/measure/testdata/mg90-d/profile.json) and the [default policy](https://github.com/OpenServoCore/osc-ident/blob/main/measure/testdata/mg90-d/default-policy.json). Save copies as `profile.json` and `policy.json`. Another servo model needs a profile of its own.

## Run it

Install osc-ident with nightly Rust:

```sh
cargo +nightly install --git https://github.com/OpenServoCore/osc-ident osc-ident-cli
```

Then plan, run and save:

```sh
# What the run will do on servo 1, with its numbers. Reads only.
osc-ident --id 1 plan --profile profile.json --policy policy.json

# The whole identification, into runs/<servo uid>/<UTC time>/. Never saves.
osc-ident --id 1 run --profile profile.json --policy policy.json --out runs

# Back up the stored state, then install the final set, check it and save it.
osc-ident --id 1 save --set runs/<servo uid>/<UTC time>/final/set.json
```

A run keeps every step's results in its run folder. Ctrl-C stops a step between two measurements. `run --resume <folder>` continues from the first step that was not accepted. The tool reports each measurement and its spread, and the user judges the numbers.

`osc-ident restore` puts a backed-up state back. The [osc-ident README](https://github.com/OpenServoCore/osc-ident/blob/main/README.md) describes every command and file.
