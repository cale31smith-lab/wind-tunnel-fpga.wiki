# Using and Extending the Project

For a classmate picking this up.

## What you need

> TODO: DE1-SoC, Noctua NF-P12 redux-1700 PWM (or any 4-pin PWM fan), 12 V supply, 10 kΩ resistor, jumper wires, VGA monitor, Quartus Prime Lite 23.1std with Cyclone V support.

## Wiring

> TODO: copy the fan → JP1 table from the README, plus a photo. Highlight: common ground, tach pull-up to 3.3 V only, measure the fan's PWM pin first (≤ 3.4 V direct, ≈ 5 V needs a transistor + `PWM_INVERT = 1`).

## Build and program

> TODO: open `wind_tunnel.qpf`, compile, program `output_files/wind_tunnel.sof` to the 5CSEMA5 device.

## Controls

> TODO: KEY0 reset, KEY1 mode, KEY2 view, SW meanings, LED meanings (table).

## Running the simulations

> TODO: Questa/ModelSim steps, and the Icarus one-liners.

## Ideas for extending it

> TODO:
> - Add an airspeed sensor (pitot tube + pressure sensor on the existing taps) and control m/s instead of RPM.
> - Gain scheduling across the nonlinear fan curve.
> - Force balance on the wing for lift/drag.
> - Log data over UART to a PC.

## Where to change things

| To change… | Edit |
|---|---|
| Default PID gains | TODO |
| Step test setpoints | TODO |
| Setpoint range / min duty | TODO |
| On-screen text | `python/gen_vga_text.py`, then re-run it |
| Tunnel geometry | `cad/tunnel_cad.py` PARAMETERS block |
