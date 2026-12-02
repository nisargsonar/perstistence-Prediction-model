# Walkthrough: `predictive_model.qmd` (the early-alert model)

This guide explains what each part of `predictive_model.qmd` does, why it is there, and how to read
what it prints. Read it with the qmd open beside it; line numbers refer to the qmd.

For an overview of the repository, see `README.md`. Results are omitted from this public version.

---

## The big picture

The question: **in early January, which first-year students are most likely not to return next
fall?** The answer is used to offer support during spring.

The file does five things, in order:

```
1. Load data          one row per first-year student, outcome = left (1) or stayed (0)
        |
2. Train models       on the 2024-25 cohort only
        |
3. Test models        on the 2025-26 cohort, which the models never saw
        |
4. Choose and check   pick the best model, check calibration, fairness, stability,
        |             and decide how many students to flag
        |
5. Refit and save     refit the chosen model on both cohorts, save it for scoring new cohorts
```

Step 3 is the most important. Training on last year and testing on this year copies how the model
will actually be used: built on past students, applied to new ones. The test numbers are therefore an
honest estimate of real-world performance.

---

## Words used in this guide

| Term | Meaning |
|---|---|
| **Risk** | The model's predicted probability that a student does **not** persist, e.g., 0.07 = 7%. |
| **Training cohort** | The students the model learns from (2024-25). |
| **Test cohort** | The students used only to grade the model (2025-26). |
| **Logistic regression** | A standard model for yes/no outcomes. Each predictor gets one coefficient, so it is easy to explain. |
| **Odds ratio (OR)** | How a predictor changes the odds of leaving, holding the other predictors fixed. Above 1 = higher risk, below 1 = lower risk. 0.5 means about half the odds. |
| **Spline** | Lets GPR have a different slope below and above 3.0, instead of one straight line. |
| **XGBoost** | A machine-learning model (many small decision trees). Used as a challenger to see whether a more flexible model does better. |
| **ROC-AUC** | Pick one student who left and one who stayed at random. AUC is the chance the leaver gets the higher risk. 0.5 = coin flip, 1.0 = perfect. |
| **PR-AUC** | How pure the top of the risk list is. A random list scores the base rate (the share who leave), so compare against that, not against 1. |
| **Top-10% capture** | If we flag the 10% highest-risk students, the share of all leavers we reach. The most practical metric. |
| **Brier score** | Average squared error of the risks. Lower is better. Compare with predicting the average rate for everyone. |
| **Calibration** | Whether risks mean what they say: of students given 20% risk, about 20% should leave. |
| **Bootstrap CI** | Resample the students 1,000 times and recompute. The middle 95% of results is the confidence interval. If it includes 0, the difference may be noise. |
| **Tier** | High = top 10% of risk, Medium = next 20%, Low = remaining 70%. |

---

## Chunk by chunk

### Header (lines 1–11)

Quarto settings, not R code.

- `toc: true` adds a table of contents.
- `embed-resources: true` packs everything into one HTML file, so the report can be opened anywhere.
- `warning: false` and `message: false` keep package messages out of the report.

### Introduction text (lines 13–27)

States the goal and the design decisions. Two points matter most:

- **Accuracy is not used.** Only a small share of students leave, so predicting "everyone stays" is
  highly accurate and useless.
- **Privacy rule:** the report shows aggregates only. Any group with fewer than 10 students in a cell
  is hidden.

### `setup` (lines 29–69): load packages and data

