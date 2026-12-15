# Results and Evaluation

## 1. Overview

This document presents the main findings from the London Sport physical activity forecasting project. It summarises the performance of the candidate modelling approaches, evaluates the forecasting framework against baseline methods, and discusses the observed and projected patterns in physical activity across London.

The analysis is organised around four analytical pillars:

- **P1 – Overall Participation:** Physical activity levels and future participation across London.
- **P2 – Demographic-Specific Insights:** Differences in participation across demographic groups.
- **P3 – Indoor vs Outdoor Activity:** Patterns and preferences relating to indoor and outdoor participation.
- **P4 – Volunteering in Sport:** Volunteering participation and role patterns across demographic groups.

An important distinction is made between outcomes that support forecasting and those that are presented descriptively. Forecasting was undertaken only where the available data provided sufficient consistency, sample coverage and predictive structure. Where these conditions were not met, the analysis presents descriptive findings rather than extrapolating uncertain trends.

---

## 2. Model Performance and Comparison

### 2.1 Candidate Model Performance

Several statistical and machine-learning approaches were evaluated to understand physical activity participation from different perspectives.

The main comparison included ordinal logistic regression, LightGBM, CatBoost, clustering-based classification and a Bayesian hierarchical ordinal model.

The models addressed different prediction objectives and outcome definitions. Therefore, their performance metrics should not be interpreted as a single ranking.

| Model | Target | AUC | Log Loss | Accuracy | Macro F1 | Runtime |
|---|---|---:|---:|---:|---:|---|
| Ordinal Logistic Regression | Three-band ordinal | 0.704 | 0.797 | 67.1%* | 0.392 | 45 min |
| LightGBM | Three-band ordinal | 0.707 | 0.794 | 67.4%* | 0.387 | 15 min 50 sec |
| CatBoost | Binary | 0.708 | 0.588 | 68.9% | — | — |
| Random Forest – Clustering | Binary | — | — | 54.0% | 0.428 | 14 sec |
| Gradient Boosting – Clustering | Binary | — | — | 67.9% | 0.363 | 2 min 16 sec |
| Bayesian Hierarchical Ordinal | Three-band ordinal | 0.680 | 0.820 | 65.0% | 0.570 | Approximately 96 min |

*Accuracy for ordinal logistic regression and LightGBM is survey-weighted. The Bayesian results are from a preliminary run using two chains, 200 tuning iterations and 200 posterior draws. Its metrics and runtime are therefore indicative and not directly comparable with the other models.*

### 2.2 Ordinal Logistic Regression vs LightGBM

The two models most directly relevant to the forecasting framework were ordinal logistic regression and LightGBM, both evaluated using the three-category Activity Level outcome.

Ordinal logistic regression achieved:

- AUC: 0.704
- Weighted accuracy: 67.1%
- Log Loss: 0.797

LightGBM achieved:

- AUC: 0.707
- Weighted accuracy: 67.4%
- Log Loss: 0.794

The difference in predictive performance was small. LightGBM provided slightly higher predictive scores and greater flexibility for capturing non-linear relationships and interactions. However, ordinal logistic regression offered a simpler and more interpretable representation of the ordered activity categories.

Ordinal logistic regression was selected as the principal propensity model within the forecasting framework because:

- It directly represents the three ordered activity categories: Inactive, Fairly Active and Active.
- Its structure is comparatively straightforward to interpret.
- Its predictive performance was close to that of LightGBM.
- It was suitable for integration with projected demographic composition and behavioural trends.

The selection therefore represented a trade-off between predictive flexibility and interpretability rather than a decision based solely on the highest predictive score.

### 2.3 Other Modelling Approaches

**CatBoost**

CatBoost achieved an AUC of 0.708 and accuracy of 68.9% on its binary prediction task. It provided a competitive comparison using a different target definition. SHAP analysis was used to examine predictor contributions.

Its binary target differs from the three-category outcome used by the ordinal logistic and LightGBM models, so its metrics should not be treated as directly comparable.

**K-Modes Clustering with Classification**

The clustering analysis explored whether respondents could be segmented according to similarities in their categorical demographic and activity characteristics.

- Random Forest classification achieved 54.0% accuracy and a Macro F1 of 0.428.
- Gradient Boosting classification achieved 67.9% accuracy and a Macro F1 of 0.363.

