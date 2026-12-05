**By Nitin Pramnath**

---

## Introduction

This project analyzes the **Power Outages** dataset from Purdue's Laboratory for Advancing Sustainable Critical Infrastructure. It covers **1,534 major power outages** in the continental U.S. from January 2000 to July 2016. For each outage it records when and where it happened, its cause, how long it lasted, and how many customers it affected, plus climate, electricity, economic and population details for the state.

**Central question:** *How does the cause of a major outage relate to how long it lasts, and can we predict an outage's cause from information available when it starts?*

Utilities and emergency planners have to respond fast when the power goes out. Knowing which causes produce the longest outages, and estimating the cause early, helps them send the right crews and warn customers.

| Column | Description |
|---|---|
| `YEAR`, `MONTH` | When the outage happened |
| `U.S._STATE`, `POSTAL.CODE` | State of the outage |
| `NERC.REGION` | North American Electric Reliability Corporation region |
| `CLIMATE.REGION` | NOAA U.S. climate region |
| `ANOMALY.LEVEL` | Oceanic Niño Index (El Niño / La Niña) for the season |
| `CLIMATE.CATEGORY` | warm / normal / cold, based on anomaly level |
| `OUTAGE.START`, `OUTAGE.RESTORATION` | When the outage began and when power was restored |
| `CAUSE.CATEGORY` | Broad cause (severe weather, intentional attack, …) |
| `OUTAGE.DURATION` | Length of the outage (minutes) |
| `CUSTOMERS.AFFECTED` | Number of customers affected |
| `DEMAND.LOSS.MW` | Peak demand lost (megawatts) |
| `TOTAL.PRICE`, `TOTAL.SALES`, `TOTAL.CUSTOMERS` | State electricity price, consumption, customers |
| `PC.REALGSP.STATE`, `UTIL.CONTRI` | Per-capita real GSP; utilities' share of GSP |
| `POPULATION`, `POPPCT_URBAN`, `POPDEN_URBAN` | State population and urbanization |

---

## Data Cleaning and Exploratory Data Analysis

1. Kept the relevant columns and converted numeric columns stored as text to numbers.
2. Combined `OUTAGE.START.DATE` + `OUTAGE.START.TIME` into one `OUTAGE.START` timestamp, and did the same for restoration.
3. Replaced `0` in `OUTAGE.DURATION`, `CUSTOMERS.AFFECTED` and `DEMAND.LOSS.MW` with missing values. A *major* outage lasting 0 minutes or affecting 0 customers is almost certainly an unrecorded value.
4. Added `DURATION.HOURS` and `START.HOUR`.

| YEAR | MONTH | U.S._STATE | CLIMATE.REGION | CAUSE.CATEGORY | OUTAGE.DURATION | CUSTOMERS.AFFECTED | OUTAGE.START |
|---|---|---|---|---|---|---|---|
| 2011 | 7 | Minnesota | East North Central | severe weather | 3060 | 70000 | 2011-07-01 17:00:00 |
| 2014 | 5 | Minnesota | East North Central | intentional attack | 1 | NaN | 2014-05-11 18:38:00 |
| 2010 | 10 | Minnesota | East North Central | severe weather | 3000 | 70000 | 2010-10-26 20:00:00 |
| 2012 | 6 | Minnesota | East North Central | severe weather | 2550 | 68200 | 2012-06-19 04:30:00 |
| 2015 | 7 | Minnesota | East North Central | severe weather | 1740 | 250000 | 2015-07-18 02:00:00 |

*(Selected columns shown; the cleaned DataFrame has 25 columns.)*

### Univariate Analysis

<iframe src="assets/cause-counts.html" width="800" height="500" frameborder="0"></iframe>

Severe weather causes about half of all major outages; intentional attacks are a distant second.

### Bivariate Analysis

<iframe src="assets/duration-by-cause.html" width="800" height="500" frameborder="0"></iframe>

Fuel supply emergencies and severe weather produce the longest typical outages; intentional attacks and islanding usually end within a few hours.

### Interesting Aggregates

Percent of each climate region's outages by cause:

