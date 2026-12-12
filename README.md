# Parameter Estimation and Sensitivity Analysis of an Enzyme Inhibition Model

**BENG 221: Mathematical Methods in Bioengineering, UC San Diego (Fall 2026) · Sakshi Mohta**

I fit a 6-equation Michaelis–Menten model with a competitive inhibitor to time-course concentration data. I coded a Gauss–Newton least-squares fit to estimate the rate constants, checked which parameters the data can actually identify, and reported 95% confidence intervals for the ones it can.

---

## Key results

- **The fit is stable.** 3 different starting guesses converged to the same 5 rate constants, each with a sum of squared errors (SSE) of 0.056355, in 8–10 iterations.
- **2 parameters could not be separated.** Before combining k₋₁ and k₂, the sensitivity matrix had rank 4 of 5, and the condition number of SᵀS was 9.15 × 10¹⁸. After combining them into K = k₋₁ + k₂, the rank was 4 of 4 and the condition number dropped to 2.46 × 10³.
- **3 of the 4 identifiable parameters are well constrained**, with relative error of 5.7–10.5%. k₃ is poorly constrained (90% relative error) and strongly correlated with k₁ (r = −0.993).
- **The nondimensional model matches the original** within 1.18 × 10⁻⁹.

| Parameter | Estimate | Std. error | 95% CI | Relative error |
|---|---|---|---|---|
| k₁ | 9.9873 | 0.2843 | 9.4231 – 10.5516 | 5.65% |
| K = k₋₁ + k₂ | 5.2004 | 0.1650 | 4.8730 – 5.5279 | 6.30% |
| k₃ | 1.0045 | 0.4565 | 0.0984 – 1.9106 | 90.20% |
| k₋₃ | 10.0653 | 0.5332 | 9.0071 – 11.1235 | 10.51% |

<!-- Add your figures here. Save them from the notebook into figures/ -->
![Fitted model vs. data](figures/fit_vs_data.png)
![Sensitivity ranking](figures/sensitivity_ranking.png)
![Confidence intervals](figures/confidence_intervals.png)

---

## The model

```
      k1          k2                    k3
E + S ⇄ ES  →  P + E            E + I  ⇄  EI
      k-1                               k-3
```

6 ordinary differential equations track substrate (S), free enzyme (E), the enzyme–substrate complex (ES), product (P), inhibitor (I) and the enzyme–inhibitor complex (EI):

```
dS/dt  = −k1·E·S + k−1·ES
dE/dt  = −k1·E·S + (k−1 + k2)·ES − k3·E·I + k−3·EI
dES/dt =  k1·E·S − (k−1 + k2)·ES
dP/dt  =  k2·ES
dI/dt  = −k3·E·I + k−3·EI
dEI/dt =  k3·E·I − k−3·EI
```

## Methods

1. **Equilibrium and stability.** With no inhibitor, I solved for the equilibrium with SymPy and linearized the system using the Jacobian. It has 2 negative and 2 zero eigenvalues.
2. **Parameter estimation.** I minimized the SSE between the model and the measured data with my own Gauss–Newton implementation. It uses a finite-difference Jacobian, step halving to keep the rate constants positive, and stops when the relative change in parameters falls below 10⁻⁸.
3. **Starting guesses.** My first guess came from median literature values (k_cat ≈ 10 s⁻¹, K_M ≈ 100 µM; Bar-Even et al., 2011). I tested 2 other guesses to check that the fit doesn't depend on where it starts.
4. **Sensitivity and identifiability.** I built the sensitivity matrix of dE/dt with respect to each parameter and checked its rank and condition number. Then I combined k₋₁ and k₂, which can't be separated, and ranked the remaining parameters by their normalized 2-norm.
5. **Confidence intervals.** I estimated the parameter covariance as C = σ²(SᵀS)⁻¹ from the free-enzyme residuals (n = 101 time points), then calculated standard errors, 95% intervals and the parameter correlation matrix.
6. **Nondimensionalization.** I rescaled time and every species, solved the dimensionless system, and compared it with the original solution.

**Units:** the dataset has none, so concentrations and time are in arbitrary units. To set the starting guesses, I assumed 1 concentration unit = 10 µM and 1 time unit = 1 s.

## Tools

Python · NumPy · SciPy (`solve_ivp`, BDF solver) · SymPy · pandas · openpyxl · Matplotlib

## Repository structure

```
BENG_221/
├── BENG_221_Project.ipynb      # full analysis, run top to bottom
├── data/
│   └── Project_Inhibitor_Data.xlsx   # course-provided time-course data
├── figures/                    # plots saved from the notebook
├── requirements.txt
└── README.md
```

## How to run

```bash
git clone https://github.com/sakshimohta17/BENG_221.git
cd BENG_221
pip install -r requirements.txt
jupyter notebook BENG_221_Project.ipynb
```

You can also open the notebook in Google Colab and run all cells.

## References

1. Bar-Even, A., et al. (2011). The moderately efficient enzyme: evolutionary and physicochemical trends shaping enzyme parameters. *Biochemistry*, 50(21), 4402–4410. https://doi.org/10.1021/bi2002289
2. Choi, B., Rempala, G. A., & Kim, J. K. (2017). Beyond the Michaelis–Menten equation: Accurate and efficient estimation of enzyme kinetic parameters. *Scientific Reports*, 7, 17018. https://doi.org/10.1038/s41598-017-17072-z

## Acknowledgment

This was an individual course project. I used Claude to help write parts of the code. I ran all the analyses myself and checked every result and interpretation.
