# Results

## Fan curve (open loop)

![Fan curve](https://github.com/cale31smith-lab/wind-tunnel-fpga/blob/main/docs/m1_fan_curve.png?raw=true)

> TODO: 379 RPM at 20% up to 1630 RPM at 100% (`data/m1_fan_curve.csv`). Full speed within 4% of Noctua's 1700 RPM spec; low end well below spec; curve bends (≈20 RPM/% low, ≈12.5 RPM/% high). Why this nonlinearity motivates closed-loop control.

## Closed-loop hold

> TODO: setpoint tracking at 800 / 1200 / 1500 RPM; disturbance rejection when blocking the inlet (duty goes up, RPM stays). Photo or VGA screenshot.

## Step test: default vs. auto-tuned gains

| Metric | Default gains (Kp 1.50, Ki 0.03) | Auto-tuned gains (Kp ?, Ki ?) |
|---|---|---|
| Rise time (ms) | TODO | TODO |
| Overshoot (%) | TODO | TODO |
| Settling time (ms) | TODO | TODO |
| Steady-state error (RPM) | TODO | TODO |

> TODO: VGA photos of both step responses side by side.

## Auto-tune

> TODO: Tu, Ku, and the resulting Kp/Ki on the real fan; how long tuning took.

## Resource usage and timing

> TODO: from the Quartus report.

## What did not work / limitations

> TODO: e.g. tach noise at low duty (and the fixes), minimum closed-loop duty 30%, setpoint range 600–1600 RPM, RPM ≠ airspeed.
