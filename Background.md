# Background

What a reader needs to know to follow the design. Keep each part short and link out for more.

## Wind tunnels

> TODO: Open-circuit "suck-down" tunnel: inlet → honeycomb (straightens flow) → settling section → contraction (speeds up and smooths the flow) → test section → diffuser → fan. Link: NASA Glenn "Wind Tunnel Parts".

## PWM fans and tachometers

> TODO: 4-pin PC fan pinout, 25 kHz PWM input, open-collector tach with 2 pulses per revolution, why the tach needs a pull-up. Link: Noctua PWM specifications white paper.

## Feedback control and PID

> TODO: Open loop vs. closed loop. P, I, D terms in one sentence each. Why P-only leaves a steady-state error (our model: ~260–340 RPM short) and I removes it. Link: a good PID intro.

## Step response metrics

> TODO: Define rise time, overshoot, settling time, steady-state error, with a small labeled sketch.

## Relay auto-tuning and Ziegler–Nichols

> TODO: Åström–Hägglund relay test: switch the output between two levels, the system oscillates, measure the period Tu and amplitude → ultimate gain Ku → Ziegler–Nichols PI gains. Why we use PI, not PID (see [Step Test and Auto-Tune](Design-Step-Test-and-Auto-Tune)).

## Fixed-point arithmetic

> TODO: Q8.8 gains: what the format means, how a displayed "P 1271" maps to Kp = 12.71.

## VGA

> TODO: 640×480 @ 60 Hz, 25 MHz pixel clock, sync pulses and porches. Link: the course VGA material.

## Further reading

> TODO: list of links.
