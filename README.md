# 🧪 A/B Test Analysis: Single-Page Checkout vs. Multi-Step Checkout

> A 30-day A/B test, simulated and analyzed end-to-end in Python — sized before collection, quality-checked before trusting, tested two ways, and turned into an actual ship / no-ship call.

---

## The Question

Does switching from a 3-step checkout to a single-page checkout actually increase the rate of visitors who complete a purchase — or is it just added engineering risk for no real gain?

---

## Result

| Metric | Control (3-step) | Treatment (1-page) |
|---|---|---|
| Conversion rate | 4.13% | 6.14% |
| 95% CI (Wilson) | (3.55%, 4.80%) | (5.42%, 6.94%) |

- **Relative lift: +48.7%** (bootstrap 95% CI: 22.3% to 80.8%)
- **p-value: 0.00006** (two-proportion z-test, cross-checked with Welch's t-test)
- **Achieved statistical power: 98%**
- **Recommendation: Ship it** — the result is statistically significant, practically significant, and held up consistently over the full 30 days

---

## What Makes This More Than "Run a T-Test"

Most A/B test walkthroughs start with the data already collected and jump straight to a p-value. This one does the parts that actually separate a junior analysis from a senior one:

1. **Power analysis first** — calculates the required sample size *before* simulating any data, based on the smallest lift worth the engineering cost
2. **Sample Ratio Mismatch check** — verifies the 50/50 split actually held, using a chi-square test (the same QA step Airbnb and Microsoft's experimentation platforms run by default)
3. **Cumulative conversion tracking** — watches the gap between groups stabilize over 30 days instead of trusting a single end-of-test number, to catch novelty effects or early flukes
4. **Two independent hypothesis tests** — a two-proportion z-test (the textbook-correct test) cross-checked against a two-sample t-test, confirming the result isn't an artifact of which test got picked
5. **Two confidence interval methods** — Wald and Wilson score intervals, plus a bootstrap interval for relative lift, which doesn't have a simple closed-form formula
6. **Practical vs. statistical significance** — checks the observed lift against a pre-defined "worth shipping" threshold, not just against α = 0.05
7. **Post-hoc power confirmation** — verifies the significant result isn't a lucky fluke from an underpowered test

---

## Repo Structure

```
├── ab_test_analysis.ipynb     # Full analysis notebook, fully executed
├── power_curve.png             # Step 1: sample size planning
├── daily_traffic.png           # Step 3: SRM / randomization sanity check
├── cumulative_conversion.png   # Step 4: does the effect hold over time
├── ab_test_results.png         # Step 8: final results + null distribution
└── README.md
```

---

## How to Run

```bash
pip install numpy pandas matplotlib scipy statsmodels notebook
jupyter notebook ab_test_analysis.ipynb
```
Run all cells — the notebook is fully self-contained, simulates its own data with a fixed random seed, and reproduces every number and chart above exactly.

---

## Tech Stack

`Python` · `NumPy` · `Pandas` · `SciPy` (hypothesis testing) · `statsmodels` (power analysis) · `Matplotlib`
