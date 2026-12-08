# Design: Fan Drive and RPM Measurement

## PWM generation (`pwm_gen`)

> TODO: 50 MHz / 2000 = 25 kHz counter, compare against duty. Duty resolution. `PWM_INVERT` option for a transistor stage. Waveform screenshot from simulation.

## Measuring the tachometer (`tach_period`)

> TODO: 2-FF synchronizer → noise filter → count clocks between edges over one revolution (2 pulses). Stall detection.

### Noise filter

> TODO: The Dec 6 problem: below ~60% duty the RPM jumped and dropped to 0 because PWM edges coupled into the tach wire. The old filter restarted on every spike; the new up/down "voting" filter can't be faked or hidden by short spikes. Before/after from `tb_tach_noise.v`.

## Period → RPM (`seq_divider`, `rpm_meter`)

> TODO: RPM = 60 × 50,000,000 / clocks-per-revolution. Why a sequential (one bit per clock) divider instead of a combinational `/`. Based on the Lab 11 divider.

## Safeguard (`rpm_guard`)

> TODO: median of the last 3 readings rejects single bad readings; dropouts shorter than 1 s hold the last good value; a real stop still reads 0.

## Signals / interface summary

> TODO: short table of each module's ports that matter to someone reusing it.
