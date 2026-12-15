# Model Documentation

## 1. Overview

The project uses a combination of statistical modelling and machine learning to understand physical activity participation across London's 32 boroughs.

The modelling framework was developed to address several analytical objectives:

- Estimate the relationship between demographic characteristics and physical activity levels.
- Evaluate whether geographical differences between boroughs can be explained by demographic composition or place-related effects.
- Identify patterns in participation across different population groups.
- Examine borough-level variation while accounting for individual characteristics.
- Produce interpretable estimates that can support the forecasting framework.

The project uses individual-level survey data for propensity modelling and aggregated demographic-cell data for borough-level analysis and forecasting.

The principal modelling approaches include:

1. Ordinal Logistic Regression.
2. LightGBM.
3. Binary Logistic Regression for the forecasting framework.
4. CatBoost with SHAP for prediction and model interpretation.
5. K-Modes clustering with supervised classification.
6. Bayesian Hierarchical Ordinal Modelling.

These approaches serve different analytical purposes and should not be interpreted as interchangeable models.

---

## 2. Modelling Dataset and Target Variables

### 2.1 Individual-Level Modelling Dataset

The main propensity modelling process uses:

`Data/Processed/dataset1_individual.parquet`

This dataset contains 135,497 individual survey observations across eight annual waves and 32 London boroughs.

It includes demographic, geographical and activity-related variables, together with the final survey weight.

The individual-level dataset was used because the propensity model aims to estimate the relationship between individual characteristics and physical activity participation.

### 2.2 Aggregated Modelling Dataset

The project also uses:

`Data/Processed/dataset2_cells.parquet`

This dataset aggregates respondents into demographic cells defined by:

- Borough.
- Survey wave.
- Age group.
- Gender.
- Ethnicity group.

It contains 77 variables, including weighted activity proportions, respondent counts, participation measures and borough-level population composition variables.

The aggregated dataset supports demographic analysis, population composition modelling and borough-level forecasting.

### 2.3 Primary Activity-Level Target

The main propensity model uses a three-category ordinal outcome:

| Numeric encoding | Activity category | Weekly activity minutes |
|---|---|---|
| 0 | Inactive | 0–29 |
| 1 | Fairly Active | 30–149 |
| 2 | Active | 150 or more |

The target is derived from `MEMS7_SPORTCOUNT_A01`, which measures weekly minutes of sport and physical activity, excluding gardening.

The three categories preserve the natural ordering of physical activity participation.

### 2.4 Binary Activity Target

A separate binary target, `is_active`, is used by the forecasting framework.

It identifies whether an individual meets the 150-minute weekly activity guideline:

| Value | Definition |
|---|---|
| 0 | Does not meet the 150-minute guideline |
| 1 | Meets the 150-minute guideline |

This distinction is important: the ordinal model estimates three activity categories, whereas the forecasting engine estimates the probability of meeting the activity guideline.

---

## 3. Ordinal Logistic Regression

### 3.1 Purpose

Ordinal Logistic Regression was developed as the principal three-category propensity model.

Its purpose is to estimate the probability of an individual belonging to each physical activity category based on their demographic and geographical characteristics.

The model was selected because it offers an interpretable statistical approach while accounting for the natural ordering of the outcome categories.

### 3.2 Predictor Variables

The model uses two groups of predictors.

**Demographic features**

- Age group (`age4`).
- Gender (`gender`).
- Ethnicity (`eth5`).
- Socio-economic classification (`nssec4`).
- Education (`educ3`).
- Disability status (`Disab3`).
- BMI category (`BMIG`).

**Geographical features**

- Borough.
- Inner or Outer London classification (`inner_outer`).

The health variable was excluded because it was unavailable in the first three survey waves. Including it could have introduced an unintended relationship between missingness and survey year.

### 3.3 Model Implementation

The implementation uses two cumulative binary Logistic Regression models rather than a specialist ordinal-regression package.

The two models estimate:

1. The probability of being at least Fairly Active.
2. The probability of being Active.

The resulting probabilities are combined to derive the three activity-class probabilities:

- Probability of being Inactive.
- Probability of being Fairly Active.
- Probability of being Active.

A monotonicity constraint is applied to ensure that the estimated probability of being Active does not exceed the probability of being at least Fairly Active.

Categorical predictors are transformed using one-hot encoding. The encoder uses `handle_unknown="ignore"` and a minimum category frequency of 30.

Regularisation strength is selected using weighted validation log loss, with candidate values of:

