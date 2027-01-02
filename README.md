# Exams, Sleep, Steps, Calories and Shopping

## About This Project

In this project, I analyze about 10 months of my own personal data (February–December 2026) to understand how my semester affects my daily life, and in particular how I shop online.

I combine three personal datasets:
- **Exams:** my exam calendar for the Spring and Fall 2026 semesters.
- **Sleep, steps and calories:** daily health records from my Apple Watch, collected in the Apple Health app (total sleep and sleep stages, step count, active and basal calories burned).
- **Shopping:** my online order history from Trendyol, Zara, Stradivarius, Pull&Bear and Sephora.

The main question is whether exam periods change my shopping: do I order more often, spend more, and buy more things I don't really need before exams? Along the way, I look at how my sleep, steps and calories change around exams, and whether these changes are connected to my shopping.

## Data Sources

All data belongs to me and was collected from my own accounts and records.

| File | Source | Period | Size | Columns |
|---|---|---|---|---|
| `Data/SinavTakvimi.csv` | My exam calendar | Mar – Dec 2026 | 16 exams | date, course, exam type (midterm / final) |
| `Data/Saglik.csv` | Apple Watch, exported from the Apple Health app | 4 Feb – 23 Dec 2026 | 323 days | steps; active, basal and total calories; total sleep; deep, REM and core sleep; time awake |
| `Data/Alisverislerim.csv` | My order histories on Trendyol, Zara, Stradivarius, Pull&Bear and Sephora | 8 Feb – 16 Dec 2026 | 109 orders | date, store, number of items, category, need/impulse label, status (delivered / cancelled / returned), price level |

**How the shopping data was collected:** I went through my order history in each store's app, took screenshots, and transcribed every order into a table. I labeled each order myself as a *need* (ihtiyaç) or *impulse* (keyfi) purchase.

**Privacy:** The shopping data in this repository is anonymized. Exact prices and product names are removed, and each order's price is given as a level instead: *low* (up to about 600 TL), *medium* (about 600–1,250 TL) or *high* (above that), with roughly one third of the orders in each level.

## Tools & Technologies

- **Python**
- **Pandas & NumPy:** data cleaning, merging and processing
- **Matplotlib & Seaborn:** data visualization
- **SciPy & Statsmodels:** statistical tests and regression
- **Scikit-learn:** machine learning models

## Research Hypotheses

- **H0 (Null Hypothesis):** Exams, health and shopping are not related: my shopping does not change around exams, my sleep, steps and calories do not change around exams, and my sleep and activity are not connected to my shopping.

- **H1 (Exams vs. Shopping):** In the 7 days before an exam, I place more orders, spend more, and make a higher share of impulse purchases than on other days.

- **H2 (Exams vs. Health):** My sleep, steps and calories burned are different in the 7 days before an exam than on other days.

- **H3 (Health vs. Shopping):** After a night of short sleep, or a day of low activity (few steps, few active calories), I am more likely to make an impulse purchase.

## Data Analysis

### 1. Data Preprocessing & Cleaning

**First look:** Checked the first and last rows, column types, missing values and duplicates of each dataset. There were no duplicates. The health data had 7 days without sleep data and 2 days without calorie data, and the 5 fall exams have no course name or exam type.

**Shopping data:**
- Fixed 3 orders where the category column contained the need/impulse label ("ihtiyaç") instead of a real category.
- Grouped 17 categories into 6 groups (clothing, cosmetics, personal care, home, accessories, other), because many categories had only 1–3 orders.
- Converted the price level to a number (low = 1, medium = 2, high = 3) and created an impulse flag (keyfi = 1, ihtiyaç = 0).
- Kept cancelled (6) and returned (2) orders, because the project studies the decision to order.

**Health data:**
- Removed sleep records from 4 nights with zero deep sleep and only 1–4 hours of total sleep, since the watch was most likely not worn.
- Removed active calories from 3 days with more than 5,000 steps but under 100 active calories, since the steps were probably counted by the phone while the watch was off.
- Removed active calories from 1 day (5 Dec) with less than half the usual basal calories, since the watch was off for much of the day.
- Kept total sleep, steps and active calories for the analysis.

**Exam data:** Defined an exam week as the exam day and the 6 days before it.

**Merging Strategy:** The shopping data has one row per order and the health data one row per day, so everything was combined into one table with one row per day:
- **Step A (Aggregation):** Grouped orders by date (number of orders, impulse orders and total price score per day).
- **Step B (Merge):** Joined the daily shopping table to the health data on date; days with no orders got 0.
- **Step C (New variables):** Added whether each day had an order, had an impulse order or was in an exam week, plus the previous day's steps and calories, the day of the week and the month.

