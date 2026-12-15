# Forecasting Framework

## 1. Overview

The project develops a borough-level forecasting framework to estimate future physical activity participation across London's 32 boroughs.

Rather than extrapolating historical borough activity rates directly, the framework combines three main components:

1. **Individual-level activity propensity:** Estimates the probability of meeting the 150-minute physical activity guideline using demographic and geographical characteristics.
2. **Demographic composition projection:** Estimates how the population composition of each borough may change over time.
3. **Behavioural trend:** Captures changes in participation that cannot be explained by demographic composition alone.

The framework separates changes associated with population composition from changes in behaviour within demographic groups.

The main forecast covers a three-year horizon. Ten-year projections are presented as alternative scenarios rather than definitive point forecasts.

The forecasting implementation is contained in:

`Scripts/09_forecast.py`

---

## 2. Forecasting Objective

The objective is to estimate how physical activity participation may change across London boroughs as their population composition and participation patterns evolve.

The framework aims to answer three questions:

- How might changes in borough demographics influence future physical activity participation?
- How much of the observed change is associated with population composition?
- How much is associated with changes in participation behaviour?

The principal outcome is the proportion of adults meeting the 150-minute weekly physical activity guideline.

The binary outcome is represented by:

`is_active`

A value of 1 indicates that an individual meets the guideline, while 0 indicates that they do not.

---

## 3. Forecasting Architecture

The framework combines estimated activity propensity, projected demographic composition and behavioural trends.

The overall relationship can be expressed as:

**Forecast participation = Demographic composition × Activity propensity + Behavioural trend**

The three components are described below.

| Component | Purpose |
|---|---|
| Propensity | Estimates activity participation probabilities for demographic and geographical groups. |
| Composition | Projects the future distribution of demographic groups within each borough. |
| Behaviour | Estimates changes in participation not explained by demographic composition. |

The components are combined to produce borough-level participation estimates.

---

## 4. Data Used in Forecasting

### 4.1 Individual-Level Dataset

The forecasting script uses:

`Data/Processed/dataset1_individual.parquet`

The dataset contains 135,497 respondents across eight annual survey waves.

It provides the demographic, geographical, activity and survey-weight information required to estimate individual-level activity propensities.

### 4.2 Survey Weights

The final survey weight, `wt_final`, is used throughout the forecasting process.

It is used to:

- Fit the individual-level propensity model.
- Calculate observed demographic composition.
- Calculate weighted participation rates.
- Aggregate borough-level forecasts into London-wide estimates.

Only observations with a valid target, positive survey weight and valid borough identifier are retained for the forecasting process.

### 4.3 Demographic Groups

The demographic composition component uses three main dimensions:

- Age group (`age4`).
- Gender (`gender`).
- Ethnicity (`eth5`).

These variables define the demographic cells used for population composition projections.

Additional characteristics are included in the propensity model to estimate differences in activity participation within these cells.

---

## 5. Individual-Level Activity Propensity

### 5.1 Model Purpose

The forecasting framework uses a survey-weighted binary Logistic Regression model to estimate the probability of meeting the 150-minute physical activity guideline.

This is separate from the three-category ordinal propensity model evaluated in the model comparison.

### 5.2 Predictor Variables

The model uses the following demographic and geographical predictors:

| Predictor | Description |
|---|---|
| `age4` | Four-category age group |
| `gender` | Gender |
| `eth5` | Harmonised ethnicity |
| `nssec4` | Socio-economic classification |
| `educ3` | Education category |
| `Disab3` | Disability status |
| `BMIG` | BMI category |
| `borough` | Borough identifier |

The model also creates an Inner/Outer London classification during data preparation, although the final propensity feature list uses the demographic variables and borough.

Health is excluded because it is unavailable in the first three survey waves.

### 5.3 Model Fitting

Categorical predictors are transformed using one-hot encoding.

The encoder uses:

- `handle_unknown="ignore"` to accommodate previously unseen categories.
- A minimum category frequency of 30.

A Logistic Regression model is fitted using the survey weights.

The implementation uses a regularisation parameter of `C = 1.0` and a maximum of 3,000 iterations.

Unlike the temporal holdout used for the three-category propensity-model comparison, this forecasting model is fitted on the available individual-level dataset.

### 5.4 Demographic-Cell Propensities

After fitting the model, predicted probabilities are generated for individuals in the latest observed survey wave.

The predictions are aggregated within borough-level demographic cells defined by:

- Borough.
- Age group.
- Gender.
- Ethnicity.

The weighted average predicted probability within each cell becomes its estimated activity propensity.

These estimates are subsequently combined with projected demographic shares.

---

## 6. Demographic Composition Projection

### 6.1 Purpose

The composition component estimates how the distribution of demographic groups within each borough may change over time.

