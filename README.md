# BB84 Quantum Cryptography Simulation

Beginner Qiskit Aer simulation of BB84 QKD and eavesdropper QBER curves in `BB84_Quantum_Cryptography_simulation.ipynb`.

## What This Is
- Simulates basis matching, intercept-resend eavesdropping, and QBER vs. `0.25f` and the ~11% threshold
- Used AI mainly as a tutor
- Learning prototype, not a full QKD or hardware-calibrated implementation

![BB84 QBER simulation](Screenshot_2026-12-29-23-00-29-060_com.android.chrome-edit.jpg)

## Limitations
​
-​No finite-key analysis, error reconciliation, privacy amplification, or hardware noise
-​Watch for matched == 0 on tiny N and verify classical-bit indexing

## Future Work
-​Train an ML model to predict Eve's interception fraction f from observed values
​Add curve fitting for arbitrary/random datasets

​-Add noise/loss models and multi-trial convergence checks
