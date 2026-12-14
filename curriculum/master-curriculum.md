# Master curriculum — baseline v1.1

Approved direction: fundamentals plus six engineering portfolio projects and career preparation. Planning baseline: 41 weeks, 8–12 hours/week (328–492 hours). This is not a deadline or a guarantee of mastery.

| ID | Weeks | Scope | Exit evidence |
|---|---|---|---|
| EE-000 | 1–5 | DC/AC analysis, transients, discrete transistor amplifiers, op-amps, active filters, digital circuits, signals, instrumentation | Independent diagnostic problems, simulation comparison, readiness review |
| EE-001 | 6–9 | STM32 board, power, clock/reset, SWD, interfaces, PCB and firmware | Reviewed design, manufactured board, documented bring-up and interface tests |
| EE-002 | 10–13 | Low-voltage buck converter, switching, magnetics, feedback, losses | Analytical and simulated design, load/line/ripple/thermal measurements |
| EE-003 | 14–18 | IMU motion acquisition, sampling, filtering, calibration and telemetry | Working prototype, reference comparisons, quantified accuracy and limitations |
| EE-004 | 19–25 | UART, I²C, SPI and three-node CAN network | Decoded captures, timing/electrical validation, fault handling and integration tests |
| EE-005 | 26–33 | DC motor identification and control; rotary inverted pendulum | Verified motor-control stage; nonlinear model, state feedback, stabilization and disturbance tests |
| EE-007 | 34–39 | Electromagnetics, transmission lines, Smith charts, matching, RF filters and PCB measurement | Reviewed RF test boards, calibrated S-parameter measurements and model comparison |
| EE-006 | 40–41 | Portfolio, resume and technical interviews | Evidence-backed project summaries and technical defense |

## Dependencies
EE-000 supports all projects. EE-001 provides reusable embedded hardware; EE-002 develops power design; EE-003 develops sensing and DSP; EE-004 develops communication and diagnostics. EE-005 integrates these where technically suitable; local real-time feedback does not depend on supervisory CAN latency.

EE-007 builds on AC analysis, complex impedance, frequency response and PCB design. Existing course IDs remain stable; EE-007 precedes final EE-006 portfolio assessment. Controls remains the primary specialization and EE-005 the controls capstone.

Controls theory is introduced early through circuit dynamics and feedback. Each module begins with prerequisite assessment; gaps may extend the schedule. Procurement, fabrication and mechanical iteration are not guaranteed to fit the baseline.

## Governance
Program Director owns curriculum coordination; dedicated course conversations provide instruction. Learner owns design decisions and implementation. Record changes with rationale and evidence. Detailed project requirements are established and reviewed at course kickoff.

## Revision record
- v1.1: Expand EE-000 from two to five weeks to include deeper active analog design; add six-week EE-007 RF project; preserve other durations and course IDs. Total baseline increases from 32 to 41 weeks. Detailed acceptance targets remain subject to course kickoff.
