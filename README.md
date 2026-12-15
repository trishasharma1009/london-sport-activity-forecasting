# Forecasting Sport and Physical Activity Across London's Boroughs

An interpretable data science and forecasting project examining physical activity participation across London's 32 boroughs using eight waves of Sport England's **Active Lives Adult Survey**, covering 2015–16 to 2022–23.

The project combines data harmonisation, exploratory data analysis, statistical modelling and machine learning to investigate participation inequalities and develop borough-level forecasts.

---

## Project Overview

Physical activity participation varies across London, with substantial differences between boroughs and demographic groups. Understanding these patterns can help organisations identify inequalities, assess population-level trends and make more informed decisions about future interventions.

This project develops a data-driven framework to examine:

- Overall physical activity participation across London.
- Differences in participation between demographic groups.
- The influence of demographic composition on borough-level activity rates.
- Indoor and outdoor activity patterns.
- Sport volunteering participation.
- Potential future changes in physical activity across London.

The analysis uses eight annual waves of the Active Lives Adult Survey, creating a harmonised dataset containing **135,497 respondents across 32 London boroughs**.

The City of London was excluded because of insufficient sample size.

A key feature of the project is the separation of demographic composition effects from behavioural changes. This makes it possible to examine whether changes in participation are associated with changes in the population itself or with changes in activity patterns within demographic groups.

## Key Features

- **Data harmonisation:** Combined eight survey waves with changing variable definitions, category coding and geographical identifiers.
- **Weighted exploratory analysis:** Investigated participation patterns using survey weights.
- **Feature engineering:** Developed consistent demographic features and activity-level targets.
- **Statistical and machine learning models:** Compared ordinal logistic regression, LightGBM, CatBoost and other modelling approaches.
- **Borough-level analysis:** Examined demographic composition and geographical differences in participation.
- **Forecasting:** Developed a framework combining activity propensity estimates, projected population composition and behavioural trends.
- **Model evaluation:** Used temporal validation, rolling-origin backtesting and benchmark comparisons.
- **Scenario analysis:** Explored alternative longer-term outcomes under different behavioural assumptions.

---

## Key Results

### Model Performance

The principal three-category propensity model was Ordinal Logistic Regression, selected for its interpretability and comparable predictive performance to the LightGBM benchmark.

| Metric | Ordinal Logistic Regression | LightGBM |
|---|---:|---:|
| AUC | 0.704 | 0.707 |
| Log Loss | 0.797 | 0.794 |
| Weighted Accuracy | 67.1% | 67.4% |
| Macro F1 | 0.392 | 0.387 |

Although LightGBM achieved slightly higher AUC and accuracy, the improvement was small. Ordinal Logistic Regression was therefore selected as the principal three-category propensity model.

### Forecasting Performance

Rolling-origin backtesting assessed how well the forecasting framework performed against simpler benchmarks.

| Metric | Result |
|---|---:|
| Forecast mean absolute error | 2.74 percentage points |
| Persistence baseline MAE | 3.44 percentage points |
| Skill relative to persistence | +0.20 |
| Calibrated interval coverage | 94% |

The original sampling-based uncertainty intervals achieved approximately 53% coverage. Additional process uncertainty was incorporated to improve the calibration of the 90% intervals.

### London-Wide Forecast

The framework projects broad stability in London's overall activity levels in the near term.

By 2025–26, the projected distribution is:

| Activity Level | Projected Share |
|---|---:|
| Active | 64.9% |
| Fairly Active | 9.1% |
| Inactive | 26.0% |

The forecast decomposition identifies two opposing effects:

| Component | Effect by 2025–26 |
|---|---:|
| Demographic composition | −0.37 percentage points |
| Behavioural change | +0.69 percentage points |
| Net change | +0.32 percentage points |

The positive behavioural contribution offsets the downward pressure associated with demographic change.

### Longer-Term Scenarios

Rather than presenting a single long-term prediction, the project explores three scenarios for 2031–32:

| Scenario | Projected Active Share |
|---|---:|
| Trend reversal | 61.0% |
| Population change only | 63.1% |
| Continued behavioural gains | 65.4% |

These scenarios demonstrate how sensitive longer-term participation estimates are to assumptions about future behaviour.

*Further findings, evaluation metrics and sensitivity analyses are available in `Documentations/06_Results_and_Evaluation.md`.*

---

## Methodology

The project follows a structured analytical workflow.

### 1. Data Preparation and Harmonisation

Eight annual survey waves were combined into a consistent dataset.

The preparation process included:

- Standardising variable names and categories.
- Harmonising borough identifiers using permanent ONS GSS codes.
- Converting survey sentinel values into missing values.
- Assessing missingness and changes in question availability.
- Resolving inconsistencies in demographic and activity-related variables.

