# Reproducibility

## 1. Overview

This document describes the software environment, data requirements, repository structure and execution workflow required to reproduce the London Sport physical activity forecasting project.

The project uses Python-based data preparation, statistical modelling, machine learning, forecasting and visualisation scripts. A central orchestration script, `run_all.py`, coordinates the main analytical pipeline and executes the stages in dependency order.

The project also includes Windows and Linux/macOS launch scripts:

- `run_project.bat` – Windows execution script.
- `run_project.sh` – Linux/macOS execution script.

These scripts install the specified Python dependencies before running the main pipeline.

---

## 2. Software Requirements

The project was developed using Python 3 and Jupyter Notebook.

The main software requirements are:

| Requirement | Purpose |
|---|---|
| Python 3 | Main programming language |
| Jupyter Notebook | Exploratory analysis and feature engineering |
| Git | Version control |
| GitHub | Repository hosting and collaboration |

### 2.1 Python Dependencies

The launch scripts specify the following Python packages:

| Package | Purpose |
|---|---|
| pandas | Data manipulation and processing |
| NumPy | Numerical operations |
| scikit-learn | Machine learning and evaluation |
| LightGBM | Gradient-boosting modelling |
| Matplotlib | Data visualisation |
| pyarrow | Parquet file support |
| python-docx | Word document handling |
| openpyxl | Excel file handling |
| python-pptx | PowerPoint file handling |

The dependencies are installed automatically by the supplied launch scripts.

There is currently no separate `requirements.txt` file. The package installation commands are maintained within `run_project.bat` and `run_project.sh`.

---

## 3. Data Requirements

The project uses eight annual waves of the Sport England Active Lives Adult Survey, covering 2015–16 to 2022–23.

The original survey data are distributed through the UK Data Service.

To reproduce the complete pipeline from the original survey files, the following input folders are expected by `run_all.py`:

```text
project-root/
├── dictionaries/
│   ├── Wave_1_Data_Dictionary.docx
│   ├── Wave_2_Data_Dictionary.docx
│   └── ... 
│
├── csvs/
│   ├── active_lives_london_y1_2015-16.csv
│   ├── active_lives_london_y1_2016-17.csv
│   └── ...
│
└── Scripts/
```

The filenames above illustrate the expected organisation; the actual filenames should retain the year ranges required by the harmonisation script.

### 3.1 Data Access

The raw annual survey extracts are not included in this repository.

Users wishing to reproduce the complete data preparation and modelling pipeline must obtain the relevant Active Lives Adult Survey files and associated data dictionaries from the UK Data Service.

The processed datasets included in the repository provide an alternative starting point for users who want to inspect the prepared data without repeating the initial harmonisation process.

### 3.2 Processed Datasets

Two processed datasets are included:

| Dataset | Description |
|---|---|
| `dataset1_individual.parquet` | Harmonised individual-level survey dataset |
| `dataset2_cells.parquet` | Aggregated demographic-cell dataset |

These files are stored under:

```text
Data/
└── Processed/
    ├── dataset1_individual.parquet
    └── dataset2_cells.parquet
```

The individual-level dataset contains the harmonised survey observations used for the main modelling and forecasting analysis.

The aggregated dataset provides a demographic-cell representation for population-level analysis.

---

## 4. Repository Structure