This is important because the overall activity rate of a borough can change even when participation behaviour within individual demographic groups remains stable.

### 6.2 Historical Population Composition

Observed demographic composition is calculated using the final survey weight, `wt_final`.

For each borough and survey wave, the weight totals are calculated for each demographic cell.

The share of a demographic cell is then calculated as:

\[
s_{b,c,t} =
\frac{W_{b,c,t}}
{\sum_c W_{b,c,t}}
\]

Where:

- \(s_{b,c,t}\) is the share of demographic cell \(c\) in borough \(b\) at time \(t\).
- \(W_{b,c,t}\) is the sum of survey weights for that cell.
- The denominator is the total survey weight across demographic cells within the borough and wave.

These shares represent the observed demographic composition of each borough.

### 6.3 Logit Transformation

Demographic shares are transformed onto the logit scale before trends are estimated.

The transformation is:

\[
logit(p) = \log\left(\frac{p}{1-p}\right)
\]

Values are clipped away from zero and one to avoid numerical problems.

This transformation allows the model to estimate trends while maintaining valid proportions after converting the projections back to the original scale.

### 6.4 Trend Estimation

Linear trends are estimated for each demographic cell using historical observations.

Two trends are considered:

1. Borough-specific demographic trends.
2. London-wide demographic trends.

Where sufficient historical observations are available, a linear trend is fitted to the logit-transformed shares.

The minimum required number of observations is six survey waves.

For cells with fewer observations, the borough-specific trend is set to zero and the latest observed logit share is used as the starting point.

### 6.5 Shrinkage Towards the London Trend

Borough-specific trends can be unstable when estimated from a relatively short historical period.

To reduce unrealistic projections, borough-specific trends are shrunk towards the corresponding London-wide trend.

The calculation is:

\[
\tilde{m}_{b,c} =
\lambda m_{b,c}
+
(1-\lambda)m_{\text{London},c}
\]

Where:

- \(m_{b,c}\) is the borough-specific trend.
- \(m_{\text{London},c}\) is the London-wide trend.
- \(\lambda\) is the shrinkage parameter.

The default value is:

\[
\lambda = 0.5
\]

This gives equal weight to the borough-specific and London-wide trends.

A value closer to zero would place greater emphasis on the London-wide trend, while a value closer to one would retain more of the borough-specific trend.

### 6.6 Normalisation

After projecting demographic shares onto the original proportion scale, the shares are normalised within each borough and future wave.

This ensures that the projected demographic-cell shares sum to one.

The resulting values provide the projected population composition used in the forecasting calculation.

---

## 7. Behavioural Trend

### 7.1 Purpose

The behavioural component captures changes in physical activity participation that cannot be explained by demographic composition alone.

For example, participation may change because of differences in behaviour within demographic groups, even when the overall demographic structure remains similar.

### 7.2 Estimating the Historical Residual

The fitted propensity model is used to estimate the expected activity rate for each observed survey wave.

The predicted and observed weighted activity rates are compared.

The residual is calculated as:

\[
\delta_t =
ObservedRate_t - PredictedRate_t
\]

Where:

- \(ObservedRate_t\) is the observed weighted activity rate.
- \(PredictedRate_t\) is the activity rate estimated by the propensity model.
- \(\delta_t\) is the behavioural residual.

The residual is expressed in percentage points.

### 7.3 Non-COVID Behavioural Trend

A linear trend is fitted to the historical residuals using non-COVID survey waves.

This provides an estimate of the underlying behavioural trend over time.

The model also calculates a separate COVID effect by comparing the observed residuals in the COVID-affected waves with the fitted non-COVID trend.

The COVID effect is therefore treated separately rather than being allowed to determine the long-term behavioural trend.

### 7.4 Behavioural Interpretation

A relatively stable residual suggests that changes in the overall activity rate may be largely associated with changes in population composition.

A changing residual suggests that participation behaviour within demographic groups may also be contributing to changes in the overall rate.

The behavioural component is therefore important for distinguishing population change from changes in participation patterns.

---

## 8. Combining the Forecast Components

### 8.1 Forecasting Equation

The borough-level forecast is calculated by combining projected demographic shares with estimated cell-level activity propensities.

The calculation is:

\[
\hat{r}_{b,t}
=
100\left(\sum_c s_{b,c,t}p_{b,c}\right)
+
\delta_t
\]

Where:

- \(\hat{r}_{b,t}\) is the forecast activity rate for borough \(b\) at time \(t\).
- \(s_{b,c,t}\) is the projected share of demographic cell \(c\).
- \(p_{b,c}\) is the estimated activity propensity for that cell.
- \(\delta_t\) is the estimated behavioural residual, in percentage points.

Where a projected cell has no corresponding estimated propensity, the implementation uses the borough-level weighted mean propensity as a fallback.

