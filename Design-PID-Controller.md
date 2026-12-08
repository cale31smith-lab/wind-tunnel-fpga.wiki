# Design: PID Controller and Mode FSM

## Control loop

> TODO: Block diagram of the loop: setpoint − RPM = error → PID → duty → fan → tach → RPM. Runs at 100 Hz.

## Fixed-point PID (`pid_controller`)

> TODO:
> - Number formats (Q8.8 gains, signed error, integrator width).
> - One shared multiplier, 8-state FSM (state diagram).
> - Output saturation (duty min 30% / max 100%), anti-windup, integrator clamp.
> - Default gains (Kp 1.50, Ki 0.03).

```verilog
// TODO: short highlighted excerpt of the PID update, e.g. the state that sums P + I + D
```

## Why PID over P-only

> TODO: Result from `python/pid_model.py`: P-only settles ~260–340 RPM short of the setpoint, PI within ~1 RPM. Plot.

## Mode FSM (`mode_fsm`, `key_press`)

> TODO: KEY1 cycles MANUAL → CLOSED LOOP → STEP TEST → AUTOTUNE; AUTOTUNE returns to CLOSED LOOP by itself. Button debounce + one pulse per press. State diagram.

## HEX display views

> TODO: KEY2 view table (RPM / SP / P / I / d, and r / o / S / E after a step test).
