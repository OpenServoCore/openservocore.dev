# What is OpenServoCore

<img class="osc-logo osc-logo-light" src="logo.svg" alt="OpenServoCore logo" width="320">
<img class="osc-logo osc-logo-dark" src="logo-dark.svg" alt="OpenServoCore logo" width="320">

OpenServoCore is open hardware and Rust firmware that turn a hobby servo into a smart servo on a bus.

A stock hobby servo such as the SG90 or MG90 takes a PWM pulse and reports nothing back. It does not know how hard it pushes, how hot its motor is or where its shaft is, and it cannot tell its host. OpenServoCore replaces the servo's controller board with one that runs its own current, velocity and position loops. The servo reports its position, motor current, voltages and temperature over a three-wire bus (ground, power and data), and many servos share one bus. A USB adapter connects the bus to a computer, and tools on the computer set up, update and tune the servos. The board that runs the firmware is a development board that sits beside the servo. A board that fits inside the servo case is also designed. The firmware has a board config for it.

## Highlights

- Current, velocity and position control on the servo, with a current limit, a winding temperature estimate and stall detection.
- Telemetry from every servo: position, speed, motor current, supply and motor voltages, and temperature.
- One bus for many servos, at 0.5 to 3 Mbit/s, with firmware updates over the same bus.
- A tool that measures each servo and computes the constants its control loops run on.
- Open from end to end: KiCad boards, Rust firmware and tools, and a simulation that runs the firmware with no hardware.

## Who it is for

OpenServoCore is for makers and robotics hobbyists who can solder and use a terminal, and who want servos that report back, share one bus and can be changed. Firmware developers find the toolchain, the simulation and the tests in [Developing with the dev board](developing.md). The osc-web browser GUI can also run a simulated fleet of servos, so a user can try the tools before building any hardware.

It is not the right choice for someone who only needs a servo that works. A converted servo takes commands over the bus only. It does not take hobby PWM pulses, so it needs the USB adapter and a computer, or a program that speaks the bus protocol. The development board connects to a gutted servo's motor and potentiometer, outside the servo case. The closed-loop modes depend on the identification tool, and for now that tool needs a servo with metal gears such as an MG90. A plastic-gear servo such as the SG90 runs in open loop only.

## Open by design

Every part of the project is public: the board designs, the firmware, the host tools, the bus protocol and the measurements behind the firmware. The boards are licensed under the CERN Open Hardware Licence Version 2 - Permissive. The firmware, libraries and tools are licensed under the Apache License 2.0 or the MIT license.

The project reuses what a stock servo already has: its motor, gears, case and potentiometer. The boards use parts that JLCPCB assembles, and a stock WCH-LinkE debug probe becomes the USB adapter with new firmware.

The design is made to be changed. One file describes each board, and the firmware is built to move to new boards and new chips. The development board already has inputs for magnetic and optical encoders, so a builder can make a variant with better sensors than the stock potentiometer. Questions, ideas and builds are shared in [Discussions](https://github.com/orgs/OpenServoCore/discussions).

## How this book is organized

- [The first servo](first-servo/index.md) walks through one servo, from the board to the first move.
- [Using the servos](using/index.md), [Building a bus](bus.md), [Driving servos from code](code.md) and [Updates and recovery](updates.md) cover daily use.
- [Developing with the dev board](developing.md) and [Adapting OpenServoCore](making-it-yours.md) are for work on the firmware and the boards.
- [Community](community.md) says where to ask and how to contribute.

The book gives the steps and what a reader needs to know at each step. Each repository's documentation has the details, and the pages link to it.