`C = 0.05, 0.2, 1.0`

The Logistic Regression models use the `lbfgs` solver and a maximum of 2,000 iterations.

### 3.4 Survey Weighting

The ordinal propensity model incorporates the final survey weight, `wt_final`, during model training and evaluation.

Only observations with a valid activity category and a positive, non-missing survey weight are retained.

Using survey weights helps account for differences in respondent representation within the population.

### 3.5 Model Selection

Ordinal Logistic Regression was selected as the principal three-category propensity model because its predictive performance was comparable to the LightGBM benchmark while offering a simpler and more interpretable structure.

Its ability to estimate ordered activity probabilities also makes it suitable for examining differences between demographic groups.

---

## 4. LightGBM Benchmark

### 4.1 Purpose

LightGBM was implemented as a gradient-boosting benchmark against the ordinal propensity model.

The purpose was to determine whether a more flexible machine-learning approach could provide a meaningful improvement in predictive performance.

### 4.2 Model Configuration

The LightGBM model uses a multiclass classification objective with three activity categories.

The principal configuration includes:

| Parameter | Value |
|---|---:|
| Objective | Multiclass |
| Number of classes | 3 |
| Learning rate | 0.05 |
| Maximum depth | 4 |
| Number of leaves | 15 |
| Minimum child samples | 200 |
| Feature fraction | 0.8 |
| Bagging fraction | 0.8 |
| Bagging frequency | 1 |
| L2 regularisation | 5 |
| Maximum boosting rounds | 600 |
| Early stopping rounds | 40 |
| Random seed | 42 |

The model incorporates survey weights during training.

Wave 7 is used for validation and early stopping, while wave 8 is retained for final evaluation.

### 4.3 Comparison with Ordinal Logistic Regression

LightGBM provides a flexible approach capable of capturing non-linear relationships and interactions between predictors.

However, its additional complexity did not produce a substantial improvement over the ordinal model.

The comparison therefore supported the selection of Ordinal Logistic Regression as the principal three-category propensity model.

LightGBM remains an important benchmark for evaluating the predictive performance of the simpler statistical approach.

---

## 5. Borough Composition and Place Effects

### 5.1 Purpose

An important objective of the project was to understand why physical activity participation differs between London boroughs.

The analysis investigated whether these differences were primarily associated with the demographic composition of each borough or with geographical differences beyond the observed demographic characteristics.

### 5.2 Feature Ablation

Three predictor configurations were compared:

| Model configuration | Predictors |
|---|---|
| Demographics only | Age, gender, ethnicity, socio-economic classification, education, disability and BMI |
| Place only | Borough and Inner/Outer London classification |
| Demographics + Place | Combined demographic and geographical predictors |

The models were compared using the same general ordinal propensity modelling approach.

### 5.3 Evaluation

The comparison considered:

- Weighted AUC for identifying Active respondents.
- Borough-level correlation between observed and predicted activity rates.
- Borough-level mean absolute error.
- The extent to which the model reproduced differences in activity between boroughs.

This analysis helped distinguish the contribution of demographic composition from geographical effects.

### 5.4 Interpretation

Demographic composition and place-related effects provide different explanations for borough-level variation.

A borough may have a different overall activity rate because its population has a different demographic structure. Differences may also remain after accounting for observed demographic characteristics.

This distinction is important for forecasting because changes in population composition can be projected separately from behavioural or place-related differences.

---

## 6. Binary Logistic Regression for Forecasting

### 6.1 Purpose

The final forecasting framework uses a survey-weighted binary Logistic Regression model to estimate the probability of meeting the 150-minute physical activity guideline.

This is distinct from the three-category ordinal propensity model described earlier.

The binary model provides the individual-level activity propensity estimates required by the borough-level forecasting framework.

### 6.2 Target Variable

The forecasting model uses:

`is_active`

The target identifies whether an individual meets the 150-minute weekly activity guideline.

### 6.3 Predictor Variables

The forecasting model uses demographic and geographical characteristics, including:

- Age group.
- Gender.
- Ethnicity.
- Socio-economic classification.
- Education.
- Disability status.
- BMI category.
- Borough.

### 6.4 Role in the Forecasting Framework

The estimated individual-level probabilities are aggregated within borough-level demographic cells.

These probabilities are then combined with projected demographic composition and estimated behavioural trends to calculate future borough-level participation rates.

The model therefore provides the propensity component of the wider forecasting framework rather than independently extrapolating future activity rates.

---

## 7. CatBoost and SHAP