### 8.2 Baseline Anchoring

The forecasting process calculates a baseline using the latest observed demographic composition and the fitted propensity model.

The behavioural residual at the latest observed wave is used to anchor this baseline.

This is important because the propensity model's predicted activity rate may differ slightly from the observed activity rate.

Anchoring helps avoid carrying this initial difference directly into the forecast as an artificial change.

### 8.3 Composition and Behaviour Components

The framework calculates two intermediate estimates:

**Composition-only estimate**

This allows demographic composition to change while keeping the behavioural residual fixed at its latest fitted level.

**Full forecast**

This allows demographic composition to change while also continuing the estimated behavioural trend.

The two components of total forecast change are then calculated.

\[
CompositionEffect =
CompositionOnly - Baseline
\]

\[
BehaviourEffect =
FullForecast - CompositionOnly
\]

\[
TotalChange =
FullForecast - Baseline
\]

Therefore:

\[
TotalChange =
CompositionEffect + BehaviourEffect
\]

This decomposition allows the project to identify how much of the projected change is associated with demographic shifts and how much is associated with behavioural trends.

---

## 9. Forecast Horizon and Scenarios

### 9.1 Three-Year Forecast

The main forecasting framework uses a three-year horizon.

The forecast is generated for each borough using projected demographic composition and behavioural trends.

The results include:

- Latest observed baseline.
- Forecast participation rate.
- Composition effect.
- Behavioural effect.
- Total projected change.

The three-year horizon is used because the available eight annual survey waves provide limited historical information for longer-term point forecasting.

### 9.2 Ten-Year Scenarios

The project also explores three alternative ten-year scenarios.

These are scenarios rather than definitive predictions.

| Scenario | Description |
|---|---|
| Composition only | Demographic composition changes while the behavioural residual remains anchored at its latest fitted level. |
| Trend continues | Demographic composition changes and the estimated non-COVID behavioural trend continues. |
| Trend reverts (COVID-like) | Demographic composition changes while the behavioural residual is adjusted using the estimated COVID effect. |

The scenarios illustrate how different assumptions about future participation behaviour could influence long-term activity rates.

They should not be interpreted as equally likely outcomes or as precise ten-year forecasts.

---

## 10. Forecast Uncertainty

### 10.1 Bootstrap Approach

Uncertainty is assessed using bootstrap resampling.

The forecasting implementation uses 60 bootstrap replicates by default.

For each replicate:

1. Individual observations are resampled with replacement.
2. The binary propensity model is refitted.
3. Demographic-cell propensities are recalculated.
4. Historical demographic composition is recalculated.
5. Future demographic composition is projected.
6. The behavioural trend is re-estimated.
7. A forecast is generated.

The variation across bootstrap forecasts provides an estimate of sampling uncertainty.

### 10.2 Sampling Uncertainty

The standard deviation across bootstrap forecasts is calculated for each borough.

This captures variation associated with the sampled survey respondents and model estimation.

### 10.3 Process Uncertainty

Bootstrap resampling alone does not capture all uncertainty in future participation rates.

The framework therefore incorporates an additional process-uncertainty component estimated through rolling-origin backtesting.

The process standard deviation is measured using forecast errors from historical forecast origins that do not target COVID-affected waves.

### 10.4 Combined Uncertainty

Sampling and process uncertainty are combined:

\[
SD_{total} =
\sqrt{SD_{sampling}^{2} + SD_{process}^{2}}
\]

The 90% interval is calculated as:

\[
Lower = Centre - 1.645 \times SD_{total}
\]

\[
Upper = Centre + 1.645 \times SD_{total}
\]

The interval is generated for the final year of the three-year forecast horizon.

If the backtesting calibration file is unavailable, the implementation falls back to sampling uncertainty alone.

These intervals should be interpreted as model-based uncertainty estimates rather than formal guarantees of future outcomes.

---

## 11. Rolling-Origin Backtesting

### 11.1 Purpose

Rolling-origin backtesting evaluates how the forecasting framework performs when applied to historical forecast periods.

It provides an assessment of the complete forecasting process rather than only the individual-level propensity model.

The implementation is contained in:

`Scripts/17_backtest.py`

### 11.2 Backtesting Procedure

At each forecast origin:

1. Only survey waves available up to that origin are used.
2. The propensity model is fitted using the available observations.
3. Demographic composition is calculated and projected.
4. The behavioural trend is estimated.
5. The next survey wave is forecast.
6. The forecast is compared with the observed borough-level activity rates.

The default backtesting horizon is one survey wave ahead.

### 11.3 Forecast Benchmarks

Two simple benchmarks are used.

**Persistence baseline**

Assumes that each borough's latest observed activity rate remains unchanged.

\[
\hat{y}_{b,t+h}=y_{b,t}
\]

