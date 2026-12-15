# Data Documentation

## 1. Data Source

The project uses data from the **Sport England Active Lives Adult Survey**, obtained through the UK Data Service (UKDS), Study Number **9288**.

The Active Lives Adult Survey is a repeated cross-sectional survey of adults aged 16 and over. It collects information on physical activity, sport participation, volunteering, demographic characteristics, health, education and other lifestyle factors.

The analysis covers eight annual survey waves, from **2015–16 to 2022–23**.

| Attribute | Description |
|---|---|
| Data source | Sport England Active Lives Adult Survey |
| Data provider | UK Data Service |
| UKDS study number | 9288 |
| Survey period | 2015–16 to 2022–23 |
| Number of waves | 8 |
| Study area | Greater London |
| Geographic coverage | 32 London boroughs |
| Total respondents | 135,497 |
| Approximate raw variables per wave | 10,700 |
| Variables in the harmonised dataset | 610 |

The national survey data were filtered to Greater London. The City of London was excluded because of insufficient sample size, leaving 32 boroughs in the analytical dataset.

The survey follows a repeated cross-sectional design. Each wave contains a new sample of respondents rather than following the same individuals over time. Consequently, changes across waves represent changes in the surveyed population rather than individual-level longitudinal changes.

## 2. Survey Waves and Data Harmonisation

The eight survey waves were originally supplied as separate files. Their structures were not identical: variable names, coding schemes, demographic categories and question availability changed across survey years.

A harmonisation process was therefore required before the datasets could be combined.

### 2.1 Variable Harmonisation

The preparation process involved:

- Identifying relevant variables across all eight survey waves using the accompanying data dictionaries.
- Aligning variables that had different names across survey years.
- Standardising demographic and activity-related categories.
- Mapping local-authority identifiers to permanent Office for National Statistics (ONS) Government Statistical Service (GSS) codes.
- Creating a consistent set of variables for the combined individual-level dataset.
- Retaining information about whether certain question blocks were available in each wave.

The local-authority identifiers were particularly important because different local-authority variables and coding schemes were used across the survey files. Wave-specific metadata were used to map these identifiers to a common geographical reference.

### 2.2 Missing Values and Data Quality

The Active Lives Survey uses negative values to represent different types of missing or non-applicable responses.

The preparation process included:

- Converting recognised survey sentinel codes to missing values (`NaN`).
- Checking for missing values and inconsistencies across waves.
- Investigating unusually high missingness.
- Identifying variables introduced in later survey waves.
- Checking consistency in demographic and activity-related categories.
- Replacing one additional invalid value identified in the team-sport duration variable with a missing value.

Missing values were assessed rather than automatically imputed. Some missingness was structural, resulting from survey routing or the introduction of new questions in later waves.

For example, volunteering and indoor/outdoor activity measures were not available in the first survey wave. Free-time barrier variables were only available in the final wave.

These differences were considered when selecting variables for the relevant analyses.

### 2.3 Demographic and Category Harmonisation

Demographic variables were aligned to support comparisons across survey years.

The harmonisation included categories relating to:

- Age
- Gender
- Ethnicity
- Disability
- Socio-economic classification
- Education
- Health

Where category labels changed but the underlying meaning remained consistent, common categories were retained. Where categories genuinely differed, recoding was applied to improve comparability.

For example, an additional NSSEC5 category used in earlier waves was incorporated into an existing category to align with the later survey classification.

## 3. Processed Datasets

The project produced two principal processed datasets:

1. **Dataset 1 – Individual-level harmonised dataset**
2. **Dataset 2 – Borough-level demographic cell panel**

These datasets serve different purposes within the analytical framework.

### 3.1 Dataset 1: Individual-Level Harmonised Dataset

**File:** `dataset1_individual.parquet`

Dataset 1 contains the harmonised respondent-level observations from all eight survey waves.

| Attribute | Description |
|---|---|
| Unit of observation | Individual survey respondent |
| Geographic coverage | 32 London boroughs |
| Survey period | 2015–16 to 2022–23 |
| Number of respondents | 135,497 |
| Number of variables | 610 |
| File format | Parquet |

The dataset combines demographic, geographical, activity-related and other survey information into a consistent structure.

Its variables include:

- Survey and sampling information, including survey wave and final survey weight.
- Geographical identifiers.
- Demographic characteristics.
- Physical activity and activity-level measures.
- Club membership and sport participation.
- Volunteering participation and roles.
- Indoor, outdoor and other activity-setting measures.
- Barriers and other relevant participation-related characteristics.

The individual-level dataset provides the main analytical foundation for exploratory analysis, feature engineering and the development of the modelling datasets.

#### 3.1.1 Primary Activity-Level Target

