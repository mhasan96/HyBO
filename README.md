<div align="center">

# HyBO
### Explainable machine fault diagnosis with optimized hybrid ensembles

**Tree-based learning · Bayesian optimization · Industrial diagnostics · Explainability**

Mehedi Hasan · Aniqua Nusrat Zereen · Jia Uddin

[Method](docs/METHOD.md) · [Full results](docs/RESULTS.md) · [Figure gallery](docs/FIGURES.md) · [Data & evaluation](docs/DATA_AND_EVALUATION.md)

</div>

---

HyBO combines **XGBoost, LightGBM, CatBoost, and Random Forest** in a stacking ensemble for structured engine sensor data. The study compares **Gaussian-process Bayesian optimization (BO-GP)**, **Tree-structured Parzen Estimator (TPE)**, and **Particle Swarm Optimization (PSO)**, then examines predictions with LIME, ELI5, and t-SNE.

This repository documents *HyBO: A Hybrid Ensemble Framework with Bayesian Optimization for Explainable Machine Fault Prediction and Visualization*. It provides methods, reported results, and research figures. **The manuscript PDF and LaTeX source are not distributed here.** No publication or acceptance status is asserted.

## At a glance

| Task | Main reported result | Evaluation context |
| --- | --- | --- |
| Engine RPM regression | **R² 0.997 · MAE 39.01 · MSE 2,761.01 · RMSE 52.54** | HyBO + BO-GP on EngineFaultDB |
| Binary fault detection | **100% reported accuracy** | 11,200 test examples: 3,229 healthy / 7,971 faulty |
| Four-class diagnosis | **76% reported accuracy** | No Fault, Rich Mixture, Lean Mixture, Low Voltage |
| Additional dataset evaluations | **R² 0.940 / 0.959** | Machine Failure Prediction / CWRU Bearing, respectively |

These are study-reported values, not newly reproduced measurements or guarantees of deployed performance. The distinction between detecting a fault and identifying its type matters: Lean Mixture and Low Voltage have reported F1 scores of **0.54** and **0.51**.

![Reported architecture and optimizer comparison](assets/optimizer-results.png)

## What we developed

1. **A complementary ensemble:** combine three boosting learners with a Random Forest and a learned stacking stage; Algorithm 1 specifies a Ridge final estimator for regression.
2. **A comparative optimization study:** evaluate the hybrid with BO-GP, TPE, and PSO, alongside standalone regressors and neural/sequence-model baselines.
3. **A sensor-data preparation workflow:** integrity checks, outlier handling, scaling, multicollinearity analysis, transformations, and PCA retaining 95% variance.
4. **Separate regression and classification analyses:** predict RPM, distinguish healthy from faulty observations, and diagnose four operating conditions.
5. **An interpretation layer:** local LIME explanations, ELI5 feature contributions, and t-SNE visualization of class overlap.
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

The visualization supports inspection of class structure and overlap. It is not a separate accuracy metric or proof of physical causation.

</td></tr></table>

## Data and scope

EngineFaultDB contains **55,999 observations and 14 recorded variables**, including RPM, from a C14NE spark-ignition engine test rig. RPM is the regression target; the 14-variable dataset description must not be interpreted as 14 independent input predictors for RPM regression.

- [EngineFaultDB](https://github.com/Leo-Thomas/EngineFaultDB): primary engine dataset; credit belongs to its original creators.
- [Machine Failure Prediction](https://www.kaggle.com/datasets/shashanknecrothapa/machine-failure-predictions): additional evaluation.
- [CWRU Bearing Data Center](https://engineering.case.edu/bearingdatacenter/download-data-file): additional evaluation using the 12 kHz drive-end bearing subset.

See [data, protocol, and reproducibility notes](docs/DATA_AND_EVALUATION.md) for variables, class counts, split details, and unresolved reporting points. Raw datasets are not redistributed.

## Interpretation and limitations

The strongest demonstrated result is accurate **RPM regression in the reported dataset setting**, alongside binary fault detection. It should not be described as validated remaining-useful-life prediction or a measured reduction in factory downtime. The primary dataset comes from one engine platform; static tabular evaluation does not establish temporal forecasting or transfer to unseen engines.

Some source table entries have MSE/RMSE inconsistencies, and the prose and Algorithm 1 specify different CV settings. Values are preserved as reported, with these issues explained in the [evaluation notes](docs/DATA_AND_EVALUATION.md). The repository does not present qualitative compute labels or literature resource estimates as newly measured latency, energy, or FLOPs.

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

**Code will be available upon acceptance of the paper.** This repository currently contains research documentation and figures; training code, fitted weights, raw predictions, and experiment logs are not included. No runnable reproduction is claimed.

**Contact:** [Mehedi Hasan](https://sites.google.com/view/i-am-mehedi) · [hasanme1@msu.edu](mailto:hasanme1@msu.edu)
