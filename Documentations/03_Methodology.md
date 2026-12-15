# Methodology

## 1. Overview

The project follows a structured modelling and forecasting workflow to examine physical activity participation across London's 32 boroughs using eight waves of the Sport England Active Lives Adult Survey.

The methodology combines data harmonisation, exploratory analysis, feature engineering, statistical modelling, machine learning and population-level forecasting. The overall objective is to develop an interpretable framework that can examine participation patterns and estimate how physical activity may change as population composition and behaviour evolve.

The workflow consists of five main stages:

1. Data preparation and harmonisation.
2. Exploratory data analysis.
3. Feature engineering.
4. Statistical and machine learning modelling.
5. Forecasting and scenario analysis.

The methodology also incorporates time-based validation to assess how well the models generalise to later survey waves.

## 2. Overall Project Workflow

### Stage 1: Data Preparation and Harmonisation

The eight annual survey files were combined into a single harmonised dataset.

The preparation process included:

- Standardising variable names and definitions across survey years.
- Harmonising borough identifiers using permanent ONS GSS codes.
- Handling missing and sentinel values.
- Resolving inconsistencies in demographic and activity-related categories.
- Assessing differences in question availability across survey waves.

The resulting dataset contained 135,497 respondents across 32 London boroughs and 610 variables.

### Stage 2: Exploratory Data Analysis

Exploratory Data Analysis (EDA) was conducted to understand the distribution of physical activity across London and identify potential data-quality issues.

The analysis examined:

- Activity-level distributions across survey years.
- Differences in participation between boroughs.
- Demographic patterns in physical activity.
- Changes in volunteering and other participation measures.
- Missingness and differences in survey coverage.

Population survey weights were used for weighted descriptive analysis.

### Stage 3: Feature Engineering

The harmonised dataset was transformed into model-ready datasets.

The main outcome, Activity Level, was represented as an ordered three-category variable:

| Category | Activity minutes per week |
|---|---:|
| Inactive | 0–29 |
| Fairly Active | 30–149 |
| Active | 150 or more |

Demographic variables were consolidated into consistent categories, including age, gender, ethnicity, disability, socio-economic classification and education.

Smaller datasets were created according to the requirements of the different modelling approaches.

### Stage 4: Modelling

Four complementary modelling approaches were developed:

- CatBoost with SHAP for individual-level prediction and interpretation.
- Ordinal Logistic Regression, benchmarked against LightGBM, for the principal propensity model.
- K-Modes clustering with supervised classification for demographic segmentation.
- Bayesian Hierarchical Ordinal Modelling for examining borough-level variation.

Each approach addressed a different analytical objective.

### Stage 5: Forecasting and Scenario Analysis

The selected ordinal logistic propensity model was integrated with projected demographic composition and estimated behavioural trends.

This enabled the project to:

- Estimate future activity participation.
- Generate borough-level and London-wide forecasts.
- Separate population-composition effects from behavioural changes.
- Examine alternative long-term scenarios.
- Assess forecast uncertainty.

The forecasting framework was applied where the available survey coverage and evidence supported reliable estimation. Other outcomes were analysed descriptively.

## 3. Data Preparation and Quality Checks

The raw survey files could not be used directly because variable definitions, coding schemes and question availability changed across survey years.

A structured preparation process was therefore applied before modelling.

### 3.1 Data Harmonisation

The eight survey waves were aligned using their accompanying data dictionaries and metadata.

The main harmonisation activities included:

- Identifying corresponding variables across survey waves.
- Standardising variable names and categories.
- Mapping different local-authority identifiers to permanent ONS GSS codes.
- Aligning demographic categories where definitions were comparable.
- Retaining information about question availability across years.

This ensured that observations from different survey waves could be compared using a consistent geographical and analytical structure.

### 3.2 Missing-Value Treatment

The survey uses negative values to represent different types of missing or non-applicable responses.

Recognised sentinel values were converted to `NaN` rather than being treated as numerical observations.

Missingness was assessed rather than automatically imputed. This was important because some missing values resulted from survey routing or questions that were introduced in later waves.

One additional invalid value identified in the team-sport duration variable was also replaced with a missing value.

### 3.3 Cross-Year Consistency Checks

Cross-year checks were performed on demographic and activity-related variables.

Where category labels changed but the underlying meaning remained consistent, common coding was retained. Where categories differed, recoding was applied where appropriate.