### 7.1 Purpose

CatBoost was explored as a gradient-boosting approach for individual-level prediction.

It can model non-linear relationships and interactions between predictor variables and is designed to work effectively with categorical features.

### 7.2 Model Interpretation

SHAP (SHapley Additive exPlanations) was used to examine the contribution of individual predictors to model predictions.

This provides a way to understand which characteristics are associated with higher or lower predicted physical activity participation.

### 7.3 Analytical Role

The CatBoost and SHAP analysis provided an additional predictive and interpretability perspective.

It complemented the propensity modelling work by examining relationships that may not be fully represented by simpler statistical models.

It was not the selected principal model for the final forecasting framework.

---

## 8. K-Modes Clustering and Supervised Classification

### 8.1 Purpose

K-Modes clustering was explored to identify groups of respondents with similar categorical demographic and activity characteristics.

Unlike supervised classification, clustering does not require a predefined outcome variable.

### 8.2 Clustering Approach

K-Modes is suitable for categorical data because it uses category frequencies and matching dissimilarity rather than the numerical distance measures commonly used in K-Means clustering.

The approach was used to explore demographic segmentation and identify groups with similar characteristics.

### 8.3 Supervised Classification

The resulting cluster assignments were subsequently used as targets for supervised classification.

Random Forest and Gradient Boosting classifiers were explored to assess how reliably cluster membership could be predicted from respondent characteristics.

### 8.4 Analytical Role

This analysis provided an additional segmentation perspective on the population.

It helped explore whether respondents could be grouped into distinguishable demographic and participation profiles.

The clustering and classification approach was complementary to the main propensity and forecasting models.

---

## 9. Bayesian Hierarchical Ordinal Modelling

### 9.1 Purpose

A Bayesian Hierarchical Ordinal Model was developed to investigate activity-level differences while accounting for geographical variation between boroughs.

The model treats physical activity level as an ordered categorical outcome.

### 9.2 Model Structure

The model incorporates:

**Fixed effects**

- Age group.
- Gender.
- Ethnicity.
- Disability status.
- Education level.
- Survey year.

**Random effects**

- Borough-level variation across the 32 London boroughs.

Health was excluded because its availability was inconsistent across the survey waves.

The hierarchical structure allows the model to account for observed respondent characteristics while estimating residual variation between boroughs.

### 9.3 Bayesian Inference

PyMC was used for Bayesian inference, with Markov Chain Monte Carlo (MCMC) sampling.

The model used two MCMC chains, with 200 tuning iterations and 200 posterior draws per chain.

ArviZ was used to assess sampling diagnostics, including convergence and potential sampling problems.

### 9.4 Analytical Role

The Bayesian model provided a complementary statistical perspective on geographical variation and uncertainty.

It allowed the project to examine whether borough-level differences remained after accounting for the observed demographic characteristics.

It was not the principal forecasting model.

---

## 10. Model Evaluation

Model evaluation considered both individual-level classification performance and the ability to reproduce borough-level participation patterns.

### 10.1 Classification Metrics

The principal propensity model and LightGBM benchmark were evaluated using survey-weighted metrics.

| Metric | Purpose |
|---|---|
| Weighted Accuracy | Proportion of correctly classified observations, accounting for survey weights |
| Weighted Ordinal MAE | Measures the average distance between predicted and actual ordered activity categories |
| Weighted Multiclass Log Loss | Evaluates the quality of predicted class probabilities |
| Weighted AUC (Active) | Measures the ability to distinguish Active respondents from the other activity categories |

The weighted AUC uses the probability of belonging to the Active category.

### 10.2 Borough-Level Calibration

Individual-level classification performance alone does not establish whether a model can reproduce geographical differences.

The project therefore compared observed and predicted weighted activity rates across boroughs.

The evaluation considered:

- Borough-level observed and predicted active proportions.
- Mean absolute error between observed and predicted borough rates.
- Correlation between observed and predicted borough activity rates.
- The extent to which the model reproduced the variation between boroughs.

This was particularly important because the forecasting framework aims to produce borough-level estimates.

### 10.3 Feature Ablation

Feature ablation was used to examine the contribution of demographic and geographical predictors.

The three configurations were compared to assess how much borough-level variation could be reproduced using demographics alone, place-related variables alone, or both combined.

### 10.4 Forecasting Evaluation

The forecasting framework was evaluated separately from the individual-level propensity model.

The main forecasting metrics included:

- Mean Absolute Error (MAE).
- Forecast skill relative to a persistence benchmark.
- Coverage of forecast uncertainty intervals.

The forecasting evaluation is described in greater detail in `05_Forecasting_Framework.md` and `06_Results_and_Evaluation.md`.

---

## 11. Model Validation Strategy

### 11.1 Temporal Holdout

A chronological split was used for the principal three-category propensity model.

| Dataset | Survey waves | Purpose |
|---|---|---|
| Training | Waves 1–6 | Model fitting |
| Validation | Wave 7 | Model selection and tuning |
| Test | Wave 8 | Final unseen evaluation |

This approach avoids randomly mixing observations from different survey years and provides a more realistic assessment of performance on later survey data.

### 11.2 Rolling-Origin Backtesting

The forecasting framework was also evaluated using rolling-origin backtesting.

At each forecast origin, the forecasting procedure was run using only the survey data available up to that point.

The resulting forecast was compared with the observed borough-level activity rates in the target wave.

This approach evaluates the complete forecasting procedure rather than only the individual-level propensity model.

### 11.3 Forecasting Baselines

Two benchmarks were used:

**Persistence baseline**

Assumes that each borough's latest observed activity rate remains unchanged.

**Drift baseline**

Assumes that each borough continues following its previously observed linear trend.

Forecast performance was compared with the persistence benchmark using a skill score:

\[
Skill = 1 - \frac{MAE_{\text{model}}}{MAE_{\text{benchmark}}}
\]

A positive skill score indicates that the forecasting approach achieved a lower MAE than the persistence baseline.

---

## 12. Model Selection and Overall Roles

The project uses different modelling approaches for different analytical purposes.

| Model | Main purpose | Role in the project |
|---|---|---|
| Ordinal Logistic Regression | Estimate three ordered activity categories | Principal three-category propensity model |
| LightGBM | Compare predictive performance with the ordinal model | Gradient-boosting benchmark |
| Binary Logistic Regression | Estimate probability of meeting the 150-minute guideline | Propensity component of the final forecasting engine |
| CatBoost with SHAP | Prediction and interpretation | Complementary machine-learning analysis |
| K-Modes | Identify categorical population segments | Exploratory segmentation |
| Random Forest and Gradient Boosting classifiers | Predict cluster membership | Complementary classification analysis |
| Bayesian Hierarchical Ordinal Model | Examine activity differences and borough variation | Complementary statistical analysis |

The ordinal propensity model was preferred over LightGBM for the three-category modelling task because it offered comparable predictive performance with greater simplicity and interpretability.

The binary Logistic Regression model serves a separate purpose within the final forecasting engine.

The other modelling approaches provide additional perspectives on prediction, segmentation, interpretation and geographical variation.

---

## 13. Modelling Limitations

Several limitations should be considered when interpreting the modelling results.

### 13.1 Repeated Cross-Sectional Data

The survey contains different respondents in each wave. The models therefore estimate population-level relationships rather than individual behavioural transitions over time.

### 13.2 Limited Temporal Coverage

Only eight annual survey waves are available. This limits the historical information available for estimating temporal relationships and future trends.

### 13.3 Changing Survey Coverage

Some demographic and participation measures changed across survey years. Variables with inconsistent availability require careful treatment during model development.

### 13.4 Model Interpretability

More complex machine-learning models can capture non-linear relationships but may be less straightforward to interpret than statistical approaches.

The project therefore considers interpretability alongside predictive performance when selecting models for the forecasting framework.

### 13.5 Geographical Variation

Observed borough differences may reflect factors not fully captured by the available demographic predictors.

The borough-level analysis should therefore be interpreted as an examination of observed associations rather than proof of causal geographical effects.

### 13.6 Forecast Uncertainty

The forecasting framework depends on assumptions about future demographic composition and behavioural trends.

Longer-term projections should therefore be interpreted as scenarios rather than certain predictions.

---

## 14. Summary

The project combines statistical modelling, machine learning, clustering and Bayesian analysis to investigate physical activity participation across London.

Ordinal Logistic Regression provides the principal three-category propensity model, with LightGBM used as a predictive benchmark.

A separate survey-weighted binary Logistic Regression model provides the activity propensities used by the final forecasting engine.

CatBoost with SHAP, K-Modes clustering and Bayesian Hierarchical Ordinal Modelling provide complementary perspectives on prediction, population segmentation, model interpretation and borough-level variation.

Together, these approaches support an interpretable analytical framework for understanding differences in physical activity participation across demographic groups and London boroughs.

