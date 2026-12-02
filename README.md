# First-Year Persistence: Explanatory Analysis and Early-Alert Model

R / Quarto code for two analyses of first-year (FTIC) student persistence, where persistence means
being enrolled the following fall:

1. **Explanatory analysis** (`ml_explanatory.qmd`). Which co-curricular activities are associated
   with persistence, after adjusting for entry characteristics and fall academics? A logistic
   regression is the primary model; random forest and XGBoost are used to check its assumptions.
2. **Predictive early-alert model** (`predictive_model.qmd`). In early January, which first-year
   students are most at risk of not returning next fall, so that support can be offered in spring?

> **Code only.** The student-level data, the saved model, score files and all results are
> confidential and are not in this repository. The code will not run without the original data.
> Results sections in the qmd files are replaced with a description of what they contain.

All explanatory results are **adjusted associations, not causal effects**: students choose their
involvement.

## Files

| File | What it is |
|---|---|
| `ml_explanatory.qmd` | Logistic models m1 to m3 with average marginal effects (AMEs), then random forest and XGBoost checks: counterfactual AMEs for all three models, 200-rep bootstrap CIs, partial dependence / ICE / SHAP, Friedman's H interactions, a mediator check, a timing check and a GPR spline. |
| `predictive_model.qmd` | Early-alert model with temporal validation (train on one cohort, test on the next), four candidate models, paired bootstrap comparisons, calibration, a fairness audit, outreach cut-offs, risk tiers, training vs. test curves, variable importance, and a saved model with all student data stripped. |
| `predictive_model_walkthrough.md` | Chunk-by-chunk guide to `predictive_model.qmd`: what each part does and how to read each output. |
| `score_students.qmd` | What-if tool: scores made-up student profiles with the saved model. |
| `score_input.csv` | Made-up profiles for the what-if tool (no real students). |
| `score_allowed_values.csv` | Allowed values and meaning of each `score_input.csv` column. |

## Methods in brief

**Explanatory**

- Nested logistic regressions: entry characteristics, then fall GPR and hours, then co-curriculars.
- Effects reported as counterfactual AMEs in percentage points, defined the same way for logistic,
  random forest (`ranger`) and XGBoost, so the three can be compared directly.
- Uncertainty from 200 nonparametric bootstrap refits of all three models (cached to disk).
- Functional form checked with partial dependence, ICE and SHAP; interactions with Friedman's H.
- Robustness: refit without GPR and hours (mediator check), and on students still enrolled in spring
  (timing check, because some activities happen in spring).

**Predictive**

- Prediction point: early January. Only predictors known by then are used, to avoid leakage.
- Temporal holdout: train on one cohort, test once on the next, plus a reverse-direction check.
- Candidates: academics-only logistic, full logistic, logistic without demographics, and XGBoost
  (number of trees tuned by 5-fold CV inside the training cohort).
- Metrics for a rare outcome: ROC-AUC, PR-AUC, top-10% capture, Brier score, calibration slope.
  Accuracy is not used.
- Paired bootstrap (1,000 resamples) for model differences; fairness audit by first-generation
  status, ethnicity and sex; small-cell suppression (fewer than 10) in every table.

## Running it

R packages: tidyverse, here, splines, knitr, xgboost, ranger, marginaleffects, shapviz, hstats,
car, performance, patchwork. Paths use `here()`. `set.seed(2026)` throughout.

Columns the saved model needs for scoring:

| Column | Values |
|---|---|
| `Students_Primary_College` | One of the colleges the model was fit on |
| `ACT_SAT_Equivalent`, `High_School_Percentile` | Numbers |
| `substantial_college_credit` | `"0"` / `"1"` |
| `Cumulative_GPR_at_end_of_term`, `TAMU_Passed_Hours` | End-of-fall GPR and passed hours |
| `fsl_flag` | `"Non-Greek Life Students"` / `"Greek Life Students"` |
| `housing` | Built from `Corps` and `reslife`: on campus not Corps / Corps / off campus |
| `rec_swipes_bin` | `"Non-user"`, `"Light user (less than once per week)"`, `"Medium user (about once a week)"`, `"Heavy user (more than once per week)"` |
| `fc_participant` | `"0"` / `"1"` |

Testing the model each year also needs the outcome (`persistence_fct`), `latest_gpr_semyear` (for
the spring-enrolled check only) and sex, ethnicity and first-generation status (for the fairness
audit only).