The primary activity-level target was derived from the variable `MEMS7_SPORTCOUNT_A01`, which records weekly minutes of sport and physical activity, excluding gardening.

Respondents were classified into three ordered activity categories:

| Activity category | Weekly activity minutes |
|---|---|
| Inactive | 0–29 minutes |
| Fairly Active | 30–149 minutes |
| Active | 150 minutes or more |

The variable `MEMS7_ALL`, which includes gardening, was retained separately for sensitivity analysis and was not used to define the primary activity-level target.

It also retains more detailed demographic information than the aggregated cell panel.

### 3.2 Dataset 2: Borough-Level Demographic Cell Panel

**File:** `dataset2_cells.parquet`

Dataset 2 is derived from Dataset 1 by aggregating respondents into demographic cells within each borough and survey wave.

Each row represents one combination of:

- Borough
- Survey wave
- Age group
- Gender
- Ethnicity group

The aggregation produces a borough-level demographic panel that can be used to examine differences in participation across demographic groups and support the forecasting framework.

| Attribute | Description |
|---|---|
| Unit of observation | Borough × wave × age × gender × ethnicity cell |
| Geographic coverage | 32 London boroughs |
| Survey period | 2015–16 to 2022–23 |
| Main dimensions | Borough, wave, age group, gender and ethnicity |
| Number of variables | 77 |
| File format | Parquet |

#### 3.2.1 Demographic Grouping

The cell panel uses coarser demographic categories than the individual-level dataset.

The default ethnicity mapping in `04_build_dataset2.py` combines the original categories into four groups:

| Original ethnicity categories | Cell-panel category |
|---|---|
| White British, White Other | White |
| Asian | Asian |
| Black, Mixed/Other | Black/Mixed/Other |
| Not disclosed | Not disclosed |

The default gender mapping retains Male, Female and Not disclosed. The script also provides an option to retain the less aggregated gender categories.

Missing values in the age, gender and ethnicity cell keys are recoded as `Not disclosed` rather than being dropped. This preserves respondents with incomplete demographic information in the aggregated panel.

Rows without a borough or survey wave are excluded because these fields are required to identify the cell.

#### 3.2.2 Dataset 2 Variable Groups

The 77 columns in Dataset 2 can be organised into the following groups.

**A. Cell identification and demographics**

| Variable | Description |
|---|---|
| `borough` | London borough identifier |
| `wave` | Survey wave |
| `age4` | Four-category age group |
| `gender` | Harmonised gender category |
| `eth_cell` | Coarsened ethnicity category |

**B. Cell size and activity-level measures**

| Variable | Description |
|---|---|
| `n_cell` | Number of respondents contributing to the activity-band calculation |
| `w_cell` | Sum of final survey weights for those respondents |
| `p_inactive` | Weighted proportion classified as Inactive |
| `p_fairly` | Weighted proportion classified as Fairly Active |
| `p_active` | Weighted proportion classified as Active |
| `se_active` | Design-naive standard error estimate for the active proportion |
| `mean_mins` | Weighted mean of winsorised weekly activity minutes |
| `median_mins` | Median weekly activity minutes |

The three activity-level proportions are calculated from the survey-weighted distribution of the activity bands within each cell.

Where a cell has a valid activity-band base, the three proportions sum to one, subject to numerical precision.

**C. Club membership measures**

These variables describe participation in different types of clubs or membership settings.

| Variable | Description |
|---|---|
| `p_club_any_all` | Weighted proportion reporting any club membership |
| `n_club_any_all` | Respondent count for the corresponding measure |
| `p_club_fitness_all` | Weighted proportion reporting fitness-club membership |
| `n_club_fitness_all` | Respondent count for the corresponding measure |
| `p_club_team_all` | Weighted proportion reporting team-sport club membership |
| `n_club_team_all` | Respondent count for the corresponding measure |
| `p_club_racket_combat_all` | Weighted proportion reporting racket or combat-sport club membership |
| `n_club_racket_combat_all` | Respondent count for the corresponding measure |
| `p_club_outdoor_all` | Weighted proportion reporting outdoor-sport club membership |
| `n_club_outdoor_all` | Respondent count for the corresponding measure |

**D. Volunteering measures**

These variables describe volunteering participation and different volunteering roles.

| Variable | Description |
|---|---|
| `p_vol_any` | Weighted proportion reporting any volunteering |
| `n_vol_any` | Respondent count for the corresponding measure |
| `p_vol_coach_all` | Weighted proportion reporting a coaching role |
| `n_vol_coach_all` | Respondent count for the corresponding measure |
| `p_vol_officiate_all` | Weighted proportion reporting an officiating role |
| `n_vol_officiate_all` | Respondent count for the corresponding measure |
| `p_vol_organise_all` | Weighted proportion reporting an organising role |
| `n_vol_organise_all` | Respondent count for the corresponding measure |
| `p_vol_support_all` | Weighted proportion reporting a supporting role |
| `n_vol_support_all` | Respondent count for the corresponding measure |

