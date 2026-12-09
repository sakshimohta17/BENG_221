# Michaelis–Menten Kinetics with a Competitive Inhibitor

Final project for BENG 221 (UC San Diego, Fall 2026). A six-species mass-action model of an enzyme reaction with a competitive inhibitor is fit to time-course data, then analyzed for stability, identifiability, and parameter uncertainty.

## Model

E + S ⇌ ES → E + P   (k1, k-1, k2)
E + I ⇌ EI           (k3, k-3)

Six ODEs track [S], [E], [ES], [P], [I] and [EI]. Total enzyme, substrate and inhibitor are conserved.

## What the code does

| Task | Method |
|------|--------|
| Equilibrium (no inhibitor) | Solved symbolically with SymPy |
| Linearization | 4×4 Jacobian at equilibrium, eigenvalues for stability |
| Parameter estimation | Gauss–Newton least squares with step halving, BDF solver, three starting guesses |
| Sensitivity analysis | ∂(dE/dt)/∂k, rank and condition number, lumping k-1 + k2 |
| Confidence intervals | Sensitivity ODEs, covariance σ²(SᵀS)⁻¹, 95% CIs, correlation matrix |
| Nondimensionalization | Time, substrate, enzyme and inhibitor scaling |
| Extra credit | Equilibrium-approximation model, stiffness and Forward Euler stability, RK45 vs BDF, inhibitor infusion |

## Key results

- Fitted: k1 = 9.99, k-1 = 5.00, k2 = 0.20, k3 = 1.00, k-3 = 10.07 (total SSE = 0.056)
- KM ≈ 0.52 and Ki ≈ 10: the inhibitor binds about 19× more weakly than the substrate
- k-1 and k2 are not separately identifiable from [E] alone. k3 is the least certain parameter (±89%)
- The reduced Michaelis–Menten model fails here because total enzyme is not small compared with S0 + KM

## Files

- `beng221_project.py`: main analysis (Tasks 2–7)
- `Project_Inhibitor_Data.xlsx`: dataset (time + 6 species)

## Run

    pip install numpy scipy sympy pandas openpyxl matplotlib
    python beng221_project.py
    python extra_credit.py

Both scripts expect the dataset in the same folder. Figures are saved as PNG files.
