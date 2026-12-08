# Self-Tuning FPGA Wind Tunnel Controller

**ECE 287 Digital System Design, Miami University, Fall 2026**
**Team:** James Wood, Cale Smith
**Code:** [cale31smith-lab/wind-tunnel-fpga](https://github.com/cale31smith-lab/wind-tunnel-fpga)

> TODO: one photo of the finished system (tunnel + DE1-SoC + VGA monitor) goes here.

## Demo video

> TODO: replace `VIDEO_ID` once the demo is uploaded to YouTube.

[![Demo video](https://img.youtube.com/vi/VIDEO_ID/0.jpg)](https://www.youtube.com/watch?v=VIDEO_ID)

## Summary

> TODO: 3–5 sentences. What we built (a closed-loop fan speed controller for a 3D-printed desktop wind tunnel, entirely in Verilog on a DE1-SoC), what it does (PWM fan drive, tach RPM measurement, PID hold, self-run step tests, relay auto-tune, live VGA graph), and the headline result.

## Report contents

1. [Problem Description](Problem-Description)
2. [Background](Background)
3. [Design](Design-Overview)
   - [System Overview](Design-Overview)
   - [Fan Drive and RPM Measurement](Design-Fan-Drive-and-RPM)
   - [PID Controller and Mode FSM](Design-PID-Controller)
   - [Step Test and Auto-Tune](Design-Step-Test-and-Auto-Tune)
   - [VGA Display](Design-VGA-Display)
   - [Wind Tunnel Hardware](Wind-Tunnel-Hardware)
4. [Verification](Verification)
5. [Results](Results)
6. [Using and Extending the Project](Using-and-Extending)
7. [Conclusion](Conclusion)
8. [Citations](Citations)
