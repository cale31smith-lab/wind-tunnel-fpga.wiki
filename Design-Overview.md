# Design: System Overview

## System block diagram

> TODO: block diagram image (upload to the wiki repo or `docs/`). Suggested blocks and signals:
>
> `Fan tach` → **rpm_meter** (tach_period + seq_divider) → **rpm_guard** → RPM →
> **pid_controller** / **step_test** / **autotune** (picked by **mode_fsm**) → duty → **pwm_gen** → `Fan PWM`
>
> RPM, setpoint, duty, gains → **stripchart** + **vga_text** (timing from **vga_timing**) → VGA monitor
>
> RPM / duty / gains / step metrics → **four_decimal_vals**, **two_decimal_vals**, **seven_segment** → HEX displays

## Hardware

> TODO: photo of the wired setup.

| Part | Role |
|---|---|
| Terasic DE1-SoC (Cyclone V 5CSEMA5F31C6) | All logic, 50 MHz clock |
| Noctua NF-P12 redux-1700 PWM | 120 mm fan, 1700 RPM max |
| 12 V supply | Fan power (≈0.08 A) |
| 10 kΩ pull-up (tach → 3.3 V) | Open-collector tach |
| VGA monitor | Live graph |
| 3D-printed tunnel | See [Wind Tunnel Hardware](Wind-Tunnel-Hardware) |

> TODO: wiring diagram (fan pin → JP1 pin table from the README).

## Clocks and timing

> TODO: one 50 MHz clock domain; 100 Hz control tick, 20 Hz graph samples, 4 Hz display refresh, 25 MHz pixel enable. Async inputs go through 2-FF synchronizers.

## Operating modes

| Mode (KEY1) | LED | What happens |
|---|---|---|
| MANUAL | LEDR3 | `SW[6:0]` = duty % |
| CLOSED LOOP | LEDR4 | Setpoint = `SW` × 20 RPM (600–1600), PID sets the duty |
| STEP TEST | LEDR5 | 800 → 1400 RPM step, measures the response |
| AUTOTUNE | LEDR6 | Relay test, computes new PI gains, returns to CLOSED LOOP |

> TODO: mode FSM state diagram image.

## Module list

| Module | File | Purpose |
|---|---|---|
| `wind_tunnel_top` | [rtl/wind_tunnel_top.v](https://github.com/cale31smith-lab/wind-tunnel-fpga/blob/main/rtl/wind_tunnel_top.v) | Board top level |
| `pwm_gen` | [rtl/pwm_gen.v](https://github.com/cale31smith-lab/wind-tunnel-fpga/blob/main/rtl/pwm_gen.v) | 25 kHz PWM |
| `tach_period` | [rtl/tach_period.v](https://github.com/cale31smith-lab/wind-tunnel-fpga/blob/main/rtl/tach_period.v) | Tach sync, noise filter, revolution timer |
| `seq_divider` | [rtl/seq_divider.v](https://github.com/cale31smith-lab/wind-tunnel-fpga/blob/main/rtl/seq_divider.v) | Sequential 32-bit divider |
| `rpm_meter` | [rtl/rpm_meter.v](https://github.com/cale31smith-lab/wind-tunnel-fpga/blob/main/rtl/rpm_meter.v) | Period → RPM |
| `rpm_guard` | [rtl/rpm_guard.v](https://github.com/cale31smith-lab/wind-tunnel-fpga/blob/main/rtl/rpm_guard.v) | Median-of-3 + dropout hold |
| `key_press` | [rtl/key_press.v](https://github.com/cale31smith-lab/wind-tunnel-fpga/blob/main/rtl/key_press.v) | Debounced one-shot buttons |
| `mode_fsm` | [rtl/mode_fsm.v](https://github.com/cale31smith-lab/wind-tunnel-fpga/blob/main/rtl/mode_fsm.v) | Mode selection |
| `pid_controller` | [rtl/pid_controller.v](https://github.com/cale31smith-lab/wind-tunnel-fpga/blob/main/rtl/pid_controller.v) | Fixed-point PID |
| `step_test` | [rtl/step_test.v](https://github.com/cale31smith-lab/wind-tunnel-fpga/blob/main/rtl/step_test.v) | Step response metrics |
| `autotune` | [rtl/autotune.v](https://github.com/cale31smith-lab/wind-tunnel-fpga/blob/main/rtl/autotune.v) | Relay auto-tune → ZN-PI |
| `vga_timing` | [rtl/vga_timing.v](https://github.com/cale31smith-lab/wind-tunnel-fpga/blob/main/rtl/vga_timing.v) | 640×480 sync |
| `stripchart` | [rtl/stripchart.v](https://github.com/cale31smith-lab/wind-tunnel-fpga/blob/main/rtl/stripchart.v) | Scrolling RPM graph |
| `vga_text` | [rtl/vga_text.v](https://github.com/cale31smith-lab/wind-tunnel-fpga/blob/main/rtl/vga_text.v) | On-screen text (generated) |
| `four_decimal_vals`, `two_decimal_vals`, `seven_segment` | [rtl/](https://github.com/cale31smith-lab/wind-tunnel-fpga/tree/main/rtl) | HEX displays |

## Resource usage

> TODO: from the Quartus compilation report: ALMs, registers, M10K blocks, DSP blocks, Fmax / setup slack.