| CLIMATE.REGION | equipment failure | fuel supply emergency | intentional attack | islanding | public appeal | severe weather | system operability disruption |
|---|---|---|---|---|---|---|---|
| Central | 3.5 | 2.0 | 19.0 | 1.5 | 1.0 | 67.5 | 5.5 |
| East North Central | 2.2 | 3.6 | 14.5 | 0.7 | 1.4 | 75.4 | 2.2 |
| Northeast | 1.4 | 4.0 | 38.6 | 0.3 | 1.1 | 50.3 | 4.3 |
| Northwest | 1.5 | 0.8 | 67.4 | 3.8 | 1.5 | 22.0 | 3.0 |
| South | 4.4 | 3.1 | 12.2 | 0.9 | 18.3 | 49.3 | 11.8 |
| Southeast | 3.3 | 0.0 | 5.9 | 0.0 | 3.3 | 77.1 | 10.5 |
| Southwest | 5.4 | 2.2 | 69.6 | 1.1 | 1.1 | 10.9 | 9.8 |
| West | 9.7 | 7.8 | 14.3 | 12.9 | 4.1 | 32.3 | 18.9 |
| West North Central | 5.9 | 5.9 | 23.5 | 29.4 | 11.8 | 23.5 | 0.0 |

Severe weather dominates in the Southeast and East North Central (over 75%), while intentional attacks make up about two-thirds of outages in the Southwest and Northwest. So location should help predict an outage's cause.

---

## Assessment of Missingness

**NMAR:** I believe `CUSTOMERS.AFFECTED` is likely **NMAR**. Outages that affect few customers (e.g. attacks that only damage equipment, or public appeals to conserve power) may have nothing to count, so utilities leave the field blank. Whether a value is missing likely depends on how small the value is. Utilities' original incident reports (e.g. DOE Form OE-417) or a flag for whether a count was estimated could make this missingness MAR.

**Missingness dependency** (`OUTAGE.DURATION`, ≈ 9% missing):

- vs. **`CAUSE.CATEGORY`** (TVD): observed TVD ≈ 0.47, p-value ≈ 0. Missingness of duration **depends on** cause. 63% of missing durations are intentional attacks, compared with 24% of recorded ones.
- vs. **`ANOMALY.LEVEL`** (absolute difference in means): observed ≈ 0.006, p-value ≈ 0.93. No evidence that missingness depends on anomaly level.

<iframe src="assets/missingness-cause-tvd.html" width="800" height="500" frameborder="0"></iframe>

---

## Hypothesis Testing

- **Null:** Severe-weather outages and other outages have the same duration distribution.
- **Alternative:** Severe-weather outages last longer on average.
- **Test statistic:** Difference in mean duration (severe weather − other); **α = 0.05**; permutation test, 10,000 shuffles.
- **Result:** Observed difference ≈ 2,400 minutes (≈ 40 hours); **p-value ≈ 0**. We reject the null. The data are consistent with severe-weather outages lasting longer on average, though this doesn't prove severe weather causes the longer outages.

A difference in means directly measures "lasts longer on average", and a permutation test needs no assumptions about the very skewed duration distribution.

<iframe src="assets/hypothesis-test.html" width="800" height="500" frameborder="0"></iframe>

---

## Framing a Prediction Problem

Predict **`CAUSE.CATEGORY`**, a **multiclass classification** problem with 7 classes. A quick estimate of the cause helps utilities decide whether to dispatch repair crews, alert security, or contact fuel suppliers. Features are limited to what's known when an outage starts (time, location, climate, state economic/electricity data). Duration, customers affected, demand loss and the detailed cause are excluded. Metric: **weighted F1-score**, because the classes are imbalanced (severe weather ≈ 50%) and accuracy would reward always guessing the majority class.

---

## Baseline Model

A `DecisionTreeClassifier(max_depth=5)` in an `sklearn` `Pipeline` with two features: `MONTH` (quantitative, passed through) and `CLIMATE.REGION` (nominal, one-hot encoded). It has 1 quantitative, 0 ordinal and 1 nominal feature. On a held-out 25% test set it reaches a **weighted F1 ≈ 0.49** (accuracy ≈ 0.58), compared with ≈ 0.33 for always predicting "severe weather". It isn't a good model yet: it only ever predicts severe weather or intentional attack and misses every rarer cause.

---

## Final Model