**E. Barriers to participation**

| Variable | Description |
|---|---|
| `p_limfreti_care` | Weighted proportion for the caring-responsibility barrier measure |
| `n_limfreti_care` | Respondent count for the corresponding measure |
| `p_limfreti_time` | Weighted proportion for the time-related barrier measure |
| `n_limfreti_time` | Respondent count for the corresponding measure |

**F. Activity-type participation**

These variables capture participation in different activity types.

| Variable | Description |
|---|---|
| `p_part_walking` / `n_part_walking` | Walking participation proportion and respondent count |
| `p_part_cycling` / `n_part_cycling` | Cycling participation proportion and respondent count |
| `p_part_active_travel` / `n_part_active_travel` | Active-travel participation proportion and respondent count |
| `p_part_dance` / `n_part_dance` | Dance participation proportion and respondent count |
| `p_part_team` / `n_part_team` | Team-sport participation proportion and respondent count |
| `p_part_racket` / `n_part_racket` | Racket-sport participation proportion and respondent count |
| `p_part_outdoor_water` / `n_part_outdoor_water` | Outdoor and water-sport participation proportion and respondent count |
| `p_part_leisure_games` / `n_part_leisure_games` | Leisure-games participation proportion and respondent count |
| `p_part_combat_target` / `n_part_combat_target` | Combat and target-sport participation proportion and respondent count |
| `p_part_fitness` / `n_part_fitness` | Fitness participation proportion and respondent count |

**G. Indoor, outdoor and activity-setting measures**

| Variable | Description |
|---|---|
| `p_active_indoor` / `n_active_indoor` | Indoor activity proportion and respondent count |
| `p_active_outdoor` / `n_active_outdoor` | Outdoor activity proportion and respondent count |
| `p_active_home` / `n_active_home` | Home-based activity proportion and respondent count |
| `p_active_leisurecentre` / `n_active_leisurecentre` | Leisure-centre activity proportion and respondent count |
| `p_active_park` / `n_active_park` | Park-based activity proportion and respondent count |
| `p_active_road` / `n_active_road` | Road-based activity proportion and respondent count |
| `p_active_countryside` / `n_active_countryside` | Countryside-based activity proportion and respondent count |
| `n_inout` | Number of respondents included in the indoor/outdoor subsample |

**H. Publication, modelling and borough-level variables**

| Variable | Description |
|---|---|
| `publishable` | Indicates whether the cell meets the minimum respondent-count threshold for publication |
| `train_weight` | Cell training weight based on the unweighted respondent count |
| `borough_n` | Total respondent count across cells within the borough and wave |
| `borough_p_active` | Borough-level weighted active proportion |
| `cell_share_of_borough` | Cell's share of the borough's total survey-weighted population |

#### 3.2.3 Aggregation and Weighting

The cell panel is generated by `04_build_dataset2.py`, using Dataset 1 as its input.

The aggregation uses the final survey weight, `wt_final`, to calculate weighted proportions.

For a given binary outcome, the weighted mean is calculated using respondents with non-missing outcome values and valid positive survey weights:

\[
\text{Weighted Mean} =
\frac{\sum_i x_i w_i}{\sum_i w_i}
\]

where:

- \(x_i\) is the respondent-level binary outcome.
- \(w_i\) is the respondent's final survey weight.

The corresponding `n_` variable records the number of respondents with a non-missing value for that outcome and a non-missing survey weight. Therefore, different secondary outcomes can have different respondent bases within the same demographic cell.

The activity-level proportions use the weighted distribution of respondents across the three activity bands.

The script also calculates:

- `w_cell`: the sum of final survey weights for respondents with a valid activity band and weight.
- `n_cell`: the unweighted number of respondents contributing to the activity-band calculation.
- `train_weight`: set equal to `n_cell`, providing a reliability-based cell weight rather than a population weight.
- `se_active`: a design-naive standard error estimate for the active proportion, calculated using the cell respondent count.

The standard error is intended as a reliability measure. The script explicitly notes that it should not be treated as a design-adjusted confidence interval for publication.

#### 3.2.4 Publication and Reliability Rules

Small demographic cells can produce unstable estimates. The cell-building script therefore creates a publication flag:

- Cells with at least five respondents are marked `publishable = True`.
- Cells with fewer than five respondents are marked `publishable = False`.

The rows are retained in the processed dataset, but cells marked as not publishable should be suppressed in published outputs.

This approach preserves the information required for internal modelling while identifying estimates that should not be presented as reliable public-facing results.

#### 3.2.5 Borough-Level Features and Population Composition

The script creates additional borough-level variables after calculating the demographic cells.