The final table has 323 days (4 Feb – 23 Dec 2026), of which 79 are exam-week days, and it includes all 109 orders.

### 2. Summary Statistics

**Exam weeks vs. other days:**

| | Other days | Exam weeks |
|---|---|---|
| Days with an order | 24% | 34% |
| Days with an impulse order | 18% | 30% |
| Orders per day | 0.28 | 0.51 |
| Price score per day | 0.57 | 1.01 |
| Sleep (hours) | 6.75 | 6.06 |
| Steps | 6,736 | 8,014 |
| Active calories (kcal) | 290 | 328 |

In exam weeks, I shopped more often, made more impulse purchases and spent more. I also slept less but walked more and burned more calories, probably because I spent more time on campus.

**Monthly patterns:** Shopping was lowest in the summer (July–September, 2–6 orders a month) and highest in November (23 orders), followed by April and October (14 each). Average sleep stayed between 6.2 and 7.0 hours every month, while average steps ranged from about 5,400 a day in September to 7,900 in March.

**Category groups:** Clothing (52 orders), cosmetics (20) and accessories (7) were almost all impulse purchases (85–100%), while personal care and "other" (sports, electronics, stationery) were mostly need purchases.

### 3. Visualization

My main goal was to show how my shopping and health change around exams, supported by charts on monthly, weekly and category patterns and a correlation matrix that summarizes the relationships between all measures.

- **Weekly orders, exam weeks vs. other weeks:** I placed 3.8 orders on average in exam weeks compared with 1.9 in other weeks. The busiest weeks of the year (7 and 8 orders) were both exam weeks, in April and November.
- **How often I shop, exam weeks vs. other days:** I ordered something on 34% of exam-week days compared with 24% of other days, and made an impulse order on 30% compared with 18%.
- **Box plots of sleep, steps and active calories:** In exam weeks, my median sleep was lower (6.0 vs. 6.5 hours), while my steps (7,600 vs. 6,340) and active calories (326 vs. 286 kcal) were higher.
- **Monthly orders, need vs. impulse:** Impulse orders made up most of my shopping in every month. From July to September and in December, every order was an impulse order, while November had the most need orders (11 of 23).
- **Orders by day of the week:** I ordered most often on Tuesdays (27 orders) and Mondays (20), and least often from Thursday to Saturday (10–11 each).
- **Orders by category group:** Clothing was by far the largest group. Clothing, cosmetics and accessories were mostly impulse purchases, while personal care and "other" were mostly need purchases.
- **Correlation matrix:** Being in an exam week is weakly linked to more orders (0.15) and impulse orders (0.13), shorter sleep (−0.23) and more steps and calories (0.16). Sleep, steps and calories show almost no direct correlation with shopping (between −0.04 and 0.03). Days after shorter sleep had more steps and active calories (−0.34 and −0.40).

### 4. The Countdown to an Exam

To see when the effect happens, I lined up all 15 exam dates and looked at every day from 14 days before to 7 days after each exam, grouped into six periods.

| Period | Days with an order | Days with an impulse order | Sleep (hours) |
|---|---|---|---|
| 14–8 days before | 37% | 28% | 6.6 |
| 7–4 days before | **43%** | **38%** | 6.2 |
| 3–1 days before | 27% | 24% | 6.2 |
| Exam day | 33% | 27% | **5.0** |
| 1–3 days after | 33% | 29% | 6.3 |
| 4–7 days after | 27% | 23% | 6.5 |
| **My usual level** | 27% | 21% | 6.6 |

- **Shopping peaks 7–4 days before an exam,** when the exam is coming but still feels far away. In the last 3 days before an exam, shopping drops back to my usual level.
- **Sleep is lowest on the night before the exam** (5.0 hours compared with my usual 6.6) and recovers within a week.
- **Shopping after exams is only slightly higher than usual,** so there is little sign of "reward shopping".
- Exams that are close together have overlapping windows, so some days count for more than one exam.

### 5. Statistical Inference (Hypothesis Testing)

**H1: My Real Exam Calendar vs. 1,000 Fake Calendars**

A permutation test that fits a one-person dataset: I picked 15 random dates as fake exam dates, marked the 7 days up to each one as fake exam weeks, and calculated the difference between fake exam weeks and other days. I repeated this 1,000 times and compared the results with my real exam calendar.

| | Real difference | Fake calendars that matched or beat it | p-value |
|---|---|---|---|
| Days with an order | +10.0 points | 65 of 1,000 | 0.065 |
| Days with an impulse order | +11.9 points | 15 of 1,000 | **0.015** |

The extra impulse shopping in exam weeks is very unlikely to be chance. The increase in all orders is not quite significant, so exams mainly affect impulse purchases.

**Stress or Sales? Spring vs. Fall**

