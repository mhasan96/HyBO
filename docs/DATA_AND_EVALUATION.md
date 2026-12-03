# Data and evaluation

[Back to project](../README.md)

## Dataset provenance

The primary dataset is **EngineFaultDB**, created by its original authors and reused in this study. The engine/test-rig acquisition description is dataset provenance, not a claim that the HyBO team collected a new engine dataset.

| Dataset | Source | Scope described in final manuscript |
| --- | --- | --- |
| EngineFaultDB | https://github.com/Leo-Thomas/EngineFaultDB | C14NE spark-ignition engine; NGA 6000 analyzer and USB-6008 acquisition; 55,999 observations |
| Machine Failure Prediction | https://www.kaggle.com/datasets/shashanknecrothapa/machine-failure-predictions | Additional regression evaluation |
| CWRU Bearing | https://engineering.case.edu/bearingdatacenter/download-data-file | Drive-end bearing subset at 12 kHz |

Dataset licenses and access conditions remain with their providers. No raw observations are redistributed here.

## Recorded engine variables

| Group | Variables |
| --- | --- |
| Intake and throttle | MAP, TPS |
| Mechanical operating measurements | Force, Power, RPM, Speed |
| Fuel consumption | L/H, L/100Km |
| Emissions | CO, HC, CO2, O2 |
| Mixture indicators | Lambda, AFR |

The source describes **14 recorded variables including RPM**. Because RPM is the regression target, a future implementation must explicitly remove it from the input matrix. The supplied materials do not establish which remaining predictors survive VIF/PCA processing.

## Original four-condition counts

| Condition ID in dataset description | Count |
| --- | ---: |
| No Fault | 16000 |
| Fault type 1 | 10998 |
| Fault type 2 | 15000 |
| Fault type 3 | 14001 |
| Total | 55999 |

The classification report names the four classes No Fault, Rich Mixture, Lean Mixture, and Low Voltage. This table preserves the manuscript's numbered distribution labels without inventing a code-to-name mapping.

## Reported evaluation protocol

- Regression: random **70/30 train/test split** and **10-fold CV** on training data in Section 3.2; the manuscript says this protocol also applies to the two additional datasets.
- Algorithm 1: **PCA=0.95, n_iter=32, cv=3, random_state=42**, with a Ridge final stacking estimator.
- Classification: training-only SMOTE; evaluation on the original, unaltered test set; Table 8 reports **11,200 test observations**.
- t-SNE: perplexity 30, learning rate 200, 1,000 iterations.

## Reporting points to resolve with a code release

1. **Classification split:** 11,200 is approximately 20% of 55,999, rather than the stated 30% regression test fraction. Do not describe the classification report as a verified 70/30 holdout.
2. **Cross-validation:** 10-fold prose and cv=3 in Algorithm 1 may refer to different stages; the documents do not fully reconcile them.
3. **Metric consistency:** some tabulated RMSE values are not the square roots of their associated MSE. For example, the untuned hybrid reports MSE 3842.32 and RMSE 68.79, and TPE reports MSE 4474.95 and RMSE 64.23. All source values are preserved, not silently corrected; raw predictions are needed to reconcile them. BO-GP's MSE 2761.01 is consistent with RMSE approximately 52.54.
4. **R² comparability:** reported MSE/R² combinations across rows should be checked against common targets, test splits, and metric aggregation before treating every table as a fully verified common-holdout ranking.
5. **Feature and split leakage controls:** publish the exact target exclusions, preprocessing fit scope, fold membership, and grouping by acquisition run/engine. A random row split does not establish generalization to unseen engines or future operating periods.
6. **Additional datasets:** provide their target definitions, feature construction/windowing, selected runs and split manifests. Separate evaluations should not be presented as a single model transferred unchanged between datasets.
7. **Explainability:** ELI5's supplied image is a contribution table containing a bias term. It does not independently establish a global importance ranking; LIME explanations are local associations, not mechanical causal tests.
8. **Compute:** qualitative resource comparisons are not a replacement for measured latency, memory, energy, and optimizer budgets on matched hardware.

These notes delimit what can be reproduced from the supplied materials. No experiment has been rerun for this documentation release.
