# Design: Step Test and Auto-Tune

## Step test (`step_test`)

> TODO:
> - Sequence: hold 800 RPM for 3 s, step to 1400 RPM.
> - How each metric is measured in hardware: rise time (10%→90%?), overshoot %, settling time (band?), steady-state error.
> - Timing diagram / annotated graph.

## Relay auto-tune (`autotune`)

> TODO:
> - Relay around 1000 RPM: duty switches high/low as RPM crosses the setpoint.
> - Measure oscillation period Tu and amplitude a; Ku = 4d / (π a).
> - Ziegler–Nichols PI: Kp = 0.45 Ku, Ki from Tu (write the exact formula we use).
> - 20 s timeout → keeps the old gains; LEDR7 shows success.

```verilog
// TODO: highlighted excerpt of the gain calculation
```

## Why PI instead of full PID

> TODO: The tach gives one new reading per revolution, so RPM is a staircase. The D term on those steps made the duty jump 18–40% at steady state in `python/autotune_model.py`; ZN-PI held within ~0.2 RPM with ~0.2% overshoot. So auto-tune sets Kd = 0 (the datapath still supports Kd).

## Python models

> TODO: `pid_model.py` and `autotune_model.py` are bit-accurate references; the Verilog is tested against their output.
