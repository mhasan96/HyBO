# Method

[Back to project](../README.md)

## Task definitions

The regression experiment predicts engine **RPM** from the remaining operating and emission measurements. Binary classification merges Rich Mixture, Lean Mixture, and Low Voltage into Fault (1), with No Fault as 0. Multiclass classification retains the four separate conditions. Regression is evaluated with error metrics and R²; classification is evaluated with accuracy, precision, recall, and F1.

## Preparation

Our preprocessing includes integrity checks and missing-value removal, a train/test split, Z-score outlier handling (threshold 3), VIF-based multicollinearity analysis (threshold 10), scaling, power transformations (Box-Cox or Yeo-Johnson), and PCA retaining **95% of variance**. We also use nonlinear feature transformations for the regression baselines. Tree models do not require Gaussian inputs or linear relationships; these steps describe the study's preprocessing choices.

For classification, **SMOTE is applied only to training data**. Test examples remain unchanged. Preprocessing must be fitted within training folds to prevent leakage. Exact feature lists and fitted pipelines will need to accompany the code release.

## Ensemble

| Component | Role |
| --- | --- |
| XGBoost | Boosted trees capturing nonlinear interactions |
| LightGBM | Histogram-based gradient boosting with leaf-wise growth |
| CatBoost | Complementary gradient-boosted tree learner |
| Random Forest | Bagged trees providing a different error profile |
| Stacking stage | Learns from base-model predictions; Ridge final estimator in regression Algorithm 1 |

Random Forest combines bagged trees, while the other three base models use boosting. For RPM regression, Ridge stacking combines their predictions. The overview diagram labels the combination stage as weighted averaging; the regression method uses stacking. Classification aggregation details will need to accompany the code release.

## Optimizer comparison

BO-GP uses a Gaussian-process surrogate to guide hyperparameter search. TPE models promising and less promising configurations; PSO searches with a population of candidate configurations. Each is evaluated as a separate tuning strategy.

| Learner | Search range |
| --- | --- |
| XGBoost | learning rate 0.01–0.2; depth 3–10; estimators 100–1000 |
| CatBoost | learning rate 0.01–0.2; depth 4–10; iterations 200–1000 |
| LightGBM | learning rate 0.01–0.2; depth 3–10; leaves 20–100 |
| Random Forest | trees 100–1000; depth 5–15 |

BO-GP uses fewer than 40 search evaluations, compared with roughly 70 for TPE and over 100 for PSO. The general regression protocol uses 10-fold CV, while Algorithm 1 specifies **n_iter=32, cv=3, random_state=42**. The relationship between these CV stages needs clarification in the experiment configuration.

## Explainability

- **LIME:** explains individual regression predictions by approximating the model locally and showing how sensor measurements contribute.
- **ELI5:** shows feature contributions and a bias term for an individual prediction. This is a local explanation, not a dataset-wide feature ranking.
- **t-SNE:** projects the features into two dimensions to inspect class overlap. Settings are perplexity 30, learning rate 200, and 1,000 iterations. The projection helps visualize the data but does not explain the physical causes of classification errors.

## Next steps

Multi-engine evaluation, temporal fault progression, compact edge variants, recalibration for new sensor modalities, and uncertainty-aware interpretation are future work. Deployment trials and operational savings remain to be evaluated.