| Lines | What happens |
|---|---|
| 31–35 | Load packages: `tidyverse` (data handling and plots), `here` (file paths that work on any computer), `splines` (the GPR spline), `xgboost` (the challenger model), `knitr` (tables). |
| 37 | `set.seed(2026)` makes anything random (cross-validation, bootstrap) give the same result every run. |
| 38 | Use all but one CPU core for XGBoost, so the computer stays usable. |
| 40 | Read the cleaned data file. `here()` builds the path from the project folder. **When a new data export arrives, change the file name here.** |
| 43 | Create the outcome `left`: 1 if the student did not persist, 0 otherwise. The model predicts the chance of 1. |
| 47 | Safety check: stop if any Corps student is recorded as living off campus. Corps students always live on campus, so this should never happen. |
| 48–58 | Combine `Corps` and `reslife` into one `housing` variable with three levels. "On campus, not Corps" is listed first, so it is the comparison group. |
| 60–65 | Fixed colors for the four models, so each model has the same color in every plot. |
| 66–68 | Plot style. |

### `predictors` (lines 90–115): choose predictors and split the cohorts

The text above the chunk (lines 71–88) lists what is used and, just as important, what is **not**
used and why. The rule: only information known by early January. Big Event, touchpoints,
leadership, intramurals and MUSA are counted over the whole year, so using them would let spring
information leak into a January prediction.

| Lines | What happens |
|---|---|
| 92–100 | `demo_vars`: entry characteristics (college, sex, ethnicity, first-gen, ACT/SAT, high school percentile, college credit). |
| 101 | `acad_vars`: end-of-fall GPR and fall passed hours. |
| 102 | `fall_vars`: Greek life, housing, fall rec use, Fish Camp. |
| 103 | `pred_vars`: all of the above together. |
| 105–106 | **The key split.** `train` = 2024-25 students, `test` = 2025-26 students. |
| 108–114 | Print a small table: students and leavers in each cohort. |

**What you see:** the Cohorts table: students and leavers in each cohort.

### `fit-logistic` (lines 119–139): fit three logistic models

| Lines | What happens |
|---|---|
| 122 | The GPR spline: a straight line from 0 to 3.0, then a different straight line from 3.0 to 4.0. The explanatory analysis showed GPR matters a lot below 3.0 and little above it. |
| 123–128 | `make_formula()` turns a list of variable names into a model formula, `left ~ ...`, swapping in the spline for GPR. |
| 130 | `m_acad`: academics only (GPR and hours). The baseline: how far do grades alone get us? |
| 131 | `m_full`: every predictor. |
| 134–138 | `m_nodemo`: every predictor **except** sex, ethnicity and first-gen. Tests whether demographics add anything. This is the model that is eventually chosen. |

All three use `data = train`, so they learn from 2024-25 only.

### `fit-xgb` (lines 141–189): fit the XGBoost challenger

| Lines | What happens |
|---|---|
| 144–150 | `encode()`: XGBoost only accepts numbers, so each category becomes its own 0/1 column (e.g., one column per college). |
| 151–153 | Build the training and test inputs, and attach the outcome to the training data. |
| 156–166 | XGBoost settings, kept conservative so it does not memorize the training data: small learning steps (`eta = 0.05`), shallow trees (`max_depth = 3`), and each tree sees a random 80% of students and predictors. |
| 169–179 | **Choose the number of trees** with 5-fold cross-validation **inside the training cohort**. Trees are added until 50 in a row bring no improvement. The test cohort is not touched. |
| 181–187 | Fit the final XGBoost on all training students with that number of trees. |
| 188 | Print the number of trees chosen. |

### `test-metrics` (lines 205–263): grade every model on the test cohort

This is the core result.

| Lines | What happens |
|---|---|
| 207–213 | `risk`: one row per test student, with the actual outcome and each model's predicted risk. |
| 216–221 | `roc_auc()`: computes ROC-AUC from ranks (the standard Mann-Whitney formula). |
| 222–226 | `pr_auc()`: sort students from highest to lowest risk; at each leaver, compute the share of leavers so far; average those shares. |
| 227 | `top10_capture()`: leavers in the top 10% of risk, divided by all leavers. |
| 228 | `brier()`: average of (risk − outcome)². |
| 229–231 | `cal_slope()`: regresses the actual outcome on the model's risk. A slope of 1 means risks are spread correctly; below 1 means too extreme. |
| 233–241 | `metrics()`: runs all five on one model. |
| 244 | Flag test students who were still enrolled in spring. **Only used to split the evaluation, never as a predictor.** |
| 245–248 | Two evaluation groups: all test students, and spring-enrolled students only. |
| 250–262 | Compute every metric for every model in both groups and print one table. |