For example, an additional NSSEC5 category used in earlier waves was mapped to the later equivalent category to improve consistency.

Question availability was also considered when selecting variables for modelling. Measures with restricted temporal coverage were not automatically treated as comparable across all eight waves.

### 3.4 Data Quality Assessment

The preparation process examined:

- Merge integrity across survey waves.
- Borough coverage and geographical consistency.
- Missing-value patterns.
- Sentinel-code contamination.
- Cross-year consistency of variable definitions.
- Distributional plausibility of key variables.

These checks helped establish whether the combined dataset was suitable for exploratory analysis and subsequent modelling.

## 4. Exploratory Data Analysis

EDA was conducted to understand the main patterns in physical activity participation and identify potential issues affecting the modelling process.

The principal EDA notebook was:

`EDA/02_Weighted_Population_EDA.ipynb`

### 4.1 Weighted Activity-Level Analysis

The distribution of activity levels was examined across survey years using the final survey weight, `wt_final`.

Weighted frequency calculations were used to estimate the population distribution across the three activity categories.

The analysis examined changes in the proportions of:

- Inactive adults.
- Fairly Active adults.
- Active adults.

This provided an overview of changes in participation over the eight-year period.

### 4.2 Borough-Level Analysis

Physical activity levels were compared across London's 32 boroughs.

The analysis examined:

- Borough-level activity distributions.
- Differences in the proportion of active adults.
- Relative rankings of boroughs.
- Geographical variation in participation.

Population-weighted borough estimates were used to support comparisons between areas.

### 4.3 Demographic Analysis

The EDA examined participation patterns across demographic characteristics, including:

- Gender.
- Ethnicity.
- Age.
- General health.
- Disability status.
- Education.

The analysis helped identify demographic groups with different levels of participation and provided an initial understanding of the importance of population composition.

### 4.4 Volunteering and Other Participation Measures

Volunteering participation was examined across survey years where the relevant measures were available.

Additional analysis considered differences in participation across activity types and settings.

These measures were interpreted in the context of their survey coverage and changes in question availability.

### 4.5 Key Findings from EDA

The exploratory analysis identified three important characteristics of the data:

1. Physical activity varied considerably across demographic groups, particularly by age, socio-economic classification and disability status.
2. Participation varied between survey years, including disruption during the COVID-19 period.
3. Borough-level differences remained even after considering observed demographic characteristics.

These findings informed the selection of modelling approaches and supported the development of a framework that considers both population composition and geographical variation.

## 5. Feature Engineering

Feature engineering transformed the harmonised master dataset into smaller datasets suitable for the different modelling approaches.

### 5.1 Activity-Level Target

The main outcome was represented using three ordered activity categories:

| Numeric encoding | Category |
|---:|---|
| 0 | Inactive |
| 1 | Fairly Active |
| 2 | Active |

The primary activity-level target was derived from `MEMS7_SPORTCOUNT_A01`, which records weekly minutes of sport and physical activity, excluding gardening. The three categories were created using the thresholds shown above. The separate variable `MEMS7_ALL`, which includes gardening, was retained for sensitivity analysis rather than defining the primary target.

The categories preserve the natural ordering of physical activity participation.

The binary 150-minute activity-guideline outcome was also used for prediction tasks that required a binary target.

### 5.2 Demographic Features

Demographic variables were consolidated into consistent categories across survey waves.

The predictor groups included:

- Age group.
- Gender.
- Ethnicity.
- Disability status.
- Socio-economic classification.
- Education.
- Borough identity.

The variables included in each model depended on the analytical objective and the availability of the relevant survey measures.

### 5.3 Model-Specific Datasets

Rather than using the entire 610-variable master dataset for every model, smaller model-specific datasets were created.

This reduced unnecessary complexity and ensured that each modelling approach used variables relevant to its prediction task.

## 6. Modelling Framework

Four complementary modelling approaches were developed to examine physical activity from statistical and machine learning perspectives.

### 6.1 CatBoost with SHAP

CatBoost was used as a gradient-boosting approach for individual-level prediction.

It can model non-linear relationships and interactions between predictors and is designed to handle categorical variables effectively.

SHAP (SHapley Additive exPlanations) was used to examine the contribution of individual predictors to model predictions.

This approach provided an interpretable view of the characteristics associated with physical activity participation.

### 6.2 Ordinal Logistic Regression

Ordinal Logistic Regression was used as the principal propensity model within the forecasting framework.