These models provided an exploratory segmentation perspective rather than a direct forecasting solution.

**Bayesian Hierarchical Ordinal Model**

The Bayesian hierarchical model achieved an AUC of 0.680, accuracy of 65.0% and Macro F1 of 0.570.

The model incorporated borough-level variation through hierarchical random effects, providing a way to examine geographical differences after accounting for observed demographic characteristics.

Its computational cost was considerably higher, with a runtime of approximately 96 minutes for the preliminary model run. It was therefore used as a methodological comparison rather than the principal forecasting model.

### 2.4 Overall Model Selection

The ordinal logistic model was selected because its three-category structure aligned directly with the forecasting objective and offered a suitable balance between predictive performance, interpretability and practical implementation.

The close performance of ordinal logistic regression, LightGBM and CatBoost also suggests that the predictive relationships were not dependent on one particular algorithm.

---

## 3. Forecasting Performance and Validation

### 3.1 Rolling-Origin Backtesting

The forecasting framework was evaluated using rolling-origin backtesting. This assessed whether the model could predict subsequent survey waves using only information available at each forecast origin.

Across the clean forecast origins, the framework achieved:

| Metric | Forecasting Framework | Persistence Baseline |
|---|---:|---:|
| Mean Absolute Error | 2.74 percentage points | 3.44 percentage points |

The forecasting framework also achieved the following skill scores:

- **Skill against persistence:** +0.20
- **Skill against drift:** +0.31

A positive skill score indicates lower forecasting error than the corresponding baseline.

These results suggest that the framework provided useful predictive information beyond simply carrying forward the latest observed borough activity rate or continuing its previous trend.

### 3.2 CatBoost Forecasting Results

The CatBoost forecasting implementation produced the following results for the final 2022–23 borough-level forecast:

- MAE: 3.28 percentage points
- RMSE: 4.03 percentage points

These figures represent the final forecast period across 32 boroughs. They should not be compared directly with the ordinal logistic framework's mean MAE of 2.74 percentage points, which was calculated across multiple clean rolling forecast origins.

### 3.3 External Validation of Activity Categories

The three activity categories were derived from weekly moderate-equivalent physical activity minutes:

| Activity Level | Weekly Minutes |
|---|---:|
| Inactive | 0–29 |
| Fairly Active | 30–149 |
| Active | 150 or more |

The derived classification was independently checked against Sport England's published classification of the same underlying measure.

The derived categories achieved **100% agreement across all eight survey waves**.

This provided an important validation of the activity outcome definition and the associated data preparation process.

### 3.4 Forecast Interval Calibration

The initial 90% forecast intervals achieved only 53% empirical coverage during backtesting. This indicated that the original intervals were too narrow and did not adequately represent uncertainty.

The issue arose because the original bootstrap intervals captured sampling uncertainty but did not fully account for year-to-year process variation.

To address this, process uncertainty was estimated empirically from the backtesting forecast errors. The measured process standard deviation was 3.44 percentage points and was combined with sampling uncertainty in quadrature.

The resulting interval performance was:

| Interval Approach | Measured 90% Coverage |
|---|---:|
| Sampling uncertainty only | 53% |
| Sampling and process uncertainty | 94% |

The calibrated intervals achieved 94% empirical coverage. The central forecasts remained unchanged; only the uncertainty ranges were widened.

This result highlights the importance of evaluating uncertainty intervals rather than relying exclusively on point-forecast accuracy.

### 3.5 Additional Validation Findings

The supplementary validation analysis provided two further findings:

- **Composition-based forecasting:** Demographic characteristics alone reproduced approximately 48% of the between-borough variation in activity rates. The demographic model achieved 47% when predicting boroughs excluded from its training data.
- **Forecasting mechanism:** The correlation between the strength of borough-level place effects and forecast error was positive, with a Spearman rank correlation of +0.74 and Pearson correlation of +0.65.

These results provide supporting evidence that the framework's forecasting performance is related to the demographic composition mechanism used in the model. They should be interpreted as corroborating evidence rather than definitive proof, given the limited number of boroughs and forecast origins.

---

## 4. P1 – Overall Physical Activity Participation

### 4.1 Historical Activity Patterns

The population-weighted exploratory analysis showed differences in physical activity participation across the eight survey waves.

Activity levels also varied geographically across London. The borough-level analysis indicated that demographic characteristics alone did not account for all observed geographical differences.