**Why the spring group matters:** by January, students who left after fall are already known. The
spring-enrolled group, who are still here and might still leave, is the harder and more useful test.

**What you see:** one row per model and test group with the five metrics. Compare PR-AUC with the
base rate, compare Brier with predicting the average for everyone, and check that the calibration
slope is close to 1.

### `compare-models` (lines 268–325): are the differences real?

| Lines | What happens |
|---|---|
| 270–275 | Draw 1,000 resamples of the test students (sampling with replacement). The same resamples are reused for every comparison. |
| 277–286 | `boot_diff(a, b, f)`: in each resample, compute metric `f` for model `a` minus model `b`. Returns the actual difference and its 95% interval. Because both models are scored on the same resampled students, the interval is for the difference itself. |
| 288–324 | Three comparisons, each on PR-AUC and top-10% capture: XGBoost vs. full logistic, full logistic vs. academics only, and no demographics vs. full logistic. |

**How to read it:** if the interval includes 0, the difference is within noise. When the more complex
model's advantage is within noise, the simpler model is kept.

### `fish-camp` (lines 329–344): does Fish Camp add anything?

| Lines | What happens |
|---|---|
| 331 | `m_nofc`: the chosen model with Fish Camp removed. |
| 332 | Score the test students with it. |
| 334–341 | Same paired bootstrap: with Fish Camp minus without. |
| 343 | Remove the temporary column so later plots show only the four main models. |

**What you see:** the difference in each metric with and without Fish Camp, with a 95% CI. If the CI
includes 0, the gain may be noise.

### `calibration` (lines 352–378): can the risks be read as real probabilities?

| Lines | What happens |
|---|---|
| 356 | Reshape so each row is one student × one model. |
| 357 | Within each model, sort students into 10 equal groups (deciles) by risk. |
| 358–363 | For each decile: average predicted risk and the share who actually left. |
| 364 | **Privacy rule:** hide deciles with fewer than 10 leavers. |
| 365–377 | Plot predicted (x) against observed (y). |

**How to read it:** points on the dashed diagonal mean "a 10% risk really means about 10%".

### `fairness` (lines 392–435): does the model treat groups fairly?

Sex, ethnicity and first-gen are **not** in the chosen model, but they are used here to audit it.

| Lines | What happens |
|---|---|
| 395–396 | Flag the top 10% of risk for the given model. |
| 397–416 | For each group of first-gen, ethnicity and sex: students, leavers, flagged, flagged leavers, observed rate, predicted rate, flag rate and capture. |
| 419 | Run for the full model and the no-demographics model. |
| 420 | **Privacy rule:** hide groups with fewer than 10 leavers, flagged students or flagged leavers. |

**How to read it:**

- **Observed vs. predicted** close together means the model neither over- nor under-estimates
  that group.
- **Capture** gaps mean the model misses at-risk students in some groups more than others.

### `reverse-check` (lines 442–455): is the model stable across years?

| Lines | What happens |
|---|---|
| 444 | Refit the chosen model on 2025-26. |
| 445–454 | Compare the normal direction (train 2024-25, test 2025-26) with the reverse (train 2025-26, test 2024-25). |

**How to read it:** similar scores in both directions mean the model does not depend on one
particular year.

### `cutoffs` (lines 465–485): how many students to flag?

Almost no student reaches 50% risk, because few students leave. So the cut-off is set by **outreach
capacity**: how many students can staff actually contact?