The model represents Activity Level as an ordered outcome:

\[
Y_i \in \{0,1,2\}
\]

where:

- 0 = Inactive.
- 1 = Fairly Active.
- 2 = Active.

The implementation uses two cumulative binary logistic regression models to estimate:

- The probability of being at least Fairly Active.
- The probability of being Active.

These probabilities are combined to derive the three class probabilities: Inactive, Fairly Active and Active. A monotonicity constraint is applied to ensure that the estimated probability of being Active does not exceed the probability of being at least Fairly Active.

The models use respondent demographic and geographical characteristics, with survey weights incorporated during training. Regularisation strength is selected using weighted validation log loss.

This approach preserves the ordering of the activity categories while providing an interpretable alternative to more complex machine-learning models.

Its main advantage is interpretability. It provides an understandable relationship between demographic characteristics and the probability of belonging to different activity categories.

The model was selected as the principal propensity model because its predictive performance was comparable to LightGBM while offering a simpler and more interpretable structure.

### 6.3 LightGBM

LightGBM was used as a gradient-boosting benchmark against Ordinal Logistic Regression.

It builds an ensemble of decision trees sequentially, with each tree contributing to the overall prediction.

The method can capture non-linear relationships and interactions between demographic, temporal and other predictor variables.

Its predictive performance was compared with the ordinal logistic model to assess whether the additional flexibility produced a meaningful improvement.

### 6.4 K-Modes Clustering and Classification

K-Modes clustering was used to identify groups of respondents with similar categorical demographic and activity characteristics.

Unlike supervised learning, clustering does not require a predefined outcome variable.

The resulting clusters were subsequently used as targets for supervised classification.

Random Forest and Gradient Boosting classifiers were applied to assess how reliably cluster membership could be predicted from respondent characteristics.

This approach provided an additional population-segmentation perspective rather than serving as the main forecasting model.

### 6.5 Bayesian Hierarchical Ordinal Model

A Bayesian Hierarchical Ordinal Model was developed to examine activity-level differences while accounting for borough-level variation.

The model represents Activity Level as an ordered categorical outcome.

Its structure includes:

- Fixed effects for observed respondent characteristics.
- A borough-level random effect to account for geographical variation.
- Ordered thresholds representing the boundaries between activity categories.

The hierarchical structure allows the model to account for individual-level characteristics while examining residual differences between boroughs.

PyMC was used for Bayesian inference, with Markov Chain Monte Carlo (MCMC) sampling. ArviZ was used for convergence diagnostics.

This model provided a complementary statistical perspective on geographical variation and uncertainty.

## 7. Survey Weighting

The Active Lives Survey provides final survey weights to account for the survey sampling design.

The final survey weight, `wt_final`, was used for weighted descriptive analysis and incorporated into modelling approaches where supported.

A general weighted loss can be expressed as:

\[
L = \sum_{i=1}^{n} w_i \ell(y_i,\hat{y}_i)
\]

where:

- \(w_i\) represents the survey weight for respondent \(i\).
- \(y_i\) represents the observed outcome.
- \(\hat{y}_i\) represents the model prediction.
- \(\ell\) represents the loss function.

The use of survey weights helps ensure that population-level estimates account for differences in respondent representation.

The specific implementation of weighting depends on the modelling method.

## 8. Model Evaluation

Model evaluation used metrics appropriate to the prediction task.

### 8.1 Classification Metrics

The following metrics were considered:

| Metric | Purpose |
|---|---|
| Accuracy | Proportion of correctly classified observations |
| Precision | Reliability of positive predictions |
| Recall | Proportion of actual positive cases identified |
| F1-score | Harmonic mean of precision and recall |
| AUC | Ability to distinguish between positive and negative cases |
| Log Loss | Quality of predicted probabilities |

### 8.2 Forecasting Metrics

For continuous forecasting outputs, the following metrics were used:

**Mean Absolute Error (MAE)**

\[
MAE = \frac{1}{N}\sum_{i=1}^{N}|y_i-\hat{y}_i|
\]

MAE measures the average absolute difference between observed and predicted values.

**Root Mean Squared Error (RMSE)**

\[
RMSE = \sqrt{\frac{1}{N}\sum_{i=1}^{N}(y_i-\hat{y}_i)^2}
\]

RMSE places greater emphasis on larger prediction errors.

The evaluation metrics were selected according to the type of model output and its analytical purpose.

## 9. Model Validation