The repository is organised into separate folders for data, scripts, exploratory analysis, results, visualisations and documentation.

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
├── run_project.bat
├── run_project.sh
└── README.md
```

---

## 5. Execution Workflow

The main pipeline is orchestrated by `Scripts/run_all.py`.

It executes the analytical stages in dependency order, beginning with data dictionary processing and wave profiling, followed by harmonisation, modelling, forecasting, validation and visualisation.

### 5.1 Pipeline Stages

| Stage | Script | Purpose |
|---|---|---|
| 1 | `parse_dictionaries.py` | Parse the annual survey data dictionaries |
| 2 | `profile_waves.py` | Profile variable availability and cross-wave differences |
| 3 | `harmonise_waves.py` | Harmonise the eight survey waves into the individual-level dataset |
| 4 | `04_build_dataset2.py` | Construct the aggregated demographic-cell dataset |
| 5 | `05_propensity_model.py` | Fit the propensity models and generate diagnostics |
| 6 | `06_composition_vs_place.py` | Examine demographic composition and geographical variation |
| 7 | `07_target_feasibility.py` | Assess the feasibility of forecasting different outcomes |
| 8 | `08_multi_target_ablation.py` | Compare explanatory contributions across activity targets |
| 9 | `09_forecast.py` | Generate borough-level and London-wide forecasts |
| 10 | `10_visualise.py` | Produce exploratory and prediction visualisations |
| 11 | `11_stageA_participation.py` | Analyse overall participation |
| 12 | `12_stageB_demographics.py` | Analyse demographic-specific participation |
| 13 | `13_stageC_indoor_outdoor.py` | Analyse indoor and outdoor activity |
| 14 | `14_stageD_volunteering.py` | Analyse volunteering participation |
| 15 | `15_model_scorecard.py` | Generate model performance comparisons |
| 16 | `16_benchmarks.py` | Calculate benchmark performance |
| 17 | `17_backtest.py` | Perform rolling-origin backtesting and interval calibration |
| 18 | `09_forecast.py` | Re-run the forecasting model using calibrated uncertainty intervals |
| 19 | `18_corroboration.py` | Examine the relationship between forecast error and demographic explainability |
| 20 | `19_explainer_figures.py` | Generate explanatory figures |
| 21 | `20_evidence_figures.py` | Generate forecast validation figures |
| 22 | `21_sensitivity.py` | Perform sensitivity analysis |
| 23 | `22_requested_graphs.py` | Generate additional explanatory and comparison graphs |

The forecasting script is executed twice. The first run generates the initial forecasts. The rolling-origin backtesting stage then estimates process uncertainty, which is used by the second forecasting run to produce calibrated uncertainty intervals.

### 5.2 Running the Complete Pipeline

The project provides two launch scripts.

**Windows**

From the project root, run:

```bash
run_project.bat
```

**Linux/macOS**

From the project root, run:

```bash
bash run_project.sh
```

Both scripts:

1. Identify the available Python interpreter.
2. Upgrade pip.
3. Install the specified Python packages.
4. Execute `run_all.py`.
5. Display a summary of the execution stages and their runtimes.

### 5.3 Quick Execution Mode

A quicker execution option is available:

**Windows**

```bash
run_project.bat --quick
```

**Linux/macOS**

```bash
bash run_project.sh --quick
```

The quick option reduces the number of bootstrap replicates used by the forecasting and sensitivity stages. It is intended for faster execution and testing rather than final uncertainty estimation.

### 5.4 Running Individual Stages

The orchestration script also supports skipping stages or starting from a particular stage.

For example:

```bash
python Scripts/run_all.py --skip 05 10
```

This skips the specified stages.

To start from a later stage:

```bash
python Scripts/run_all.py --from 09
```

Earlier stages must already have generated the required input files.

---

## 6. Reproducing the Analysis from Processed Data

Users who already have the processed individual-level dataset can begin with the modelling and forecasting stages rather than repeating the original data preparation.

The main input is:

```text
Data/Processed/dataset1_individual.parquet
```

The relevant scripts accept the processed dataset as an input argument.

For example:

```bash
python Scripts/05_propensity_model.py Data/Processed/dataset1_individual.parquet -o model_out
```

The forecasting stage can be run using:

```bash
python Scripts/09_forecast.py Data/Processed/dataset1_individual.parquet -o forecast_out
```

The rolling-origin validation stage can be run using:

```bash
python Scripts/17_backtest.py Data/Processed/dataset1_individual.parquet -o backtest_out --horizon 1
```

These commands illustrate how the main modelling and validation scripts can be executed independently.

The full pipeline orchestrator uses its own configured input and output folder names. Therefore, reproducing the complete workflow from the repository structure may require adjusting the directory configuration in `run_all.py`.

---

## 7. Output Files

The pipeline generates outputs in separate directories for modelling, forecasting, validation, visualisation and analytical stages.

The main output categories are:

| Output Category | Description |
|---|---|
| Model Results | Model metrics, scorecards and diagnostic figures |
| Forecasting | London-wide and borough-level projections |
| Backtesting | Forecast errors, baseline comparisons and interval calibration |
| Stage A – Participation | Overall physical activity analysis |
| Stage B – Demographics | Demographic-specific participation results |
| Stage C – Indoor/Outdoor | Indoor and outdoor activity analysis |
| Stage D – Volunteering | Volunteering analysis |
| Additional Analysis | Supplementary modelling, sensitivity and explanatory outputs |

A runtime summary is also generated as:

```text
pipeline_runtime.txt
```

This records the execution status and runtime of the pipeline stages.

The repository's `Results/` folder contains the project's retained analytical outputs.

---

## 8. Reproducibility Considerations

Several considerations are important when reproducing the analysis.

### 8.1 Data Availability

The raw annual Active Lives survey extracts are not included in the repository. Access to the original files is required to reproduce the complete harmonisation process.

### 8.2 Directory Configuration

The orchestration script expects the input directories `dictionaries/` and `csvs/`, and is configured to look for a lowercase `scripts/` directory.

The repository uses `Data/Dictionaries/` and `Scripts/`. On case-sensitive operating systems, the script directory name must therefore be aligned with the configuration. The input paths in `run_all.py` must also be adjusted to match the actual location of the dictionaries and raw survey extracts.

### 8.3 Computational Requirements

Some modelling and validation stages involve repeated model fitting and bootstrap procedures. Full execution may therefore take considerably longer than exploratory analysis or a quick pipeline run.

### 8.4 Survey and Forecast Uncertainty

The analysis uses repeated cross-sectional survey data and a relatively short historical period. Forecast results are therefore subject to sampling uncertainty, process variation and assumptions about future demographic and behavioural trends.

The forecasts should be interpreted as population-level estimates and scenarios rather than precise predictions of individual behaviour.

### 8.5 Model and Environment Consistency

Differences in Python versions, package versions and operating systems may affect execution or numerical results.

For more consistent reproduction, users should maintain a stable Python environment and use compatible versions of the listed dependencies.

---

## 9. Summary

The project provides a structured and script-based workflow for preparing, analysing and forecasting physical activity participation across London.

The central orchestration script coordinates the main analytical stages, while the individual Python scripts allow specific components to be executed independently.

The repository also retains processed datasets, model outputs, forecast results, validation evidence, exploratory notebooks and supporting documentation.

Together, these resources provide a transparent account of the project's data preparation, modelling decisions, forecasting methodology and evaluation process.