| Lines | What happens |
|---|---|
| 466–467 | The chosen model's test risks, and who actually left. |
| 469–481 | For lists of the top 5%, 10%, 20% and 30%: the risk cut-off, students flagged, leavers caught and missed, % of leavers caught, and % of flagged students who left. |

The trade-off: a longer list catches more leavers but includes more students who would have stayed
anyway.

### `risk-tiers` (lines 489–507): High, Medium, Low

| Lines | What happens |
|---|---|
| 491–495 | Cut at the 70th and 90th percentile of risk: top 10% = High, next 20% = Medium, rest = Low. |
| 497–506 | For each tier: students, leavers, average predicted risk, actual rate. |

**How to read it:** if predicted and actual rates are close in every tier, the tiers mean what they say.

### `top10-breakdown` (lines 509–533): inside the outreach list

The top 10% is the High tier. This chunk splits it by rank: top 1%, 1-2%, 2-5% and 5-10%. For each
band it shows students, leavers, the lowest risk in the band, the average predicted risk and the
share who actually left. Bands with fewer than 10 leavers or 10 stayers are hidden.

**How to read it:** if the actual rate rises steeply toward the top of the list, start outreach at
the top when capacity is limited.

### `train-vs-test` (lines 535–578): how the model does on seen vs. unseen students

| Lines | What happens |
|---|---|
| 542 | Score the training students (2024-25) with the model built on them. |
| 544–550 | One table: every metric on the training cohort (seen) and the test cohort (unseen). |
| 552–561 | Sort students from highest to lowest risk, and record the share of all leavers found after each 5% of students contacted. Each point is a group of students, never an individual, so no student-level data is plotted. |
| 562–563 | Add a starting point at 0, and a "perfect model" line that finds every leaver first. |
| 565–577 | Plot both cohorts, with a random list (dashed) and a perfect model (dotted) for reference. |

**How to read it:**

- **The closer the curve is to the top left, the better.** The dashed diagonal is what a random list
  would find.
- **Close training and test curves** mean the model is not overfitting: it works about as well on
  new students as on the students it learned from.
- **The gap to the dotted line is what no model can close with this data.** See "Why is
  precision so low?" in the questions at the end.

### `write-scores` (lines 585–601): student-level file (contains UINs)

Writes `risk_scores_test_2025-26.csv`: for each 2025-26 student, their risk, rank (1 = highest),
tier, whether they were flagged, and what actually happened. It is useful for checking individual
cases, but **it contains UINs: keep it in this folder and do not email or share it.** Nothing
student-level appears in the report.

### `final-model` (lines 610–619): refit on both cohorts

| Lines | What happens |
|---|---|
| 612 | Testing is done, so the chosen model is refit on **both** cohorts. More data gives more stable estimates for scoring future students. |
| 614–618 | Print odds ratios with 95% CIs. |

**How to read it:** odds ratios above 1 mean higher risk of **not** persisting, below 1
lower risk.

These are **adjusted associations, not causal effects**: students choose these activities. The two
GPR rows are spline pieces and are hard to read on their own; see the GPR plot in
`ml_explanatory.qmd`.

### `importance` (lines 621–661): which variables matter most

| Lines | What happens |
|---|---|
| 630–641 | Readable names for each variable, for the table and chart. |
| 643 | `drop1()` removes each variable from the final model in turn and measures how much worse the model fits (likelihood-ratio χ²). |
| 644–650 | Turn each variable's χ² into a share of the total, so the shares add up to 100%. |
| 652–654 | Print the table. |
| 656–660 | Bar chart of the same numbers, largest at the top. |

**How to read it:**

- Shares add up to 100%; a larger share means the model leans on that variable more.
- **Importance means "helps the model tell leavers from stayers", not "causes persistence".**
- **Importance and accuracy gain are different things.** A variable can be strongly associated
  with the outcome but change the top of the risk list very little, if another variable (such as
  GPR) already does most of the ranking.

### `save-model` (lines 665–705): save the model without student data