The COVID-19 period introduced a noticeable disruption into the historical series, reinforcing the need to treat pandemic-affected observations separately when estimating longer-term trends.

### 4.2 London-Wide Near-Term Forecast

The forecasting framework projected broad stability in London's overall activity levels.

By 2025–26, the projected distribution was:

| Activity Level | Projected Share |
|---|---:|
| Active | 64.9% |
| Fairly Active | 9.1% |
| Inactive | 26.0% |

Although the overall Active share was projected to change relatively little, the Fairly Active category had declined over the observed period.

### 4.3 Decomposition of the London-Wide Forecast

A central finding was that the projected stability resulted from two opposing effects: demographic composition and behavioural change.

| Component | Effect by 2025–26 | Interpretation |
|---|---:|---|
| Composition | −0.37 percentage points | Population ageing creates downward pressure on activity |
| Behaviour | +0.69 percentage points | Activity improves within demographic groups |
| Net effect | +0.32 percentage points | The two effects largely offset one another |

This decomposition provides more information than the overall forecast alone.

The relatively stable headline activity rate does not necessarily indicate that participation patterns are unchanged. Instead, demographic ageing is expected to reduce activity, while improvements in behaviour partly offset this effect.

If behavioural improvement slows or stops, the demographic effect could become more influential.

### 4.4 Ten-Year Scenario Analysis

Rather than presenting a single long-term point forecast, three scenarios were considered for 2031–32.

| Scenario | Projected Active Share |
|---|---:|
| Trend reversal | 61.0% |
| Population change only | 63.1% |
| Recent gains continue | 65.4% |

The scenario range illustrates the sensitivity of long-term activity levels to assumptions about future behaviour.

These values should be interpreted as scenarios rather than precise predictions.

### 4.5 Borough-Level Forecasts

The 2025 borough-level forecasts showed substantial geographical variation.

- Lowest projected activity: Barking and Dagenham, at 51.3%.
- Highest projected activity: Wandsworth, at 75.4%.
- Difference between the two: approximately 24 percentage points.

The analysis suggested that these differences were expected to persist throughout the projection period.

All 32 boroughs also showed a negative demographic composition effect, ranging from close to zero to approximately −0.9 percentage points.

This indicates that projected demographic changes were expected to place some downward pressure on activity across London, although the size of the effect varied between boroughs.

### 4.6 Free-Time Constraints

Free-time constraint questions were available only in the 2022–23 survey wave and were therefore analysed descriptively.

The main reported constraints included:

- Work commitments
- Study commitments
- Looking after children
- Caring responsibilities
- Health or disability

Work, study and childcare were the most commonly reported constraints, particularly among working-age adults.

However, reporting any free-time constraint was not associated with lower overall activity. Respondents reporting constraints were slightly more likely to be Active.

This is a descriptive association and should not be interpreted as evidence that time constraints increase physical activity. Different types of constraints may have different relationships with participation. For example, long working hours showed a clearer negative association, while childcare and active travel may themselves involve physical activity.

---

## 5. P2 – Demographic-Specific Participation

### 5.1 Differences Across Demographic Groups

The analysis identified clear differences in physical activity participation across demographic groups.

The largest reported gap was associated with socio-economic position.

| Demographic Comparison | Approximate Activity Rate | Difference |
|---|---|---:|
| Higher vs Lower socio-economic group | 73% vs 50% | 23 percentage points |
| Age 16–24 vs 65+ | 70% vs 50% | 20 percentage points |
| Disability comparison | — | 19 percentage points |
| Ethnicity comparison | — | 13 percentage points |
| Male vs Female | 66% vs 62% | 4 percentage points |

The 65+ age group was particularly important because it was both the least active and showed little projected improvement, at approximately one percentage point.

This has implications for London's overall participation levels as the population ages.

### 5.2 Activity Preferences Across Groups

Walking was the most common activity across demographic groups.

However, participation in other activities varied more substantially.

**Age**

- Team-sport participation declined from approximately 19% among 16–24-year-olds to 1% among adults aged 65+.
- Active travel declined from approximately 69% to 42% across the same age groups.
- Older adults showed lower participation in several structured activities.

**Gender**

- Men participated more in cycling, team sports and racket sports.
- Women participated more in fitness activities and dance.
- Dance participation was approximately 14% among women compared with 5% among men.
- Walking participation was approximately equal at 77%.

