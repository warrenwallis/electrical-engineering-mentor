# EE-008 — Signals and Systems

Status: planned. Baseline: four weeks (weeks 6–9), 8–12 hours/week (32–48 hours). Prerequisite: EE-000 readiness/closeout and any required remediation. This is a foundational course and laboratory suite, not an additional major portfolio hardware project. Embedded systems and controls remain the primary specializations.

## Objectives
Analyze continuous- and discrete-time signals and systems independently; connect time-domain, frequency-domain and complex-domain descriptions to physical circuits, sensing, communications and control. Develop intuition before using numerical tools. Use consistent transform conventions, assumptions, units and regions of convergence (ROC).

## Syllabus and sequencing

| ID | Topic | Baseline week (course-relative) |
|---|---|---|
| SS-01 | Complex numbers, Euler's formula, differential equations | 1 |
| SS-02 | Continuous/discrete signals, periodicity, energy and power | 1 |
| SS-03 | Shifting, scaling, reversal, step and impulse functions | 1 |
| SS-04 | Linearity, time invariance, causality, memory and BIBO stability | 1 |
| SS-05 | LTI systems, impulse and step response, continuous convolution | 1 |
| SS-06 | Fourier series, harmonics and spectral representation | 2 |
| SS-07 | Continuous Fourier transform, properties and frequency response | 2 |
| SS-08 | Laplace transform, ROC, transfer functions, poles and zeros | 2 |
| SS-09 | Sampling, Nyquist-Shannon conditions, aliasing and reconstruction | 3 |
| SS-10 | Discrete-time systems, difference equations, discrete convolution and DTFT | 3 |
| SS-11 | Z-transform, ROC, poles/zeros and discrete-time stability | 3 |
| SS-12 | DFT and FFT, bin spacing, leakage, windowing and normalization | 4 |
| SS-13 | FIR/IIR filtering, frequency response and design trade-offs | 4 |
| SS-14 | Autocorrelation, cross-correlation and signal detection | 4 |

Four weeks is a planning allowance, not a mastery guarantee. Sequence and depth adapt to diagnostic results; unresolved prerequisite gaps extend the course. Transfer-function relations assume zero initial conditions where applicable; distinguish forced and natural response, and use ROC in stability and causality reasoning.

## Laboratory suite

| ID | Assignment | Evidence |
|---|---|---|
| LAB-SS-001 | Generate and manipulate continuous-time approximations and discrete signals in Python | Plots, axes, units and predicted transformations |
| LAB-SS-002 | Implement discrete convolution from scratch; compare with a library and hand calculation | Code and independent numerical checks |
| LAB-SS-003 | Construct Fourier series approximations | Coefficient derivation, harmonic plots and Gibbs discussion |
| LAB-SS-004 | Characterize RC step and approximate impulse response with a suitable short pulse | Analytical prediction, simulation, measured pulse/step and uncertainty; explain pulse approximation/scaling |
| LAB-SS-005 | Characterize frequency response of an RC circuit | Predicted, simulated and measured gain/phase with setup and instrument limits |
| LAB-SS-006 | Demonstrate sampling and aliasing | Known-frequency test signals, samples and predicted aliases |
| LAB-SS-007 | Implement DFT from scratch and compare with FFT | Code, normalization, leakage and resolution analysis |
| LAB-SS-008 | Design and implement FIR filter | Coefficients, response and independent test vectors |
| LAB-SS-009 | Design and implement IIR filter | Difference equation, pole/stability analysis and response tests |
| LAB-SS-010 | Filter real sensor data and quantify trade-offs | Appropriately sourced data, baseline comparison, noise and signal distortion metrics |

Begin in Python and low-voltage circuit simulation. Use available safe bench instruments for physical tests. If unavailable, clearly mark experimental evidence pending and coordinate a laboratory completion plan rather than claiming a simulation as a measurement. Real sensor data must be appropriate for public disclosure; private activity data is not required. Embedded filter deployment on STM32 is reinforced in EE-001/EE-003 once hardware is available.

## Assessment and exit criteria
- Diagnostic and independent problem sets before solution disclosure.
- Demonstrate signal/system classification, convolution, transform selection and derivation, ROC and stability reasoning, alias prediction and discrete filter analysis without relying on library output.
- Complete reviewed laboratory evidence with reproducible code, calculations, assumptions, plots and comparison against reference results.
- Demonstrate at least independent application (Level 3) of core concepts; practical proficiency (Level 4) is a development target where supported by implementation and validation.
- Technical defense explaining the physical meaning of results and trade-offs; record unresolved gaps privately and obtain Program Director advancement review.

Keep public deliverables technical and reviewed; private assessment scores and personal learning history remain outside this public repository. No completed labs or performance results are claimed.

## References
See [textbooks](../resources/textbooks.md) and [technical references](../resources/technical-references.md). Principal text: Oppenheim and Willsky, with Nawab, Signals and Systems.
