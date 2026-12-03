# Method

[Back to project](../README.md)

## Task definitions

The regression experiment predicts engine **RPM** from the remaining operating and emission measurements. Binary classification merges Rich Mixture, Lean Mixture, and Low Voltage into Fault (1), with No Fault as 0. Multiclass classification retains the four separate conditions. These are distinct prediction problems; an RPM R² must not be used as a fault-classification accuracy.

## Preparation

The manuscript describes integrity checks and missing-value removal, a train/test split, Z-score outlier handling (threshold 3), VIF-based multicollinearity analysis (threshold 10), scaling, power transformations (Box-Cox or Yeo-Johnson), and PCA retaining **95% of variance**. It also discusses nonlinear feature transformations for regression baselines. These steps do not mean tree models intrinsically require Gaussian inputs or linear relationships.

For classification, the final manuscript explicitly restricts **SMOTE to training data**, keeping test examples unaltered. A reproducible implementation must fit transformations and resampling within training folds and apply the learned transforms to held-out data. The available documents do not provide fitted pipelines or exact retained feature lists.

## Ensemble

| Component | Role |
| --- | --- |
| XGBoost | Boosted trees capturing nonlinear interactions |
| LightGBM | Histogram-based gradient boosting with leaf-wise growth |
| CatBoost | Complementary gradient-boosted tree learner |
| Random Forest | Bagged trees providing a different error profile |
| Stacking stage | Learns from base-model predictions; Ridge final estimator in regression Algorithm 1 |

Random Forest is a bagging method, not a gradient-boosting algorithm. The final manuscript's Section 3.7 defines the regression model as stacking; the original workflow figure labels a stage "Weighted Averaging." This repository follows the explicit stacking description and preserves the original graphic without treating those terms as interchangeable. The exact classification aggregation implementation is not supplied.

## Optimizer comparison

BO-GP uses a Gaussian-process surrogate to guide hyperparameter search. TPE models promising and less promising configurations; PSO searches with a population of candidate configurations. They are compared as alternative tuning strategies, not three simultaneous inference modules.

| Learner | Reported search range |
| --- | --- |
| XGBoost | learning rate 0.01–0.2; depth 3–10; estimators 100–1000 |
| CatBoost | learning rate 0.01–0.2; depth 4–10; iterations 200–1000 |
| LightGBM | learning rate 0.01–0.2; depth 3–10; leaves 20–100 |
| Random Forest | trees 100–1000; depth 5–15 |

The prose reports 10-fold CV and fewer than 40 BO-GP evaluations (roughly 70 for TPE and over 100 for PSO). Algorithm 1 lists **n_iter=32, cv=3, random_state=42**. These settings are documented separately until experiment configurations resolve the difference.

## Explainability

- **LIME:** a local surrogate explanation of an individual regression prediction, showing directional contributions of sensor measurements.
- **ELI5:** the provided visual displays feature contributions including a bias term for a prediction. Although the final PDF caption calls it global importance, it should not be interpreted as an aggregate ranking across the full dataset without additional evidence.
- **t-SNE:** exploratory projection for multiclass feature-space structure; reported perplexity 30, learning rate 200, and 1,000 iterations. Projection overlap is suggestive, not proof that all classification errors arise from intrinsic physics.

## Future directions described in the study

Multi-engine evaluation, temporal fault progression, compact edge variants, recalibration for new sensor modalities, and uncertainty-aware interpretation are future work. A deployed monitoring application and measured operational savings are not included in this repository.