A time-based validation strategy was used because the survey observations are collected across consecutive annual waves.

Random train-test splitting was not used for the principal temporal validation because it could allow information from later survey years to influence predictions for earlier periods.

### 9.1 Temporal Holdout

The propensity-model evaluation used a chronological three-way split:

| Dataset | Survey waves | Purpose |
|---|---|---|
| Training | Waves 1–6 (2015–16 to 2020–21) | Model fitting |
| Validation | Wave 7 (2021–22) | Model selection and tuning |
| Test | Wave 8 (2022–23) | Final unseen evaluation |

The validation wave was used to select the regularisation strength for the ordinal logistic model and tune the LightGBM benchmark. The final survey wave was retained as an unseen test set to assess model performance on a later survey period.

This approach reduces temporal information leakage and provides a more realistic assessment of generalisation to future survey observations.

### 9.2 Rolling-Origin Backtesting

Rolling-origin backtesting was used to assess the forecasting framework across different historical forecast origins.

At each forecast origin, the model was trained using only the survey waves available up to that point and used to forecast the following wave.

The validation design included:

| Forecast origin | Training data | Forecast target |
|---|---|---|
| Wave 3 | Waves 1–3 | Wave 4 |
| Wave 6 | Waves 1–6 | Wave 7 |
| Wave 7 | Waves 1–7 | Wave 8 |

Origins forecasting into pandemic-disrupted periods were excluded from the headline assessment because unusual COVID-related conditions could distort the evaluation.

### 9.3 Forecasting Baselines

Two simple forecasting benchmarks were included.

**Persistence baseline**

Assumes that each borough's latest observed activity rate remains unchanged.

**Drift baseline**

Assumes that each borough continues following its previously observed trend.

Model performance was expressed using a skill score:

\[
Skill = 1-\frac{MAE_{\text{model}}}{MAE_{\text{benchmark}}}
\]

A positive skill score indicates that the forecasting model achieved a lower MAE than the benchmark.

## 10. Forecasting Framework

The forecasting framework combines individual-level activity propensity with projected demographic composition and behavioural trends.

Rather than extrapolating borough activity rates directly from only eight annual observations, the approach separates the factors contributing to future participation.

### 10.1 Individual-Level Propensity

The forecasting framework estimates the probability of meeting the 150-minute physical activity guideline using a survey-weighted binary Logistic Regression model.

The model uses demographic and geographical predictors, including age group, gender, ethnicity, socio-economic classification, education, disability status, BMI category and borough.

The predicted probabilities are aggregated within borough-level demographic cells and combined with projected population composition to estimate future borough-level activity participation.

This forecasting implementation is distinct from the three-category cumulative-logit model evaluated in the propensity-model comparison. The latter was used to assess the ordered activity-level outcome, whereas the forecasting engine uses the binary `is_active` outcome.

### 10.2 Population Composition Projection

Demographic composition is projected separately for each borough.

Historical demographic cell shares are modelled using linear trends on the logit scale.

Borough-specific trends are then shrunk towards the corresponding London-wide trend:

\[
\tilde{m}_{b,c}
=
\lambda m_{b,c}
+
(1-\lambda)m_{\text{London},c}
\]

where:

- \(m_{b,c}\) is the borough-specific trend for demographic cell \(c\).
- \(m_{\text{London},c}\) is the corresponding London-wide trend.
- \(\lambda\) is the shrinkage parameter.

The project uses a shrinkage value of:

\[
\lambda = 0.5
\]

The projected demographic shares are transformed back into proportions and normalised so that the shares within each borough sum to one.

This approach reduces the risk of unrealistic long-term projections based on a short historical series.

### 10.3 Behavioural Trend

The behavioural effect represents changes in activity that cannot be explained by changes in demographic composition alone.

It is estimated by comparing the observed London activity rate with the rate predicted using the observed demographic composition and estimated activity propensities.

A trend is fitted to this residual using non-pandemic survey waves.

COVID-affected waves are treated separately so that the unusual disruption does not determine the long-term behavioural trend.

### 10.4 Forecasting Equation

For borough \(b\) at time \(t\), the predicted activity rate is expressed as:

\[
\hat{r}_{b,t}
=
\sum_c s_{b,c,t}p_{b,c}
+
\delta_t
\]

where:

- \(s_{b,c,t}\) is the projected population share of demographic cell \(c\) in borough \(b\).
- \(p_{b,c}\) is the estimated probability of being active for demographic cell \(c\).
- \(\delta_t\) represents the estimated behavioural trend.

