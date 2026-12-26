# Findings: measured numbers

These are reported aggregate measurements from a single benchmark task.

## Public development scorer (shipped artifact: two-way least squares, rfMRI collapsed to vendor median)

The public development scorer reported an overall score of 0.4268.

| family | score | scanner removal | cross gain | subject rank | variance ratio | repeat ratio | robust |
|---|---|---|---|---|---|---|---|
| T1_GM_parcellation | 0.457 | 0.076 | 0.197 | 1.000 | 0.990 | 1.000 | 34/138 |
| dMRI_TBSS_FA | 0.447 | 0.231 | 0.417 | 0.800 | 0.804 | 1.000 | 13/48 |
| SWI_T2star | 0.411 | 0.119 | 0.140 | 1.000 | 0.867 | 1.000 | 6/14 |
| rfMRI_NodeAmplitudes | 0.393 | 0.000 | 0.000 | 1.000 | 1.000 | 1.000 | 1/21 |

All four families contributed to the **54 selected features**. Reapplying the selection criteria to the data used to choose these features gives perfect agreement by construction.

Model history on the same packet: vendor-shrunk 0.85/0.70 -> overall 0.3961, manifest 56, rfMRI family 0.251; plain unshrunk everywhere -> 0.3905, manifest 54, rfMRI 0.247; shipped (unshrunk except rfMRI collapsed to the vendor median) -> 0.4268, manifest 54, rfMRI 0.393. The development measurement that drove the rfMRI collapse: scanner-specific rfMRI offsets raise post-correction scanner R^2 above raw (they do not transfer), while the vendor-level rfMRI effect — estimated from all 8 subjects — corrects cleanly; collapsing rfMRI lifted that family's score by 0.146 and the packet overall by 0.036, changed no other family's numbers, and kept the manifest and family coverage identical. Collapsing any other family to its vendor median breaks manifest family coverage (SWI loses all qualifying features), so the collapse is rfMRI only.

The development sample held only four subjects, two per phase. The family-level estimates of scanner effects may be unstable.


## Why the dev numbers look weaker than train

- In-sample (train self-evaluation) the fit removes 0.86-0.98 of scanner partial R^2 and qualifies 188/221 features.
- Leave-one-subject-out effect estimates on train correlate 0.95-0.98 with the full fit, so the frozen offsets are stable; subject-by-scanner interaction and a small development sample are possible explanations for the gap.
- Train-vs-development scanner-effect agreement per feature: 72% of features correlate above 0.5; the rfMRI family is the main exception, and its scanner-specific offsets were dropped on that evidence.

## Simulation evidence (calibrated on train; treated as weak after calibration failed)

The simulation varied the number of subjects per phase from 7 to 10 and tested different scanner effects. It predicted roughly twice as many qualifying features as were observed on the development sample. The comparison therefore uses the observed scores.

Three earlier submissions failed outside checks. The final fit has no documented held-out verdict.

## What is unknown

- Hidden packet size, subject count per phase, and repeat layout.
- The unseen scanner's true deviation from its vendor mean.
- Whether hidden phases interact with scanners (train shows phase-A vs phase-B effect agreement of ~0.5, explainable by 4-subject fits alone; untestable with the data given).
- The cause of the earlier failed checks was not reported.