**Ethnicity**

- Black respondents showed the highest participation in dance and team sports, at approximately 16% and 10%, respectively.
- Asian respondents showed lower participation in fitness and active travel, at approximately 26% and 54%, respectively.

**Socio-economic position**

- Fitness participation was approximately 40% in the Higher group compared with 20% in the Lower group.
- Cycling participation was approximately 25% in the Higher group compared with 11% in the Lower group.
- Team-sport participation was highest among the Student/Other group.

**Disability**

Adults with a limiting disability generally showed lower participation across the seven activities examined, particularly in fitness, racket sports and active travel.

Dance showed a comparatively small disability-related difference.

Overall, the findings suggest that activities requiring access to facilities, equipment or organised provision may be more strongly associated with demographic inequalities.

### 5.3 Borough-Level Demographic Patterns

The borough-by-demographic analysis showed that the 65+ group was the least active in all 32 boroughs.

However, the youngest group was not always the most active. In 11 boroughs, the 25–44 age group matched or exceeded participation among 16–24-year-olds.

The age-related participation gap also varied geographically:

- Richmond upon Thames showed an age gap of approximately 29 percentage points.
- Haringey showed a smaller gap of approximately 11 percentage points.
- Wandsworth had the highest reported 65+ activity rate, at 59%.
- Barking and Dagenham had the lowest reported 65+ activity rate, at 36%.

The analysis pooled all eight survey waves because borough-by-demographic cells were small, and thin cells were suppressed.

### 5.4 Health-Related Participation Patterns

Health-related findings were presented descriptively rather than forecast because of limited historical coverage.

The analysis showed a strong relationship between self-rated health and physical activity:

| Self-Rated Health | Share Meeting the Activity Guideline |
|---|---:|
| Very good | 76% |
| Very bad | 20% |

Among respondents with a limiting disability:

- Those reporting a long-term condition had an activity rate of 44%, compared with 65% among those without one.
- Those reporting a mental-health condition had an activity rate of 54%, compared with 64% among those without one.

These findings demonstrate a strong association between health conditions and activity participation, but they do not establish causation.

---

## 6. P3 – Indoor vs Outdoor Activity

### 6.1 Historical Patterns and Indicative Projection

Outdoor activity was substantially more common than indoor activity across the observed period.

The reported participation ranges were approximately:

- Outdoor activity: 65–72%.
- Indoor activity: 29–42%.

Both measures declined during the COVID-19 period. Indoor participation experienced a particularly noticeable decline, falling from approximately 41% in 2018 to 29% in 2020 before recovering to 37% by 2022.

The indicative projection to 2025 suggested:

| Activity Setting | Projected Participation |
|---|---:|
| Indoor | 34% |
| Outdoor | 67% |

The projection was based on an approximately 30% rotating subsample and should therefore be interpreted cautiously rather than as a full ten-year forecast.

### 6.2 Indoor and Outdoor Preferences by Activity Level

Indoor activity showed a larger difference between activity levels than outdoor participation.

| Measure | Fairly Active | Active |
|---|---:|---:|
| Indoor participation | 23% | 52% |
| Outdoor participation | 78% | 93% |

Active respondents were more than twice as likely to participate indoors.

Street and road activity remained an important outdoor setting across both groups. However, Active respondents showed greater participation in a wider range of settings.

For example:

- Leisure-centre use increased from 11% among Fairly Active respondents to 32% among Active respondents.
- At-home activity increased from 5% to 16%.
- Park use increased from 2% to 8%.
- Countryside and coastal activity increased from 8% to 21%.

The findings suggest that Fairly Active respondents rely more heavily on accessible outdoor activity, while Active respondents are more likely to combine outdoor participation with indoor settings and a wider range of activities.

### 6.3 Inner and Outer London Differences

Inner London generally showed higher participation than Outer London across socio-economic groups.

However, the geographical difference was smaller among the Lower socio-economic group, at approximately 2–3 percentage points, and wider among the Higher group, reaching around 10 percentage points for outdoor activity.

Socio-economic differences were generally stronger than geographical differences.

For example, Higher socio-economic respondents in Outer London reported approximately 40% indoor and 73% outdoor participation, compared with 22% indoor and 56% outdoor participation among Lower socio-economic respondents in Inner London.

This suggests that socio-economic position may be more influential than the inner/outer geographical distinction in explaining these participation differences.

