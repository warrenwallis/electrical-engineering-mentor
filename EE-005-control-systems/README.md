# EE-005 — Precision Motor Control and Rotary Inverted Pendulum

Planned flagship capstone; baseline 8 weeks subject to mechanical and hardware iteration. Stage 1: DC motor equations, identification, speed/position feedback, PID and lead/lag, measured transient response. Stage 2: rotary pendulum mechanics, nonlinear equations, linearization, controllability/observability, pole placement and LQR, embedded implementation and experimental comparison. Optional swing-up and observers after stabilization.

Keep feedback local; CAN may provide supervisory commands and telemetry. Require guards, emergency shutdown, current and travel limits before testing. No stability or performance claims until verified. Detailed requirements pending kickoff.

Build on EE-008 LTI analysis, Laplace/Z transforms, stability, sampling and frequency response. Revisit discrete-time modeling, discretization, numerical implementation and sampling effects as needed for real-time feedback.