The framework therefore combines:

**Projected demographic composition × Estimated activity propensity + Behavioural change**

### 10.5 Composition and Behaviour Decomposition

Changes in predicted activity are separated into two components:

**Composition effect**

Measures changes associated with shifts in the demographic structure of the population.

For example, a change in the proportion of older residents may influence the overall activity rate even if activity behaviour within each demographic group remains unchanged.

**Behaviour effect**

Measures changes in participation within demographic groups that cannot be explained by demographic composition alone.

This distinction provides a more informative interpretation of future participation changes than examining overall activity rates in isolation.

### 10.6 Forecast Aggregation and Scenarios

The main forecasting framework produces a three-year borough-level forecast with 90% uncertainty intervals. Ten-year projections are presented as alternative scenarios, reflecting different assumptions about future behavioural trends rather than a single point forecast.

Future estimates are generated at borough level using projected demographic shares and behavioural trends.

Borough-level forecasts are then aggregated to produce London-wide estimates using the corresponding population shares.

Longer-term projections are presented as scenarios because behavioural change is uncertain over a ten-year horizon.

Where survey coverage or historical evidence does not support reliable forecasting, outcomes are analysed descriptively rather than extrapolated.

## 11. Analytical Pillars

The project examines four analytical pillars.

| Pillar | Focus | Analytical approach |
|---|---|---|
| P1 | Overall physical activity participation | Activity-level modelling and forecasting |
| P2 | Demographic-specific participation | Analysis of activity differences across demographic groups |
| P3 | Indoor versus outdoor activity | Analysis of activity settings and participation patterns |
| P4 | Sport volunteering | Analysis of volunteering participation and roles |

The extent of forecasting differs across the pillars because the availability and consistency of survey measures vary.

P1 provides the principal forecasting application. P2 examines demographic differences and projected participation. P3 and P4 are treated more cautiously, with descriptive analysis used where the available evidence does not support equivalent long-term forecasting.

## 12. Methodological Limitations

The methodology is subject to several limitations.

### 12.1 Limited Temporal Coverage

The analysis uses eight annual survey waves. This limits the amount of historical information available for estimating long-term trends.

### 12.2 Repeated Cross-Sectional Data

The survey does not follow the same individuals over time. Consequently, changes in activity are interpreted at population level rather than as individual behavioural transitions.

### 12.3 COVID-19 Disruption

The pandemic introduced an unusual disruption into the observed activity patterns. The methodology treats pandemic-affected periods separately when estimating longer-term behavioural trends and assessing forecast performance.

### 12.4 Changing Survey Coverage

Some measures were introduced or modified during the study period. This limits direct comparisons and the reliability of long-term forecasts for certain outcomes.

### 12.5 Model Assumptions

The modelling approaches rely on different assumptions. The cumulative-logit implementation estimates two separate binary logistic models and applies a monotonicity constraint when deriving the three activity probabilities. The binary Logistic Regression model used in the forecasting framework assumes a linear relationship between the predictors and the log-odds of meeting the activity guideline.

The demographic projection framework assumes that historical trends provide a reasonable basis for estimating future population composition. Long-term behavioural scenarios are particularly sensitive to assumptions about future changes in participation.

### 12.6 Interpretation of Forecasts

The forecasts should be interpreted as model-based estimates under specified assumptions, rather than precise predictions of future participation.

---

## 13. Summary

The methodology combines harmonised repeated cross-sectional survey data, weighted exploratory analysis, feature engineering, statistical modelling and machine learning to develop an interpretable borough-level forecasting framework.

The principal forecasting approach uses ordinal logistic regression to estimate individual activity propensities, which are combined with projected demographic composition and behavioural trends.

Temporal holdout validation, rolling-origin backtesting and benchmark comparisons are used to assess the forecasting framework.

The resulting approach provides a structured way to examine how demographic composition, behavioural change and geographical variation may influence future physical activity participation across London.

For further details, see:

- [`01_Project_Overview.md`](01_Project_Overview.md)
- [`02_Data_Documentation.md`](02_Data_Documentation.md)
- [`04_Model_Documentation.md`](04_Model_Documentation.md)
- [`05_Forecasting_Framework.md`](05_Forecasting_Framework.md)
- [`06_Results_and_Evaluation.md`](06_Results_and_Evaluation.md)