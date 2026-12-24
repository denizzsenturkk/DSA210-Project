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
| `Data/Saglik.csv` | Apple Watch, exported from the Apple Health app | 4 Feb – 23 Nov 2026 | 293 days | steps; active, basal and total calories; total sleep; deep, REM and core sleep; time awake |
| `Data/Alisverislerim.csv` | My order histories on Trendyol, Zara, Stradivarius, Pull&Bear and Sephora | 8 Feb – 24 Nov 2026 | 102 orders | date, store, number of items, category, need/impulse label, status (delivered / cancelled / returned), price level |

**How the shopping data was collected:** I went through my order history in each store's app, took screenshots, and transcribed every order into a table. I labeled each order myself as a *need* (ihtiyaç) or *impulse* (keyfi) purchase.

**Privacy:** The shopping data in this repository is anonymized. Exact prices and product names are removed, and each order's price is given as a level instead: *low* (up to about 600 TL), *medium* (about 600–1,235 TL) or *high* (above that), with one third of the orders in each level.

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





