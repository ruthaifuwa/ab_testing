# A/B Testing: Old vs New landing page

## Overview
This project evaluates whether a new landing page inproves user conversion compared to the existing (old) landing page using a controlled A/B test.

**Business Question:** Does  the new landing page increase the proportion of users who convert? 
**Hypothesis:** 
- **H0 (Null):** There is no difference in conversion rate between the old and new landing pages. `p_new = p_old`
- **H1 (Alternative):** There is a difference in conversion rate between the old and new landing pages. `p_new != p_old`
- **Significance Level:** alpha = 0.05 (95% Confidence)


## Dateset
- **Source:** A/B test experiment log
- **Total Records:** 294,478 rows
- **Records After Cleaning:** 286,690 rows
- **Columns:**
    - `user_id` - Unique user identifier
    - `timestamp` - Time of visit
    - `group` - Experiment group: `control` / `treatment`
    - `landing_page` - Page shown: `old_page` /  `new_page`
    - `converted` - Convertion outcome: `0` (No) / `1` (Yes)


## Methodology
### 1. Data Cleaning
- Checked for missing values - none found.
- Checked for duplicate `user_id` - removed duplicated
- Checked fro mismatched assignments using cross-tabulation of `group` vs `landing_page`:
    - `control` should only see `old_page`
    - `treatment` should only see `new_page`
- Remove mismatched rows to prevent contamination of results.

### 2. Exploratory Data Analysis (EDA)
- Verified balanced assignment: ~147k users per group before cleaning, ~143k per group after cleaning.
- No Sample Ration Mismatched (SRM) detected.
- Visualized conversion rate by group.

### Statistical Testing
- **Test Used:** Two_proportion Z-test.
- **Metric:** Conversin Rate.
- **Confidence Interval:** 95% Confidence Interval for difference in proportions.
- **Power Analysis:** Sample size required to detect a lift from 12% to 14% at 80% power.

## Results

| Group | Visitors | Conversion | Conversion Rate |
| Control (Old Page) | 143,293 | 17,220 | 12.02% |
| Treatment (New Page) | 143,397 | 17,025 | 11.87% |

- **Absolute Difference (Treatment - Control):** -0.14 percentage points
- **Relative Difference:** -1.20%
- **Z-Statistics:** 1.194
- **P-Value:** 0.232
- **95% Confidence Interval:** [-0.38%, +0.90%]

## Conclusion & Recommendation
The new landing page hand a slightly lower conversion rate (11.87%) than the old (12.02%).

Since **p-value (0.232) > 0.05** and the **95% Confidence Interval includes 0**, the difference is **not statistically significant**. The observe difference difference could have occurred by random chance.

**Recommendation: Do NOT launch the new landing page. Keep the old page.**

## Limitations
- The test measures short-term conversion only, not long-term retention or revenue.
- Results may not generalize to different traffic sources or time periods.
- Novelty effect was not measured.

## How to run
1. Clone the repository
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy statsmodels
