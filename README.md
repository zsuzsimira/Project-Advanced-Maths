# Project Advanced Math: Sleep Efficiency & Lifestyle Trade-Offs

## Research Question
Which lifestyle factors —caffeine and alcohol intake, smoking, exercise frequency, bedtime timing, nighttime awakenings- or deep-sleep proportion best explain variance in overall sleep efficiency, and how do daily habits affect Deep sleep versus REM sleep?

## Data Source
- **Dataset:** Sleep Efficiency Dataset (`Sleep_Efficiency.csv`) via Kaggle: https://www.kaggle.com/datasets/equilibriumm/sleep-efficiency
- **Data Cleaning & Normality Check:** Out of 452 original observations, 64 rows with missing entries were removed, leaving **n = 388 complete records** across 10 core variables (with all 452 records evaluated in the supplementary smoking and bedtime checks). A Shapiro-Wilk test confirmed that `Sleep efficiency` is skewed rather than normally distributed ($W = 0.9178, p = 1.00 \times 10^{-13}$), motivating rank-based non-parametric tests alongside regression.

## Analyses Performed (Python in Google Colab)
1. **Multivariable OLS & Ridge Regression:** Standardized all variables (mean = 0, SD = 1) to compare effect sizes on `Sleep efficiency`. Because `Deep sleep % + Light sleep % + REM sleep % = 100%` creates exact linear dependence (singular $X^T X$ matrix), we compared a lifestyle-only Ordinary Least Squares (OLS) model against an $L_2$-regularized Ridge Regression model (cross-validated penalty $\alpha = 11.51$).
2. **Non-Parametric Hypothesis Testing:** Used Kruskal-Wallis H-tests (for 3+ groups: weekly exercise and nighttime awakenings), Mann-Whitney U tests (for 2 groups: alcohol intake and smoking status), and Spearman rank correlation (for continuous age and midnight-shifted bedtime hour) to test for statistically significant shifts in median sleep efficiency.
3. **Sleep-Stage Breakdown (Deep Sleep % vs. REM Sleep %):** Ran separate standardized OLS regressions and non-parametric group tests on `Deep sleep percentage` and `REM sleep percentage` to identify which sleep stage is disrupted by daily habits.

## Main Findings
- **Sleep Stages & Lifestyle Combined Explain 78.06% of Sleep Efficiency:** Lifestyle habits alone explain **44.55%** of variance ($R^2 = 0.4455$), while adding sleep-stage percentages via Ridge regression increases explained variance to **78.06%** ($R^2 = 0.7806$). Higher **Deep sleep %** (`+0.0432`) and **Exercise** (`+0.0097`) boost efficiency, whereas **Light sleep %** (`-0.0466`), **Nighttime awakenings** (`-0.0404`), and **Alcohol** (`-0.0104`) reduce it.
- **Nighttime Awakenings, Alcohol, Smoking, Exercise, and Bedtime Significantly Shift Efficiency:**
  - *Nighttime Awakenings:* Median efficiency drops from **92.0%** (0 awakenings) to **83.0%** (1–2) and **72.0%** (3+ awakenings; $p = 7.93 \times 10^{-33}$).
  - *Alcohol Intake:* Median efficiency drops from **86.0%** (no alcohol) to **72.0%** (any alcohol; $p = 1.30 \times 10^{-11}$).
  - *Smoking Status:* Median efficiency drops from **84.0%** (non-smokers, $n = 298$) to **78.0%** (smokers, $n = 154$; $p = 5.95 \times 10^{-7}$).
  - *Exercise Frequency:* Median efficiency rises from **74.0%** (0 days/wk) to **82.0%** (1–2 days/wk) and **87.0%** (3+ days/wk; $p = 4.18 \times 10^{-6}$).
  - *Later Bedtime Hour:* Going to bed later shows a modest negative correlation with sleep efficiency (Spearman $\rho = -0.1572, p = 7.99 \times 10^{-4}$).
  - *Age & Caffeine:* Neither age (Spearman $\rho = +0.0981, p = 0.0536$) nor caffeine intake showed a strong linear effect.
- **Daily Habits Disrupt Deep Sleep, Not REM Sleep:** Lifestyle variables explain **22.99%** of variance in Deep sleep % ($R^2 = 0.2299$)—with alcohol (`-5.25`), awakenings (`-3.73`), and smoking (**57.0%** vs. **59.0%** median, $p = 2.13 \times 10^{-3}$) lowering median deep sleep from **60.0%** down to **55.0%–57.0%**—while REM sleep % remains nearly constant around **22–23%** ($R^2 = 0.0180$).

## Website
- **Live URL:** https://zsuzsimira.github.io/Project-Advanced-Maths/

## Repository Structure
- `README.md` — Project overview, methodology, main findings, and repository guide
- `Sleep_Efficiency.csv` — Raw dataset downloaded from Kaggle
- `sleep_efficiency_analysis.ipynb` — Google Colab notebook containing all statistical analyses and plotting code
- `figure1_ridge_coefficients.pdf` — Standardized Ridge regression coefficients predicting sleep efficiency
- `figure2_group_comparisons.pdf` — Boxplot comparisons of sleep efficiency across exercise, awakenings, and alcohol groups
- `figure3_sleep_stages_lifestyle.pdf` — Grouped bar chart comparing lifestyle effects on Deep sleep % vs. REM sleep %
- `index.html` — HTML project website
