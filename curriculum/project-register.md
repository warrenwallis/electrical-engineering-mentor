# Project register

All targets below are preliminary educational proposals, subject to requirements review and feasibility. No measured results are available.

| ID | Project | Initial scope / acceptance direction |
|---|---|---|
| EE-001 | Custom STM32 board | 5 V input, 3.3 V rail, SWD, serial interfaces, GPIO; board bring-up and firmware tests |
| EE-002 | Buck converter | 9–15 V input, 5 V output, 2 A; nominal full-load efficiency target 90%, ripple target 50 mVpp, regulation ±2%; test conditions to be defined |
| EE-003 | Athletic motion analysis | Six-axis IMU, acquisition, filtering, cadence/repetition analysis, calibration; compare against reference |
| EE-004 | Distributed communications | Three CAN nodes; UART 115200 baud, I²C 100/400 kHz, SPI up to 10 MHz where supported, CAN 500 kbit/s, 100 Hz sampling; defined fault recovery and 24-hour test |
| EE-005 | Motor control and rotary pendulum | Motor speed/position control first; proposed 1 kHz loop, position error ≤1°, overshoot ≤5%, settling ≤1 s; pendulum stabilization ≥60 s and RMS error ≤2° under defined conditions; swing-up optional |
| EE-007 | RF impedance matching and filter design | 50 Ω nominal test environment; transmission-line coupon, matching network and band-pass filter; Smith chart design, calibrated S11/S21 measurements, return/insertion loss and bandwidth; antenna optional. Frequency, substrate, tolerance and measurement acceptance targets pending kickoff. |

Detailed test procedures, component decisions and limits require approval during each course. EE-005 motor control is an independently useful milestone even if pendulum integration is delayed.