| Lines | What happens |
|---|---|
| 667–680 | Copy the model and delete every part that holds student-level data (the data, fitted values, residuals and so on). What is left is the coefficients and the formula, about 10 KB. |
| 681–684 | Safety check: the stripped model must give exactly the same predictions as the full one. |
| 686–689 | Save it as `persistence_risk_model.rds`. `score_students.qmd` and new-cohort scoring both use this file. |
| 695–704 | `score_cohort()`: a small helper to score a new cohort. It returns each student's risk, rank and top-10% flag. |

### Text sections at the end (line 707 to the end)

- **Results so far:** the findings in plain language (omitted in this public version).
- **Data issues to fix:** known problems in the source data.
- **Next steps:** what to do next.

---

## How to use it

### Rerun the report

1. Open the project so that `here()` points to `Student Affairs Impact Framework`.
2. Open `predictive_model.qmd` and click **Render** (or Run All). It takes about 2 minutes.
3. Outputs:
   - the HTML report;
   - `persistence_risk_model.rds` (**overwritten**);
   - `risk_scores_test_2025-26.csv` (**overwritten**, contains UINs).

### Common changes

| You want to | Change |
|---|---|
| Use a new data export | The file name on line 40. |
| Test on a newer cohort (yearly recheck) | The `train` and `test` lines (105–106), e.g. train on all earlier cohorts and test on the newest. |
| Try another outreach list size | Add a share to `c(0.05, 0.10, 0.20, 0.30)` on line 469. |
| Score a new cohort in January | Don't edit this file. Load `persistence_risk_model.rds`, build `housing` as in the setup chunk, and use `score_cohort()`. |
| Try a "what if" student profile | Don't edit this file. Edit `score_input.csv` and run `score_students.qmd`. |

### Don't

- Don't add predictors that are only known after January (spring grades, full-year touchpoints).
  They make the model look better in testing and fail in real use.
- Don't tune the model by looking at test results again and again. The test cohort is only honest if
  it is used once.
- Don't share `risk_scores_*.csv` files. They contain UINs.

---

## Questions teammates usually ask

**Why is no one above 50% risk? Is the model broken?**
No. Only a small share of students leave, so even the highest-risk students usually stay. A risk
several times the average is already high.

**Why is precision so low? Would more data fix it?**
Mostly no. Three reasons:

1. **Leaving is rare, which caps precision.** If a top-10% list has more places than there
   are leavers, even a perfect model cannot fill it with leavers. Compare precision with the base
   rate, not with 100%.
2. **Many leavers look fine in January.** Some leavers have good fall grades and land in the Low
   tier. They probably leave for reasons not in the data, such as money, family, health or
   transfer plans.
3. **More data barely helps.** A learning curve (training on growing shares of the training cohort)
   flattens out, and XGBoost, which can find more complex patterns, does no better.

What would help is **new kinds of information**, not more of the same: fall-only involvement counts
(needs dated touchpoints), financial aid holds or unmet need, a fall check-in survey, or advising and
early-grade alerts.

**Most flagged students stay. Is the model wrong about them?**
The model identifies a group with higher risk, not individuals who will leave. Flagged students leave at
several times the overall rate, but most still stay. Treat the flags as "worth a check-in", never as a
verdict.

**Why logistic regression and not machine learning?**
XGBoost was tested and did no better. Logistic regression is easier to explain and to check, and
each predictor's effect can be read directly.

**Why leave out sex, ethnicity and first-gen?**
They added no accuracy, and the full model over-predicted first-gen risk. They are still used to
audit fairness.

**Does this show that Fish Camp or Greek life keeps students enrolled?**
No. At most it shows that participants persist more than similar non-participants. Students choose
to take part, so other differences may explain it.

**Why can't some students be scored?**
The model needs every predictor. Students missing high school
percentile or ACT/SAT get no score. A model without those two predictors would cover more students.