### 2. Exploratory Data Analysis

Weighted exploratory analysis was used to investigate:

- Physical activity distributions across survey years.
- Participation differences between boroughs.
- Demographic patterns in physical activity.
- Missingness and survey coverage.
- Volunteering and activity-setting patterns.

### 3. Feature Engineering

The main activity-level target was derived from `MEMS7_SPORTCOUNT_A01`, measuring weekly sport and physical activity minutes excluding gardening.

Three activity categories were defined:

| Category | Weekly Activity Minutes |
|---|---:|
| Inactive | 0–29 |
| Fairly Active | 30–149 |
| Active | 150 or more |

Demographic variables were also consolidated into consistent categories for modelling.

### 4. Modelling

Several statistical and machine learning approaches were explored:

- Ordinal Logistic Regression.
- LightGBM.
- Binary Logistic Regression for the forecasting framework.
- CatBoost with SHAP.
- K-Modes clustering with supervised classification.
- Bayesian Hierarchical Ordinal Modelling.

These approaches served different analytical purposes. Ordinal Logistic Regression was selected as the principal three-category propensity model.

### 5. Forecasting

The forecasting framework combines:

1. Estimated activity propensities.
2. Projected demographic composition.
3. Estimated behavioural trends.

This approach separates changes associated with population composition from changes in participation within demographic groups.

Temporal validation, rolling-origin backtesting and scenario analysis were used to assess the framework.

---

## Analytical Pillars

The project addresses four areas of analysis.

| Pillar | Analytical Area | Focus |
|---|---|---|
| P1 | Overall Participation | Physical activity levels and borough-level forecasts. |
| P2 | Demographic Analysis | Participation differences across population groups. |
| P3 | Indoor and Outdoor Activity | Activity patterns across different settings. |
| P4 | Volunteering | Sport volunteering participation and demographic differences. |

The project applies a cautious approach to forecasting. Where survey coverage or predictive evidence was insufficient, findings were presented descriptively rather than as full forecasts.

In particular, indoor/outdoor activity and volunteering required more cautious interpretation because of limitations in question coverage and consistency across survey waves.

---

## Repository Structure

The repository is organised into separate folders for data, analysis, modelling, results and documentation.

```text
london-sport-activity-forecasting/
│
├── EDA/
│   ├── 02_Weighted_Population_EDA.ipynb
│   └── 02_Weighted_Population_EDA_figures/
│
├── Feature_Engineering/
│   └── 03_Feature_Engineering.ipynb
│
├── Scripts/
│   ├── 04_build_dataset2.py
│   ├── 05_propensity_model.py
│   ├── 06_composition_vs_place.py
│   ├── 07_target_feasibility.py
│   ├── 08_multi_target_ablation.py
│   ├── 09_forecast.py
│   ├── 10_visualise.py
│   ├── 11_stageA_participation.py
│   ├── 12_stageB_demographics.py
│   ├── 13_stageC_indoor_outdoor.py
│   ├── 14_stageD_volunteering.py
│   ├── 15_model_scorecard.py
│   ├── 16_benchmarks.py
│   ├── 17_backtest.py
│   ├── 18_corroboration.py
│   ├── 19_explainer_figures.py
│   ├── 20_evidence_figures.py
│   ├── 21_sensitivity.py
│   ├── 22_requested_graphs.py
│   ├── harmonise_waves.py
│   ├── parse_dictionaries.py
│   ├── profile_waves.py
│   ├── run_all.py
│   └── viz_theme.py
│
├── Data/
│   ├── Dictionaries/
│   └── Processed/
│       ├── dataset1_individual.parquet
│       └── dataset2_cells.parquet
│
├── Visualisations/
│
├── Results/
│   ├── Model_Results/
│   ├── Forecasting/
│   ├── Backtesting/
│   ├── Stage_Analysis/
│   │   ├── Stage_A_Participation/
│   │   ├── Stage_B_Demographics/
│   │   ├── Stage_C_Indoor_Outdoor/
│   │   └── Stage_D_Volunteering/
│   └── Additional_Analysis/
│
├── Documentations/
│   ├── 01_Project_Overview.md
│   ├── 02_Data_Documentation.md
│   ├── 03_Methodology.md
│   ├── 04_Model_Documentation.md
│   ├── 05_Forecasting_Framework.md
│   ├── 06_Results_and_Evaluation.md
│   └── 07_Reproducibility.md
│
├── .gitignore
├── run_project.bat
├── run_project.sh
└── README.md
```

### Folder Guide

