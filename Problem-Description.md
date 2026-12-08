# Problem Description

## The problem

> TODO: Explain in plain language. A wind tunnel needs a steady, repeatable airspeed. A fan given a fixed PWM duty does not hold a fixed speed: it drifts with load (blockage, the model in the test section), supply voltage, and temperature, and its duty→RPM curve is nonlinear (see our measured curve on [Results](Results)). So we need closed-loop speed control.

## Goals

> TODO: Turn these into the list we actually committed to.

- Drive a 4-pin PWM fan from the FPGA and measure its real speed from the tachometer.
- Hold a target RPM with a feedback controller, even when the airflow is disturbed.
- Measure how good the controller is (rise time, overshoot, settling time, steady-state error) on the board itself.
- Tune the controller automatically instead of by hand.
- Show everything live on a VGA monitor.
- All in Verilog on the DE1-SoC: no soft processor, no PC in the loop.

## Why an FPGA

> TODO: 2–3 sentences on why this is a good digital-design problem (hard real-time timing, parallel measurement + control + video, fixed-point math in hardware).

## Scope / what we did not do

> TODO: e.g. no airspeed sensor (we control fan RPM, not m/s), no force balance on the wing.
