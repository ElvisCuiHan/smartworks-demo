# Protocol and design plan

## Document control

- Design object: `smartworks-chronic-pain-v1`
- Protocol version: `synthetic-protocol-v1.0`
- Software version: `0.2.0`
- Status: synthetic reproducibility example; independent clinical and statistical review is required before operational use

## Study purpose and population

Two-stage SMART for adaptive chronic pain management evaluates adaptive intervention strategies for adults with chronic musculoskeletal pain. The synthetic example randomizes 600 participants and follows outcomes through week 24.

## Sequential design

At stage 1, all randomized participants are randomized equally between digital coaching and standard care. At week 8, response is defined as: at least 30 percent reduction from baseline pain and no unacceptable treatment burden. Responders continue maintenance. Non-responders enter stage 2 and are randomized equally between augment with clinician support and switch to combined behavioral care.

## Outcomes, preference, and estimands

The week-24 outcome components are week24_pain, week24_function. The preference variable `function_preference_weight` follows this interpretation: 0 prioritizes pain relief; 1 prioritizes physical function. Participant utility is calculated as (1 - weight) * normalized pain relief + weight * normalized physical function.

The primary estimand is: Mean week-24 preference-weighted utility under each embedded dynamic treatment regime. The primary contrast is: Difference between the regime with the highest estimated value and each alternative regime.

## Analysis planning commitments

- Analysis population: All randomized participants with observed stage eligibility and week-24 outcomes, analyzed according to their randomized SMART path.
- Primary model: Inverse-probability-weighted embedded-regime mean estimator using the known sequential randomization probabilities.
- Uncertainty: Percentile nonparametric bootstrap with 200 replicates.
- Supporting model: Stage-2 linear Q-learning model with treatment interactions for baseline pain and preference weight.
- Missing data: No missing outcomes are generated in the synthetic example; an operational analysis requires a separately specified missing-data estimand and sensitivity analysis.
