<div align="center">

# HyBO
### Explainable machine fault diagnosis with optimized hybrid ensembles

**Tree-based learning · Bayesian optimization · Industrial diagnostics · Explainability**

Mehedi Hasan · Aniqua Nusrat Zereen · Jia Uddin

[Method](docs/METHOD.md) · [Full results](docs/RESULTS.md) · [Figure gallery](docs/FIGURES.md) · [Data & evaluation](docs/DATA_AND_EVALUATION.md)

</div>

---

HyBO combines **XGBoost, LightGBM, CatBoost, and Random Forest** in a stacking ensemble for structured engine sensor data. The study compares **Gaussian-process Bayesian optimization (BO-GP)**, **Tree-structured Parzen Estimator (TPE)**, and **Particle Swarm Optimization (PSO)**, then examines predictions with LIME, ELI5, and t-SNE.

This repository documents *HyBO: A Hybrid Ensemble Framework with Bayesian Optimization for Explainable Machine Fault Prediction and Visualization*. It describes the methods and results and includes the research figures. The manuscript and LaTeX source are not included.

## At a glance

| Task | Main reported result | Evaluation context |
| --- | --- | --- |
| Engine RPM regression | **R² 0.997 · MAE 39.01 · MSE 2,761.01 · RMSE 52.54** | HyBO + BO-GP on EngineFaultDB |
| Binary fault detection | **100% reported accuracy** | 11,200 test examples: 3,229 healthy / 7,971 faulty |
| Four-class diagnosis | **76% reported accuracy** | No Fault, Rich Mixture, Lean Mixture, Low Voltage |
| Additional dataset evaluations | **R² 0.940 / 0.959** | Machine Failure Prediction / CWRU Bearing, respectively |

All results are from the study; experiments have not been rerun for this repository. Detecting a fault was easier than identifying its type: Lean Mixture and Low Voltage had F1 scores of **0.54** and **0.51**, respectively.

![Reported architecture and optimizer comparison](assets/optimizer-results.png)

## What we developed

1. **A stacking ensemble:** combine three boosting models and a Random Forest, using Ridge regression to combine their RPM predictions.
2. **Optimizer comparisons:** compare BO-GP, TPE, and PSO, and evaluate the ensemble alongside individual regressors and neural models.
3. **A sensor-data preparation workflow:** integrity checks, outlier handling, scaling, multicollinearity analysis, transformations, and PCA retaining 95% variance.
4. **Separate regression and classification analyses:** predict RPM, distinguish healthy from faulty observations, and diagnose four operating conditions.
5. **Prediction analysis:** use LIME and ELI5 to inspect feature contributions and t-SNE to visualize class overlap.
6. **Additional benchmark evaluations:** apply the framework to Machine Failure Prediction and the 12 kHz drive-end CWRU bearing subset.

## How HyBO works

```mermaid
flowchart LR
    A[Engine sensor observations] --> B[Data preparation]
    B --> C[Scaling, transformations and PCA]
    C --> D[XGBoost]
    C --> E[LightGBM]
    C --> F[CatBoost]
    C --> G[Random Forest]
    H[BO-GP / TPE / PSO] -. Hyperparameter search .-> D
    H -.-> E
    H -.-> F
    H -.-> G
    D --> I[Stacking stage]
    E --> I
    F --> I
    G --> I
    I --> J[RPM prediction]
    I --> K[Fault classification study]
    J --> L[LIME and ELI5]
    K --> M[Confusion matrices and t-SNE]
```

The regression architecture is described as stacking in the final manuscript. Its original overview graphic uses weighted-averaging terminology; see the [method notes](docs/METHOD.md) for this distinction.

<details>
<summary><strong>Original research workflow figure</strong></summary>

![Original HyBO workflow](assets/architecture.png)

</details>

## Main findings

### Regression: architecture and optimizer both matter