My fall exams overlap with Turkey's biggest sales (11.11 and Black Friday), while my spring exams had no big sales. If sales caused the extra shopping, the effect should only appear in the fall.

| Semester | Impulse days, other days | Impulse days, exam weeks | Difference | p-value |
|---|---|---|---|---|
| Spring (no big sales) | 20.2% | 31.2% | +11.0 points | 0.067 |
| Fall (11.11, Black Friday) | 21.7% | 29.0% | +7.3 points | 0.203 |

The effect was stronger in the spring, without any big sales, so sales do not explain it. Neither semester is significant on its own, because each has only part of the exams, but over the whole year the effect is significant (p = 0.015).

**Standard Tests for H1, H2 and H3** (significance level p < 0.05). Each Mann–Whitney U test is checked with a Welch's t-test, and both tests agree every time.

- **H1 (Exams vs. Shopping):** Chi-square tests for days with an order (p = 0.109) and days with an impulse order (p = 0.036). One-sided tests for orders per day (Mann–Whitney p = 0.021, t-test p = 0.016) and price score per day (Mann–Whitney p = 0.025, t-test p = 0.017).
- **H2 (Exams vs. Health):** Two-sided tests. In exam weeks, median sleep was 6.0 vs. 6.5 hours (Mann–Whitney p = 0.0001, t-test p < 0.0001), median steps 7,606 vs. 6,339 (Mann–Whitney p < 0.0001, t-test p = 0.0005) and median active calories 326 vs. 286 kcal (Mann–Whitney p = 0.0003, t-test p = 0.0011).
- **H3 (Health vs. Shopping):** One-sided tests comparing impulse days with other days: sleep the night before (Mann–Whitney p = 0.898, t-test p = 0.907), the previous day's steps (p = 0.850 and 0.831) and the previous day's active calories (p = 0.622 and 0.631). In a logistic regression with sleep, the previous day's steps and exam weeks together, only exam weeks were significant: they doubled the odds of an impulse day (odds ratio 2.19, p = 0.013).

**Verdict**

| Hypothesis | Verdict |
|---|---|
| **H1: Exams vs. Shopping** | **Supported** for impulse shopping and spending. Days with any order are not significantly higher. |
| **H2: Exams vs. Health** | **Supported.** I sleep less but walk more and burn more calories in exam weeks. |
| **H3: Health vs. Shopping** | **Not supported.** Sleep and activity do not predict impulse days, so exams affect my shopping through something other than lost sleep. |

## Machine Learning: Can I Forecast My Impulse Days?

**Goal:** predict whether a day will be an impulse day, using only information available that morning: whether it is an exam week, last night's sleep, the previous day's steps and active calories, the day of the week, and whether I ordered something the previous day.

**Time-based split:** the models were trained on February–September (239 days) and tested on October–December (84 days), like a real forecast. A random split would let the model learn from days that come after the days it predicts.

**Models:**
- **Dummy model:** always predicts "no impulse day", as a baseline.
- **Logistic Regression:** with standardized features and balanced class weights, because only about 1 in 5 days is an impulse day.
- **K-Nearest Neighbors (KNN):** predicts each day from the 5 most similar days in the training period, using the default of 5 neighbors so the test period is not used to pick the setting.

| Model | Accuracy | Recall | F1 score | ROC-AUC |
|---|---|---|---|---|
| Dummy (always "no impulse") | 0.750 | 0.000 | 0.000 | 0.500 |
| Logistic Regression | 0.476 | 0.524 | 0.333 | 0.554 |
| KNN (5 neighbors) | 0.774 | 0.286 | 0.387 | 0.564 |

**Confusion matrices (October–December, 84 days, 21 of them impulse days):**
- **Logistic Regression** caught 11 of the 21 impulse days, but also raised 34 false alarms.
- **KNN** raised only 4 false alarms, but caught just 6 of the 21 impulse days.

**Which signals help?** The same logistic regression trained on different groups of signals (ROC-AUC on October–December):

| Signals | ROC-AUC |
|---|---|
| Health only (sleep, steps, active calories) | 0.475 |
| Exam week only | 0.540 |
| Exam week + day of week | 0.583 |
| All signals | 0.554 |

**Conclusion:**
- Individual impulse days cannot be forecast reliably. Both real models are only slightly better than a coin flip (ROC-AUC 0.55 and 0.56).
- The two models make different trade-offs: Logistic Regression catches more impulse days but raises many false alarms, while KNN raises few false alarms but misses most impulse days.
- The dummy model's 75% accuracy shows why accuracy alone is misleading: it never predicts an impulse day.
- Exam weeks are the most useful signal and health data the least, which matches the H3 result: exams raise the chance of impulse shopping on average, but sleep and activity do not predict it.