---

## 7. P4 – Volunteering in Sport

### 7.1 Volunteering Participation

Volunteering participation was analysed descriptively rather than forecast.

The survey question base changed across the years, and demographic characteristics explained only approximately 15% of borough-level variation. This did not provide sufficient evidence for reliable borough-level forecasting.

The demographic analysis showed:

| Demographic Group | Volunteering Participation |
|---|---:|
| Age 16–24 | 25% |
| Age 65+ | 15% |
| Men | 21% |
| Women | 15% |
| Higher socio-economic group | 19% |
| Lower socio-economic group | 12% |

Volunteering varied less across ethnicity and disability groups, with reported participation generally ranging from 15% to 20% across ethnic groups and 15% to 19% by disability status.

Age, gender and socio-economic position showed stronger differences than ethnicity and disability.

### 7.2 Volunteer Roles

The analysis of volunteer roles across demographic groups showed that organising and administration was the most consistent role.

Other findings included:

- Younger adults were more represented in hands-on roles.
- Adults aged 16–24 showed the highest participation in stewarding (10.1%) and coaching (8.4%).
- Men were more represented in coaching, officiating and stewarding.
- Women were more concentrated in organising and support roles.
- Lower socio-economic and some disability groups showed relatively higher reliance on stewarding and support roles.

These findings provide a descriptive understanding of volunteering participation and role distribution, but do not support reliable long-term volunteering forecasts.

---

## 8. Borough Composition and Place Effects

The analysis examined whether differences in physical activity between boroughs were primarily associated with demographic composition or geographical differences that remained after accounting for observed characteristics.

The supplementary validation compared three approaches:

| Model | Share of Between-Borough Variation Reproduced |
|---|---:|
| Demographics only | 48% |
| Borough identity only | 86% |
| Demographics and borough together | 88% |
| Demographics only, predicting boroughs excluded from training | 47% |

The results suggest that approximately half of the variation between boroughs was associated with demographic composition, while the remaining variation was not explained by the observed demographic characteristics alone.

The demographic model reproduced a similar share of between-borough variation when applied to boroughs excluded from training, supporting its use for demographic-based forecasting.

The combined demographic and borough model reproduced 88% of the between-borough variation.

However, the remaining geographical variation cannot be attributed to a single cause using the available survey variables. Factors such as sports-facility availability, green space, transport infrastructure and local deprivation would require additional external data.

### 8.1 The Provision Gradient

The supplementary analysis compared the extent to which demographic composition explained geographical variation across different activities.

| Behaviour | Share of Borough Variation Explained by Composition |
|---|---:|
| Walking | 50% |
| Overall activity | 48% |
| Fitness activities | 45% |
| Outdoor activity | 45% |
| Indoor activity | 44% |
| Team-sport club membership | 25% |
| Cycling | 29% |
| Park use | 18% |
| Volunteering | 15% |

The results indicate that some activities are more closely associated with population characteristics, while others appear more strongly related to geographical and provision-related differences.

Walking showed a relatively strong relationship with demographic composition. In contrast, volunteering and park use showed much lower explanatory shares.

This suggests that activities requiring facilities, organised provision or suitable infrastructure may be more dependent on local conditions than demographic composition alone.

---

## 9. Sensitivity and Additional Validation

### 9.1 Population Projection Shrinkage

The demographic projection framework used a shrinkage weight of 0.5 to balance borough-specific trends against London-wide trends.

A sensitivity analysis tested the full range of shrinkage weights from 0 to 1.

The results showed:

- The London-wide forecast changed by only 0.04 percentage points across the full range.
- Waltham Forest was the most sensitive borough, with a change of approximately 1.3 percentage points.
- All other boroughs showed smaller changes.

This indicates that the London-wide forecast was relatively insensitive to the choice of shrinkage weight.

### 9.2 Non-Disclosure as an Informative Category

The supplementary analysis examined whether non-disclosure of optional demographic information was associated with activity participation.

| Disclosure Behaviour | Share of Sample | Meeting the Activity Guideline |
|---|---:|---:|
| Disclosed all optional items | 88.1% | 65.7% |
| Withheld one item | 11.0% | 48.0% |
| Withheld two or more items | 1.0% | 28.2% |

The results showed a substantial difference in activity participation according to disclosure behaviour.

