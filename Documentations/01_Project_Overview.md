# Project Overview

## 1. Project Background

Physical activity participation varies across London, with differences between boroughs and demographic groups. Understanding these differences is important for identifying inequalities in participation and supporting decisions about where interventions and resources may be most beneficial.

This project uses the **Sport England Active Lives Adult Survey** to investigate physical activity participation, volunteering and activity patterns across London. It brings together eight annual survey waves, covering **2015–16 to 2022–23**, to examine historical patterns and develop a framework for borough-level forecasting.

A key challenge is that the Active Lives Survey is a repeated cross-sectional survey: each wave contains a new sample of respondents rather than following the same individuals over time. Furthermore, survey structures, variable definitions and geographical coding changed across the years. These issues required data harmonisation and validation before the datasets could be used for modelling.

## 2. Project Aim

To develop an interpretable borough-level forecasting framework for physical activity, sport and volunteering participation across London, using harmonised Active Lives Survey data from 2015–16 to 2022–23.

The framework aims to distinguish changes associated with shifts in population demographics from changes in participation patterns within demographic groups.

## 3. Project Objectives

The project was structured around five main objectives:

1. **Data harmonisation:** Combine eight Active Lives Survey waves into a consistent dataset by addressing differences in variable definitions, category coding and geographical identifiers.

2. **Propensity modelling:** Develop a model to estimate the relationship between individual demographic characteristics and physical activity level, and compare its performance with a gradient-boosting benchmark.

3. **Composition and borough effects:** Investigate how much variation in participation between London boroughs can be explained by demographic composition and how much is associated with borough-level differences.

4. **Forecasting framework:** Combine model estimates with projected future population characteristics to distinguish demographic composition changes from changes in participation behaviour.

5. **Application across four analytical areas:** Apply the framework to overall participation, demographic differences, indoor and outdoor activity, and sport volunteering, presenting findings in a form that can support decision-making.

## 4. Analytical Pillars

The analysis covers four areas:

| Pillar | Analytical area | Focus |
|---|---|---|
| P1 | Overall physical activity participation | Understand activity levels across London and develop borough-level participation forecasts. |
| P2 | Demographic-specific participation | Examine differences in activity levels across demographic groups and understand how population composition may influence future participation. |
| P3 | Indoor versus outdoor activity | Investigate patterns and changes in indoor and outdoor activity participation. |
| P4 | Sport volunteering | Examine volunteering participation and differences across demographic groups. |

The project applies a cautious approach to forecasting. Where survey coverage or predictive evidence was insufficient, findings were reported descriptively rather than presented as full forecasts. In particular, indoor/outdoor activity and volunteering required more cautious interpretation because of limitations in question coverage and consistency across survey waves.

## 5. Data Scope

The project uses eight annual waves of the Sport England Active Lives Adult Survey, covering 2015–16 to 2022–23.

The final harmonised individual-level dataset contains:

- **135,497 respondents**
- **32 London boroughs**
- Eight annual survey waves
- Harmonised geographical identifiers using permanent ONS GSS codes

The analysis focuses on Greater London. The City of London was excluded because of insufficient sample size.

The project also uses aggregated borough-level and demographic datasets to support exploratory analysis, modelling and forecasting.

Further details about the data sources, preprocessing and derived datasets are provided in [02_Data_Documentation.md](02_Data_Documentation.md).

## 6. Overall Analytical Approach

The project follows a structured workflow:

1. **Data preparation and harmonisation** — standardise the eight survey waves, address inconsistencies and create a consolidated dataset.
2. **Exploratory data analysis** — assess data quality, missingness, borough coverage, cross-year consistency and population-weighted patterns.
3. **Feature engineering** — derive the activity-level target and prepare model-ready demographic variables.
4. **Machine learning and statistical modelling** — develop and evaluate modelling approaches to understand participation patterns and borough-level variation.
5. **Forecasting and scenario analysis** — combine model estimates with projected demographic composition to examine potential future participation patterns.

Detailed explanations are provided in the methodology, modelling and forecasting documentation.

## 7. Intended Application

The project is intended to provide evidence that can help London Sport, local authorities and other organisations understand:

- Differences in physical activity participation between boroughs.
- Participation inequalities across demographic groups.
- The potential influence of demographic changes on future activity levels.
- Differences between population composition effects and changes within demographic groups.
- Where the available evidence supports forecasting and where descriptive analysis is more appropriate.

The emphasis is on producing interpretable findings that can support decision-making rather than relying solely on predictive performance.

## 8. Project Scope and Limitations

The analysis is based on repeated cross-sectional survey data rather than longitudinal records of the same individuals. Consequently, observed differences between survey waves should not be interpreted as individual-level changes over time.

The eight annual waves also provide a relatively short time series for conventional borough-level time-series modelling. Changes in survey questions, variable definitions and respondent coverage create additional constraints, particularly for some activity types and volunteering measures.

Forecasts should therefore be interpreted as model-based estimates under the assumptions of the framework, rather than certain predictions of future participation.

## 9. Further Documentation

The remaining documentation is organised as follows:

| Document | Description |
|---|---|
| [02_Data_Documentation.md](02_Data_Documentation.md) | Data sources, survey waves, datasets, variables and harmonisation. |
| [03_Methodology.md](03_Methodology.md) | Data preparation, exploratory analysis and feature engineering. |
| [04_Model_Documentation.md](04_Model_Documentation.md) | Modelling approaches, evaluation and model selection. |
| [05_Forecasting_Framework.md](05_Forecasting_Framework.md) | Forecasting methodology and analytical stages. |
| [06_Results_and_Evaluation.md](06_Results_and_Evaluation.md) | Results, model evaluation, backtesting and sensitivity analysis. |
| [07_Reproducibility.md](07_Reproducibility.md) | Software requirements and instructions for reproducing the analysis. |