`borough_n` represents the sum of unweighted cell respondent counts within each borough and wave.

`borough_p_active` represents the borough-level active proportion, calculated as a weighted average of the cell-level active proportions using `w_cell`.

`cell_share_of_borough` is calculated as:

\[
\text{Cell Share of Borough} =
\frac{\text{Cell Survey Weight}}
{\text{Total Survey Weight Across Borough Cells}}
\]

This variable represents the demographic cell's share of the borough's survey-weighted population within a particular wave.

These variables support the distinction between changes in demographic composition and changes in activity behaviour within demographic groups.

## 4. Data Types and Structure of Dataset 2

The Dataset 2 schema contains 77 columns.

The recorded data types are:

| Data type | Number of columns |
|---|---:|
| String | 5 |
| Int64 | 25 |
| Float64 | 46 |
| Boolean | 1 |
| **Total** | **77** |

All columns are recorded as nullable in the supplied schema.

The dataset is stored in Parquet format, which supports efficient storage and loading of structured analytical data.

## 5. Data Dictionaries and Supporting Metadata

The project includes eight annual data dictionaries corresponding to the eight survey waves.

These dictionaries provide supporting information about the original survey variables, including:

- Variable names and descriptions.
- Value labels and coding schemes.
- Demographic and geographical categories.
- Differences in variable availability across waves.

The dictionaries were used during the harmonisation process to identify corresponding variables and assess changes in definitions and coding.

They are stored in:

```text
Data/
└── Dictionaries/
    ├── [Wave 1 data dictionary]
    ├── [Wave 2 data dictionary]
    ├── [Wave 3 data dictionary]
    ├── [Wave 4 data dictionary]
    ├── [Wave 5 data dictionary]
    ├── [Wave 6 data dictionary]
    ├── [Wave 7 data dictionary]
    └── [Wave 8 data dictionary]
```

## 6. Data Directory Structure

The processed datasets and supporting dictionaries are organised as follows:

```text
Data/
├── Dictionaries/
│   ├── [Eight annual survey data dictionaries]
│
└── Processed/
    ├── dataset1_individual.parquet
    └── dataset2_cells.parquet
```

The raw annual survey CSV files are not included in this processed-data directory.

## 7. Data Limitations and Considerations

Several characteristics of the source data and the resulting processed datasets should be considered when interpreting the analysis.

### 7.1 Repeated Cross-Sectional Design

The Active Lives Adult Survey does not follow the same respondents across survey waves. Changes over time therefore reflect differences in population-level survey estimates rather than individual behavioural transitions.

### 7.2 Changes in Survey Coverage

Some questions were introduced or changed during the eight-year period. Consequently, not all variables are available or directly comparable across every wave.

This is particularly relevant to volunteering and indoor/outdoor activity measures.

### 7.3 Demographic Cell Sizes

Aggregating respondents into borough-level demographic groups can produce small cell sizes, particularly when several demographic dimensions are combined.

The `n_cell` and `publishable` variables provide information about cell reliability and publication suitability.

### 7.4 Survey Weighting

Survey weights are used when calculating weighted proportions and other weighted estimates.

The cell-level `train_weight` variable is different from the survey weight. It is based on the unweighted respondent count (`n_cell`) and is intended to reflect the reliability of each aggregated cell.

The `w_cell` variable, by contrast, represents the sum of respondent survey weights within the activity-band base.

### 7.5 Indoor and Outdoor Activity Measures

Indoor and outdoor activity measures are based on a subsample and are not available in the first survey wave. Their interpretation and comparison across years must therefore account for differences in survey coverage.

### 7.6 Volunteering and Club Membership Measures

Volunteering and club-membership questions are affected by survey routing and changes in question coverage.

The cell-building script uses the `_all` versions of the relevant club and volunteering measures where available, rather than aggregating the original routed versions directly.

The script also notes that club-membership figures are only comparable from wave 3 because wave 2 used a broader routing filter.

### 7.7 Interpretation of Aggregated Estimates

Dataset 2 contains aggregated estimates rather than individual respondent records. Its proportions and counts should therefore be interpreted at the demographic-cell level.

Small cells and variables with restricted survey coverage require particular care when comparing boroughs or survey waves.

---

## 8. Summary

The project uses eight waves of the Sport England Active Lives Adult Survey, covering 135,497 respondents across 32 London boroughs.

The data preparation process produces two principal datasets:

- **Dataset 1:** A harmonised individual-level dataset containing 610 variables, providing the foundation for exploratory analysis and model development.
- **Dataset 2:** A borough-level demographic cell panel containing 77 variables, providing aggregated activity, participation, demographic and reliability measures.

Together, these datasets support the analysis of physical activity patterns across London, comparisons between demographic groups and boroughs, and the forecasting framework developed in the project.