Rather than automatically removing or imputing these observations, non-disclosure was retained as an explicit category in the analysis.

This helped preserve respondents who might otherwise have been excluded from the modelling dataset.

### 9.3 Summary of Headline Validation Results

| Validation Result | Value | Interpretation |
|---|---:|---|
| Forecast skill against persistence | +0.20 | Better performance than the persistence baseline |
| Calibrated interval coverage | 94% | Close to the nominal 90% interval coverage |
| Corroboration rank correlation | +0.74 | Forecast error was associated with the strength of borough-level place effects |

Together, these results provide evidence of predictive improvement over simple baselines, more realistic uncertainty intervals and support for the proposed demographic forecasting mechanism.

---

## 10. Critical Evaluation

### 10.1 Strengths

The project developed an interpretable forecasting framework suited to the structure and limitations of repeated cross-sectional survey data.

Key strengths include:

- Harmonisation of eight survey waves into a consistent dataset covering 135,497 respondents across 32 London boroughs.
- Comparison of several statistical and machine-learning approaches.
- Selection of an interpretable ordinal model despite the marginally higher predictive score achieved by LightGBM.
- Separation of demographic composition effects from behavioural change.
- Evaluation using an unseen survey wave and rolling-origin backtesting.
- Comparison against persistence and drift baselines.
- Calibration of forecast uncertainty using observed backtesting errors.
- Explicit distinction between forecastable and descriptive outcomes.

### 10.2 Limitations

Several limitations affect the interpretation of the results.

**Repeated cross-sectional survey design**

The survey collects a new sample of respondents in each wave rather than following the same individuals over time. Consequently, changes in activity are observed at population level, not as changes in the behaviour of the same individuals.

**Limited historical observations**

The analysis uses eight annual waves, with several affected by the COVID-19 pandemic. The behavioural trend is therefore estimated from a relatively small number of clean observations.

**Proportional-odds assumption**

The ordinal logistic model assumes that predictor effects remain consistent across the thresholds separating the three activity categories. If these effects differ between thresholds, the model may not fully capture the underlying relationships.

**Demographic projection assumptions**

Future population composition was projected using historical survey-based demographic shares and a shrinkage weight of 0.5. These are analytical projections rather than official ONS or Greater London Authority population projections.

**Unexplained borough variation**

Although the analysis identified geographical differences after accounting for demographic composition, it could not fully explain the underlying causes. External data on facilities, green space, transport and deprivation would be valuable additions.

**Moderate individual-level predictive performance**

The selected model achieved an AUC of approximately 0.70. This indicates moderate predictive discrimination. The framework is intended to support aggregate population-level estimates, not precise predictions about individual respondents.

**Uneven survey coverage across analytical pillars**

Some measures were unavailable or inconsistently measured across the eight waves. Volunteering, indoor/outdoor activity, free-time constraints and health-related variables therefore had limitations that affected their suitability for forecasting.

### 10.3 Interpretation of Forecasts

The forecast results should be treated as indicative estimates rather than exact predictions.

The framework is most useful for understanding broad population-level patterns, identifying demographic inequalities and exploring how demographic and behavioural changes may influence future participation.

The ten-year scenarios are particularly sensitive to assumptions about future behaviour. They should not be interpreted as guaranteed outcomes.

---

## 11. Overall Findings

The project produced several important findings:

1. **London-wide activity is projected to remain broadly stable in the near term.** However, this stability reflects a negative demographic composition effect offset by positive behavioural change.

2. **Demographic inequalities remain substantial.** Socio-economic position, age and disability show particularly important differences in physical activity participation.

3. **Geographical differences persist after accounting for demographic composition.** Approximately half of the between-borough variation was reproduced by the demographic-only model.

4. **Activities differ in how strongly they relate to population composition.** Walking is relatively composition-led, while cycling, park use and volunteering show greater unexplained geographical variation.

5. **Forecasting is not equally reliable across all analytical pillars.** Overall activity and selected demographic and activity measures supported forecasting, while volunteering and several other measures were more appropriately analysed descriptively.

6. **Forecast evaluation requires more than point-forecast accuracy.** Backtesting against simple baselines and calibration of uncertainty intervals provided a more complete assessment of the framework.

Overall, the project demonstrates how repeated cross-sectional survey data can be used to develop an interpretable population-level forecasting framework by combining individual activity propensities with projected demographic composition and behavioural trends.