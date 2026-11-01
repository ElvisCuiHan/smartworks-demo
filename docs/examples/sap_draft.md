# Statistical analysis plan excerpt

## Version and scope

This draft is linked to design object `smartworks-chronic-pain-v1` (SHA-256 `ca1ba36837eb4545e0544be54563d1c834a58af4c9f4789573239d1966f427b1`), protocol `synthetic-protocol-v1.0`, and SMARTWorks `0.2.0`. It covers the synthetic chronic-pain reproducibility example and is not validated for operational clinical-trial use.

## Analysis population

All randomized participants with observed stage eligibility and week-24 outcomes, analyzed according to their randomized SMART path.

## Primary estimand and analysis

The primary estimand is mean week-24 preference-weighted utility under each embedded dynamic treatment regime. Regime values are estimated with inverse-probability-weighted embedded-regime mean estimator using the known sequential randomization probabilities. Uncertainty is summarized by a 95 percent percentile nonparametric bootstrap interval using 200 resamples. The pre-specified contrast is difference between the regime with the highest estimated value and each alternative regime.

## Supporting analysis

The supporting analysis is a stage-2 linear q-learning model with treatment interactions for baseline pain and preference weight. This model is diagnostic and does not replace the randomized embedded-regime comparison.

## Missing data and sensitivity analysis

No missing outcomes are generated in the synthetic example; an operational analysis requires a separately specified missing-data estimand and sensitivity analysis. The release example therefore does not claim operational missing-data robustness.

## Reproducible result linkage

For seed `2026`, the regime with the highest estimated value is **digital coaching -> if non-response: switch to combined behavioral care**. All regime estimates, bootstrap intervals, Q-learning coefficients, and compatibility counts are stored in `dtr_analysis.json`. A statistician must review this generated text before any substantive use.