| Configuration | MAE | MSE | RMSE | R² |
| --- | ---: | ---: | ---: | ---: |
| Hybrid without optimizer | 48.46 | 3842.32 | 68.79 | 0.952 |
| HyBO + PSO | 54.40 | 5238.41 | 72.37 | 0.916 |
| HyBO + TPE | 43.78 | 4474.95 | 64.23 | 0.994 |
| **HyBO + BO-GP** | **39.01** | **2761.01** | **52.54** | **0.997** |

BO-GP has the lowest reported error and highest reported R² among these configurations. PSO performs worse than the unoptimized hybrid on the tabulated metrics, so optimizer tuning does not uniformly improve the ensemble. [All regression tables and downloadable CSVs →](docs/RESULTS.md)

![Optimizer learning curves](assets/optimizer-learning-curves.png)

### Classification: strong binary detection, harder fine-grained diagnosis

![Multiclass and binary confusion matrices](assets/confusion-matrices.png)

The displayed matrices show that the main confusion lies between **Lean Mixture** and **Low Voltage**. The final manuscript states that SMOTE was applied to training data only, leaving the test distribution unchanged. The 11,200-example classification report is presented separately from the stated 70/30 regression protocol; an exact classification split recipe remains to be documented with the implementation.

### Explainability and class structure

<table><tr><td width="50%" valign="top">

**LIME: individual regression explanation**

![LIME explanation](assets/lime-local-explanation.png)

Local contributions help inspect how a particular prediction depends on engine operating and emission measurements.

</td><td width="50%" valign="top">

**t-SNE: exploratory class visualization**

![Multiclass t-SNE](assets/multiclass-tsne.png)

The plot shows how the classes cluster and overlap in a two-dimensional projection.

</td></tr></table>

## Data and scope

EngineFaultDB contains **55,999 observations and 14 recorded variables**, including RPM, from a C14NE spark-ignition engine test rig. RPM is the regression target, so it is excluded from the input features.

- [EngineFaultDB](https://github.com/Leo-Thomas/EngineFaultDB): primary engine dataset; credit belongs to its original creators.
- [Machine Failure Prediction](https://www.kaggle.com/datasets/shashanknecrothapa/machine-failure-predictions): additional evaluation.
- [CWRU Bearing Data Center](https://engineering.case.edu/bearingdatacenter/download-data-file): additional evaluation using the 12 kHz drive-end bearing subset.

See [data, protocol, and reproducibility notes](docs/DATA_AND_EVALUATION.md) for variables, class counts, split details, and unresolved reporting points. Raw datasets are not redistributed.

## Interpretation and limitations

HyBO achieved its best results on **RPM regression and binary fault detection** in the evaluated data. The primary dataset comes from one engine platform. Performance on new engines, future operating periods, and remaining-useful-life prediction still needs evaluation.

Some MSE/RMSE entries and cross-validation settings differ within the paper. The tables retain the original values; the [evaluation notes](docs/DATA_AND_EVALUATION.md) explain what needs clarification. Latency, energy use, and deployment costs have not been measured here.

## Repository contents

| Location | Contents |
| --- | --- |
| [Method](docs/METHOD.md) | Ensemble design, optimization search ranges, preprocessing, interpretation |
| [Results](docs/RESULTS.md) | Complete regression comparisons, classification reports, additional datasets |
| [Data & evaluation](docs/DATA_AND_EVALUATION.md) | Dataset provenance, task definitions, protocol and reproducibility limits |
| [Figure gallery](docs/FIGURES.md) | Original research figures and captions |
| [Results CSVs](results/) | Machine-readable transcription of reported metrics |
| [Asset provenance](assets/README.md) | Figure sources and scope |

## Availability

**Code will be available upon acceptance of the paper.** This repository contains documentation, figures, and result tables. Training code, model weights, predictions, and experiment logs have not yet been released.

**Contact:** [Mehedi Hasan](https://sites.google.com/view/i-am-mehedi) · [hasanme1@msu.edu](mailto:hasanme1@msu.edu)