The final model is a **random forest classifier** in a single `sklearn` `Pipeline`. It averages many decision trees, so it can pick up interactions (such as summer *and* the Southeast) without overfitting as much as one deep tree.

**Features**, all known when an outage starts:
- **Nominal, one-hot encoded:** `CLIMATE.REGION`, `NERC.REGION`, `U.S._STATE`, `CLIMATE.CATEGORY`
- **Quantitative, left as-is:** `YEAR`, `ANOMALY.LEVEL`, `TOTAL.PRICE`, `PC.REALGSP.STATE`, `UTIL.CONTRI`, `POPULATION`, `POPPCT_URBAN`, `POPDEN_URBAN`

**Engineered features, and why they fit how outages happen:**
1. **Cyclical month** (sine/cosine of `MONTH`). December and January share a winter storm season, but 12 and 1 are far apart as numbers. Putting months on a circle keeps the seasons together.
2. **Cyclical start hour** (sine/cosine of `START.HOUR`). For the same reason, 11 PM and 1 AM should be close. Afternoon thunderstorms, nighttime vandalism and peak-load problems all follow daily patterns.
3. **Weekend flag.** Grid demand, utility staffing and the kinds of incidents reported differ on weekends. For example, public appeals to cut usage happen on high-demand weekdays.
4. **Electricity sales per customer** (`TOTAL.SALES / TOTAL.CUSTOMERS`). This measures how heavily a state's grid is used, which relates to system stress (operability disruptions, public appeals) more directly than total sales or customer counts alone.

Missing values are filled inside the pipeline: the median for numeric features, the most frequent value for categorical ones. Numeric features aren't scaled, because rescaling doesn't change a tree's splits.

**Hyperparameter tuning:** `GridSearchCV` with 5-fold stratified cross-validation on the training set, scored by weighted F1, over these settings:
- `max_depth` ∈ {10, 20, None}
- `min_samples_leaf` ∈ {1, 2, 5}
- `n_estimators` ∈ {200, 400}
- `class_weight` ∈ {None, balanced}

The first two control how complex each tree is (the overfitting/underfitting tradeoff), the number of trees controls stability, and class weighting tests whether upweighting rare causes helps. The best combination was **200 trees, max depth 20, minimum leaf size 1, no class weighting**, with a cross-validated weighted F1 of about 0.68.

**Improvement over the baseline:** on the same held-out test set, weighted F1 rose from **0.49 to 0.67**, and accuracy rose from 0.58 to 0.70. The baseline only ever predicted severe weather or intentional attack. The final model also recognizes public appeals (F1 ≈ 0.65) and some equipment failures and system operability disruptions, and it identifies intentional attacks much more reliably (F1 0.53 → 0.73). Islanding and fuel supply emergencies are still hard: they're rare, and little that's known at the start of an outage sets them apart.

<iframe src="assets/confusion-matrix.html" width="800" height="600" frameborder="0"></iframe>

---

## Fairness Analysis

**Does the final model perform worse for outages in more urban states?**

- **Group X:** test-set outages in states at or above the median urban population share (`POPPCT_URBAN` ≥ 84%)
- **Group Y:** test-set outages in states below that median
- **Evaluation metric:** weighted F1
- **Null hypothesis:** The model is fair. Its weighted F1 is the same for both groups, and any difference is due to random chance.
- **Alternative hypothesis:** The model is unfair. Its weighted F1 differs between the two groups.
- **Test statistic:** weighted F1 (X) − weighted F1 (Y), two-sided
- **Significance level:** 0.05
- **Method:** permutation test, shuffling group labels 5,000 times while keeping the model's predictions fixed

**Result:** weighted F1 was about **0.60 for more urban states** and **0.74 for less urban states** (difference ≈ −0.14). The **p-value ≈ 0.008**, so we **reject the null hypothesis**. The data suggest the model performs worse for outages in more urban states. A likely reason is the cause mix: 59% of less-urban test outages are severe weather, which the model predicts well, compared with 41% in more urban states, where harder classes like system operability disruptions are more common. This doesn't prove the model is biased, but its predictions deserve less trust for urban states.

<iframe src="assets/fairness-test.html" width="800" height="500" frameborder="0"></iframe>