| Folder | Description |
|---|---|
| `EDA/` | Weighted exploratory data analysis and supporting figures. |
| `Feature_Engineering/` | Feature engineering notebook and derived variables. |
| `Scripts/` | Python scripts for data preparation, modelling, forecasting and evaluation. |
| `Data/Dictionaries/` | Active Lives survey data dictionaries. |
| `Data/Processed/` | Processed individual-level and aggregated datasets. |
| `Visualisations/` | Project visualisations. |
| `Results/` | Model outputs, forecasts, backtesting results and analytical findings. |
| `Documentations/` | Detailed technical and project documentation. |

---

## Results and Outputs

The `Results/` directory contains the project's organised analytical outputs.

| Directory | Contents |
|---|---|
| `Model_Results/` | Model comparison results, metrics and figures. |
| `Forecasting/` | London-wide and borough-level forecasts, scenarios and figures. |
| `Backtesting/` | Rolling-origin validation, benchmark comparisons and interval calibration. |
| `Stage_Analysis/` | Outputs for the four analytical pillars. |
| `Additional_Analysis/` | Sensitivity analysis, corroboration and supplementary findings. |

The detailed results documentation explains the interpretation of the outputs, model performance and limitations.

---

## Data

The project uses the **Sport England Active Lives Adult Survey**, covering eight annual waves from 2015–16 to 2022–23.

The final individual-level dataset contains:

- 135,497 respondents.
- 32 London boroughs.
- Eight annual survey waves.
- 610 variables in the harmonised dataset.

Two main datasets support the analysis:

**Dataset 1 — Individual-level dataset**

Contains harmonised respondent-level survey observations, demographic information, activity measures and survey weights.

**Dataset 2 — Aggregated demographic-cell dataset**

Contains borough, survey wave and demographic-group aggregates used for population-level analysis and forecasting.

The processed datasets are included in `Data/Processed/`. The original annual survey extracts are not included in the repository. Rebuilding the datasets from raw inputs requires the corresponding survey files.

---

## Reproducibility

The repository includes the Python scripts and launcher files used to organise the analytical workflow.

The launcher files are:

- `run_project.bat` — Windows.
- `run_project.sh` — macOS/Linux.

The pipeline expects the original survey inputs in the directory structure specified in the reproducibility documentation. The raw annual extracts are not included here.

For details about dependencies, expected input files, execution order and output locations, see:

---

## Documentation

The `Documentations/` folder contains the detailed technical reference for the project.

| Document | Description |
|---|---|
| [01 — Project Overview](Documentations/01_Project_Overview.md) | Project background, objectives, scope and analytical pillars. |
| [02 — Data Documentation](Documentations/02_Data_Documentation.md) | Data sources, survey waves, datasets, variables and harmonisation. |
| [03 — Methodology](Documentations/03_Methodology.md) | Data preparation, EDA, feature engineering and analytical workflow. |
| [04 — Model Documentation](Documentations/04_Model_Documentation.md) | Statistical and machine learning approaches, implementation and evaluation. |
| [05 — Forecasting Framework](Documentations/05_Forecasting_Framework.md) | Forecasting architecture, demographic projections, behavioural trends and uncertainty. |
| [06 — Results and Evaluation](Documentations/06_Results_and_Evaluation.md) | Findings, model performance, backtesting, scenarios and sensitivity analysis. |
| [07 — Reproducibility](Documentations/07_Reproducibility.md) | Software requirements, project setup and execution instructions. |

---

## Limitations

The findings should be interpreted in the context of several limitations:

- **Repeated cross-sectional data:** The survey follows different respondents in each wave, rather than tracking the same individuals over time.
- **Limited temporal coverage:** Eight annual waves provide a relatively short historical series for forecasting.
- **COVID-19 disruption:** Pandemic-affected periods introduce unusual changes in participation patterns.
- **Changing survey coverage:** Some variables and questions were not consistently available across all survey waves.
- **Forecast uncertainty:** Longer-term projections depend on assumptions about future demographic composition and behavioural trends.
- **Secondary analytical areas:** Indoor/outdoor activity and volunteering are presented cautiously where the evidence does not support reliable long-term forecasting.

Forecasts should therefore be understood as model-based estimates under specified assumptions, rather than certain predictions of future participation.

---

## Technologies Used

- **Programming:** Python
- **Data processing:** Pandas, NumPy
- **Statistical modelling:** Scikit-learn
- **Machine learning:** LightGBM, CatBoost
- **Explainability:** SHAP
- **Bayesian modelling:** PyMC
- **Data visualisation:** Matplotlib, Tableau
- **Data storage:** Parquet
- **Development environment:** Jupyter Notebook
- **Version control:** Git and GitHub

---

## Project Context

This project was developed as part of the MSc Data Science programme at the University of Bristol, using the Sport England Active Lives Adult Survey to investigate physical activity participation across London.

The work demonstrates the application of data engineering, exploratory analysis, statistical modelling, machine learning, forecasting and model evaluation to a real-world population-level problem.