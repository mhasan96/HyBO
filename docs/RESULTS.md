# Reported results

[Back to project](../README.md)

All values below are transcribed from the final supplied manuscript, not rerun experiments. Tables 4, 5, and 7 also appear in the source archive. Lower MAE/MSE/RMSE and higher R² are preferable. See [reporting notes](DATA_AND_EVALUATION.md) before comparing them.

## Regression without optimization — Table 4

| Model | MAE | MSE | RMSE | R² |
| --- | ---: | ---: | ---: | ---: |
| LR | 68.35 | 7229.12 | 89.68 | 0.853 |
| RObust | 60.79 | 6598.23 | 85.46 | 0.868 |
| Ridge | 57.23 | 6377.68 | 80.79 | 0.875 |
| Lasso | 53.79 | 5898.12 | 70.57 | 0.892 |
| Polynomial | 48.68 | 5276.99 | 60.23 | 0.924 |
| SGD | 64.16 | 6339.97 | 82.31 | 0.864 |
| ANN | 55.23 | 5727.46 | 68.57 | 0.893 |
| RFR | 65.46 | 6261.99 | 88.23 | 0.855 |
| SVR | 69.79 | 8830.46 | 90.12 | 0.845 |
| XGBoost | 70.12 | 8873.51 | 90.57 | 0.841 |
| CatBoost | 60.35 | 6826.68 | 85.07 | 0.865 |
| LightGBM | 65.68 | 6511.23 | 84.79 | 0.873 |
| Hybrid | 48.46 | 3842.32 | 68.79 | 0.952 |

[CSV](../results/regression-unoptimized.csv)

## Optimized regression — Table 5

| Model | MAE | MSE | RMSE | R² |
| --- | ---: | ---: | ---: | ---: |
| LR with BO-GP | 59.23 | 5207.14 | 72.48 | 0.895 |
| Robust with BO-GP | 61.79 | 5351.79 | 73.17 | 0.837 |
| Ridge with BO-GP | 57.12 | 5021.39 | 70.20 | 0.912 |
| Lasso with BO-GP | 58.46 | 5309.58 | 71.61 | 0.905 |
| Poly with BO-GP | 50.79 | 4959.25 | 67.54 | 0.924 |
| SGD with BO-GP | 60.12 | 5273.64 | 72.19 | 0.915 |
| ANN with BO-GP | 63.46 | 5519.85 | 74.51 | 0.890 |
| RFR with BO-GP | 55.68 | 4837.42 | 67.38 | 0.969 |
| SVR with BO-GP | 58.35 | 5177.14 | 71.92 | 0.905 |
| XGBoost with BO-GP | 56.79 | 5073.59 | 71.05 | 0.936 |
| CatBoost with BO-GP | 55.23 | 5111.37 | 71.22 | 0.926 |
| LightGBM with BO-GP | 54.68 | 5037.94 | 70.01 | 0.922 |
| Hybrid Model with BO-GP | 39.01 | 2761.01 | 52.54 | 0.997 |
| Hybrid Model with TPE | 43.78 | 4474.95 | 64.23 | 0.994 |
| Hybrid Model with PSO | 54.40 | 5238.41 | 72.37 | 0.916 |

[CSV](../results/regression-optimized.csv)

The final manuscript Table 6 repeats a subset of these configurations as an ablation comparison. The unoptimized hybrid establishes the architecture comparison; holding the hybrid fixed while changing the optimizer examines tuning effects. PSO does not improve the unoptimized hybrid on the reported values.

## Neural and sequence-model comparisons — Table 7

| Model | MAE | MSE | RMSE | R² |
| --- | ---: | ---: | ---: | ---: |
| MLP | 60.32 | 5281.45 | 72.66 | 0.889 |
| PatchTST | 50.42 | 4602.12 | 67.84 | 0.935 |
| Informer | 48.95 | 4451.76 | 66.72 | 0.942 |
| CNN-1D | 57.24 | 5122.38 | 71.56 | 0.911 |
| BiLSTM | 54.87 | 4894.62 | 69.96 | 0.925 |
| Mamba | 46.58 | 4213.84 | 64.92 | 0.951 |
| TabSurveyor | 42.77 | 3928.17 | 62.65 | 0.967 |

[CSV](../results/regression-deep-baselines.csv)

Mamba is a selective state-space model; it is not reclassified here as an attention transformer. No external leaderboard or universal state-of-the-art claim is implied by this within-study comparison.

## Binary classification — Table 8

| Class | Precision | Recall | F1 | Support |
| --- | ---: | ---: | ---: | ---: |
| No Fault | 1.00 | 1.00 | 1.00 | 3229 |
| Fault | 1.00 | 1.00 | 1.00 | 7971 |

**Reported accuracy: 1.00 on 11,200 test examples.** This is the finite reported test result, not an expected production accuracy.

## Multiclass classification — Table 8

| Class | Precision | Recall | F1 | Support |
| --- | ---: | ---: | ---: | ---: |
| No Fault | 1.00 | 1.00 | 1.00 | 3229 |
| Rich Mixture | 1.00 | 1.00 | 1.00 | 2194 |
| Lean Mixture | 0.55 | 0.53 | 0.54 | 3020 |
| Low Voltage | 0.50 | 0.53 | 0.51 | 2757 |

**Reported accuracy: 0.76 on 11,200 test examples.** The multiclass confusion matrix has 1,433 Lean Mixture examples assigned to Low Voltage and 1,306 Low Voltage examples assigned to Lean Mixture. This concentrates the main diagnosis limitation in those two classes.

![Confusion matrices](../assets/confusion-matrices.png)

## Additional datasets — Table 9

| Dataset | MAE | MSE | RMSE | R² |
| --- | ---: | ---: | ---: | ---: |
| Machine Failure Prediction | 32.51 | 5304.21 | 72.83 | 0.940 |
| CWRU Bearing | 53.24 | 5222.95 | 72.27 | 0.959 |

These are separate dataset evaluations. They do not by themselves establish zero-shot cross-dataset transfer. The final manuscript specifies the CWRU drive-end 12 kHz subset, but exact regression targets, windowing, and split manifests for these additional experiments are not supplied.

## Resource discussion

Table 10 gives configuration summaries and qualitative compute categories. It labels the hybrid Low–Mid, with more demanding categories for neural and sequence-model alternatives. The manuscript discusses GFLOPs and model sizes, but no profiling scripts or hardware-normalized latency/energy logs accompany the supplied materials. Accordingly, this repository does not present those figures as independently measured deployment benchmarks.