**Drift baseline**

Assumes that each borough continues following its historical linear trend.

\[
\hat{y}_{b,t+h}=y_{b,t}+h \times slope_b
\]

These benchmarks provide reference points for assessing whether the forecasting framework adds value beyond simple extrapolation.

### 11.4 Forecast Skill

Forecast performance is evaluated using Mean Absolute Error (MAE).

The skill score is:

\[
Skill =
1-\frac{MAE_{model}}{MAE_{benchmark}}
\]

Interpretation:

- Positive skill: the model performs better than the benchmark.
- Zero skill: the model performs equally well as the benchmark.
- Negative skill: the model performs worse than the benchmark.

Performance is assessed at borough level because borough-level participation is the main forecasting output.

### 11.5 COVID-Affected Forecast Origins

Forecasts targeting COVID-affected survey waves are identified separately.

These periods are excluded from the headline non-COVID assessment because unusual pandemic-related conditions could distort the evaluation of normal participation trends.

---

## 12. London-Wide Forecast Aggregation

The framework first produces estimates for individual boroughs.

London-wide estimates are then calculated by aggregating borough forecasts using the latest observed borough population weights.

This ensures that boroughs contribute to the London-wide estimate according to their relative population size rather than receiving equal weight.

The London-wide composition and behavioural effects are aggregated separately.

This allows the overall projected change to be interpreted using the same decomposition applied at borough level.

---

## 13. Forecast Outputs

The forecasting process produces several tables and visualisations.

### 13.1 Main Forecast Outputs

| Output | Description |
|---|---|
| `borough_forecast.csv` | Main borough-level forecast results |
| `borough_forecast_all_years.csv` | Borough forecasts across the projection horizon |
| `behaviour_trend.csv` | Historical observed rates, predicted rates and behavioural residuals |
| `overall_band_trend.csv` | Historical and projected activity-band trends |
| `scenarios_10yr.csv` | London-wide ten-year scenario estimates |

### 13.2 Main Visualisations

| Figure | Description |
|---|---|
| `fig11_london_forecast.png` | London-wide historical trend and forecast |
| `fig12_borough_forecast.png` | Borough-level baseline and forecast comparison |
| `fig13_decomposition.png` | Composition and behavioural effects by borough |
| `fig14_scenarios.png` | Comparison of the ten-year scenarios |
| `figX1_overall_band_trend.png` | Historical and projected activity-band trends |
| `figX2_top10_boroughs.png` | Ten boroughs with the highest forecast activity rates |
| `figX3_bottom5_boroughs.png` | Five boroughs with the lowest forecast activity rates |

### 13.3 Backtesting Outputs

The backtesting process produces:

- `backtest_by_origin.csv`
- `backtest_by_borough.csv`
- `interval_calibration.json`
- `backtest_skill.png`

The interval calibration file records the measured process uncertainty used by the forecasting script when constructing combined uncertainty intervals.

---

## 14. Forecasting Limitations

### 14.1 Limited Historical Coverage

The framework uses eight annual survey waves. This limits the amount of historical information available for estimating demographic and behavioural trends.

### 14.2 Repeated Cross-Sectional Data

The survey does not follow the same individuals over time. Changes are therefore interpreted at population level rather than as individual behavioural transitions.

### 14.3 Demographic Projection Assumptions

The composition projections assume that historical trends provide a reasonable basis for estimating future demographic shares.

Long-term projections may become less reliable if demographic patterns change substantially.

### 14.4 Behavioural Trend Assumptions

The behavioural component uses a linear trend fitted to non-COVID residuals.

Actual future behaviour may differ from this historical relationship.

### 14.5 Uncertainty

The bootstrap approach captures sampling variation, while rolling-origin backtesting provides an empirical estimate of additional forecast-process uncertainty.

However, neither method captures every possible source of uncertainty, including unexpected policy, economic or societal changes.

### 14.6 Long-Term Scenarios

The ten-year outputs are alternative scenarios rather than point forecasts.

They are intended to demonstrate the consequences of different behavioural assumptions, not to predict a single certain outcome.

---

## 15. Summary

The forecasting framework combines individual-level activity propensity, projected demographic composition and estimated behavioural trends to produce borough-level physical activity forecasts.

The binary Logistic Regression model estimates the probability of meeting the 150-minute activity guideline. These probabilities are combined with projected demographic-cell shares to calculate future participation rates.

The framework separates demographic composition effects from behavioural changes, providing a more informative explanation of projected participation patterns.

A three-year forecast is produced alongside alternative ten-year scenarios. Bootstrap uncertainty estimation and rolling-origin backtesting are used to assess forecast reliability.

The resulting framework provides an interpretable approach to examining how demographic change and participation behaviour may influence physical activity across London's boroughs.

