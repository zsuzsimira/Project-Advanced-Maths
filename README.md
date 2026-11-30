# Project Advanced Math: Sleep Efficiency & Lifestyle Trade-Offs

## Research Question
Which lifestyle factors —caffeine and alcohol intake, smoking, exercise frequency, bedtime timing, nighttime awakenings-  or sleep stages best explain variance in overall sleep efficiency, and how do daily habits affect Deep sleep versus REM sleep?

## Data Source & Reproducibility
- **Dataset:** Sleep Efficiency Dataset (`Sleep_Efficiency.csv`) via Kaggle: https://www.kaggle.com/datasets/equilibriumm/sleep-efficiency
- **Reproducibility:** The raw CSV file (`Sleep_Efficiency.csv`) is included directly in the root of this repository alongside the complete Google Colab  (`sleep_efficiency_analysis.ipynb`). Running the notebook cells top-to-bottom reproduces all statistical outputs and exports all three vector figures.

## Step-by-Step Code  (`sleep_efficiency_analysis.ipynb`)
1. **Step 1 — Data Loading, Cleaning & Normality Check:** Loads `Sleep_Efficiency.csv` using `pandas` and removes 64 rows with missing entries, leaving **n = 388 complete records** across 10 core variables. Runs a Shapiro-Wilk test (`scipy.stats.shapiro`) on `Sleep efficiency`, confirming a skewed distribution ($W = 0.9178, p = 1.00 \times 10^{-13}$) that motivates median-based non-parametric tests.
2. **Step 2 — Standardization & OLS vs. Ridge Regression:** Scales all predictors to mean 0 and standard deviation 1 (`StandardScaler`) so regression coefficients are directly comparable. Because `Deep sleep % + Light sleep % + REM sleep % = 100%` creates exact linear dependence (a singular $X^T X$ matrix), the script fits both a lifestyle-only Ordinary Least Squares (`LinearRegression`) model and an $L_2$-regularized cross-validated Ridge Regression (`RidgeCV`, $\alpha = 11.51$) model across all 9 predictors.
3. **Step 3 — Non-Parametric Hypothesis Tests:** Partitions participants into habit groups for weekly exercise (`0`, `1–2`, `3+` days/wk), nighttime awakenings (`0`, `1–2`, `3+` times), and alcohol consumption (`No Alcohol` vs. `Any Alcohol`), then computes Kruskal-Wallis H-tests (`stats.kruskal`) for the ones with 3 groups, Mann-Whitney U tests (`stats.mannwhitneyu`) for alcohol consumption with two groups, and Spearman rank correlation (`stats.spearmanr`) for age being a continuous variable.
4. **Step 4 — Sleep-Stage Regression & Group Breakdown:** Fits separate standardized OLS regressions and non-parametric median tests predicting `Deep sleep percentage` and `REM sleep percentage` from daily lifestyle variables to determine which sleep stage is disrupted by habits.
5. **Step 5 — Vector PDF Figure Generation:** Uses `matplotlib` to format and export three annotated vector PDF figures (`figure1_ridge_coefficients.pdf`, `figure2_group_comparisons.pdf`, and `figure3_sleep_stages_lifestyle.pdf`).
6. **Step 6 — Supplementary Smoking & Bedtime Analysis:** Evaluates all $n = 452$ records with valid smoking and bedtime entries using a Mann-Whitney U test (`Smoking status`: `"Yes"` vs. `"No"`) and shifts post-midnight bedtimes (`00:00–06:00` $\rightarrow$ `24:00–30:00`) to compute Spearman rank correlations with sleep efficiency and sleep stages.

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
- `README.md` — Project overview, step-by-step code walkthrough, main findings, and repository guide
- `Sleep_Efficiency.csv` — Raw dataset downloaded from Kaggle
- `sleep_efficiency_analysis.ipynb` — Google Colab / Python notebook containing all statistical analyses and plotting code
- `figure1_ridge_coefficients.pdf` — Standardized Ridge regression coefficients predicting sleep efficiency
- `figure2_group_comparisons.pdf` — Boxplot comparisons of sleep efficiency across exercise, awakenings, and alcohol groups
- `figure3_sleep_stages_lifestyle.pdf` — Grouped bar chart comparing lifestyle effects on Deep sleep % vs. REM sleep %
- `index.html` — HTML project website
