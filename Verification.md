# Verification

## Approach

> TODO: Every module got a self-checking testbench (prints PASS/FAIL) before going into the top level. Behavioral fan model (`tb/fan_model.v`) for whole-system sims. Python models as bit-exact references for the PID and auto-tune.

## Testbenches

| Testbench | What it checks | Result |
|---|---|---|
| `tb_pwm_gen` | Period, duty at 0–100%, over-range | TODO |
| `tb_seq_divider` | 508 divisions vs. `/` and `%` | TODO |
| `tb_four_decimal_vals` | Digits, blanking, clamp | TODO |
| `tb_rpm_meter` | 550–1700 RPM within ±2 with noise | TODO |
| `tb_tach_noise` | Spike on every PWM edge, 20–90% duty | TODO |
| `tb_rpm_guard` | Median, dropout hold, real stop | TODO |
| `tb_pid_controller` | 2000 updates bit-exact vs. Python | TODO |
| `tb_step_test` | 4 recorded responses, exact metrics | TODO |
| `tb_autotune` | 3 recorded tunes, same gains as Python | TODO |
| `tb_vga_timing` | 640×480 @ 60 Hz sync | TODO |
| `tb_stripchart` | Pixel-exact graph | TODO |
| `tb_screen` | Full frame rendered to an image | TODO |
| `tb_top` | Whole design + fan at 25/50/90% | TODO |
| `tb_top_modes` | All four modes end to end | TODO |

## Simulation waveforms

> TODO: 1–2 annotated waveform screenshots (e.g. PWM + tach + RPM, or a PID update).

![Simulated graph](https://github.com/cale31smith-lab/wind-tunnel-fpga/blob/main/docs/sim_graph.png?raw=true)

## Hardware tests

> TODO: how we tested each milestone on the board (test tables from the README), and what broke (tach noise below 60% duty).
