# Data and evaluation

[Back to project](../README.md)

## Datasets

We use **EngineFaultDB**, an existing dataset from a C14NE engine test rig, along with two additional datasets for evaluation.

| Dataset | Source | Evaluation scope |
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

The dataset contains **14 recorded variables including RPM**. RPM is the regression target and must be excluded from the input features. The exact features retained after VIF/PCA processing will need to accompany the code release.

## Original four-condition counts

| Condition ID in dataset description | Count |
| --- | ---: |
| No Fault | 16000 |
| Fault type 1 | 10998 |
| Fault type 2 | 15000 |
| Fault type 3 | 14001 |
| Total | 55999 |

The classification task uses No Fault, Rich Mixture, Lean Mixture, and Low Voltage. The counts above use the dataset's numbered labels; the mapping between those labels and fault names needs clarification.

## Evaluation protocol

- Regression: random **70/30 train/test split** and **10-fold CV** on training data, including the two additional datasets.
- Algorithm 1: **PCA=0.95, n_iter=32, cv=3, random_state=42**, with a Ridge final stacking estimator.
- Classification: training-only SMOTE; evaluation on the original, unaltered test set; **11,200 test observations**.
- t-SNE: perplexity 30, learning rate 200, 1,000 iterations.

## Evaluation notes

1. **Classification split:** 11,200 is approximately 20% of 55,999, rather than the stated 30% regression test fraction. The exact classification split needs clarification.
2. **Cross-validation:** the general protocol uses 10-fold CV, while Algorithm 1 uses cv=3. The relationship between these stages needs clarification.
3. **Metric consistency:** some tabulated RMSE values are not the square roots of their associated MSE. For example, the untuned hybrid has MSE 3842.32 and RMSE 68.79, and TPE has MSE 4474.95 and RMSE 64.23. Raw predictions are needed to resolve these discrepancies. BO-GP's MSE 2761.01 is consistent with RMSE approximately 52.54.
4. **R² comparability:** MSE/R² combinations need to be checked using the same targets, test splits, and aggregation settings before making a definitive ranking across tables.
5. **Feature and split leakage controls:** the code release needs exact target exclusions, preprocessing settings, fold assignments, and grouping by acquisition run or engine. A random row split does not establish generalization to unseen engines or future operating periods.
6. **Additional datasets:** target definitions, feature construction, windowing, selected runs, and split files need to accompany the code release. Separate evaluations should not be presented as a single model transferred unchanged between datasets.
7. **Explainability:** ELI5 shows local feature contributions, including a bias term. LIME also explains individual predictions. Neither establishes a causal relationship between sensor measurements and faults.
8. **Compute:** qualitative resource comparisons are not a replacement for measured latency, memory, energy, and optimizer budgets on matched hardware.

These details will need to be resolved alongside the code release.
