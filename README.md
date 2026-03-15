# ShowTime OTT — Drivers of First Day Content Viewership

A linear regression project identifying the key factors that drive first-day viewership on an OTT streaming platform — and what the platform can do to maximize launch performance.

---

## Problem Statement

ShowTime OTT releases movies and web shows across multiple genres. First-day viewership varies dramatically across content — some titles spike, others barely register. The business needed to know: **what actually drives a strong opening day, and what doesn't matter as much as we think?**

---

## Dataset

- **Records:** 1,000 content releases
- **Target variable:** `views_content` — first day viewership in millions
- **Features:**
  - `visitors` — avg platform visitors in the previous week
  - `ad_impressions` — total ad impressions for the content
  - `views_trailer` — trailer views before release
  - `major_sports_event` — whether a major sports event occurred on release day
  - `genre` — Horror, Thriller, Sci-Fi, Drama, Action, Comedy, Romance, Others
  - `dayofweek` — day of the week of release
  - `season` — Spring, Summer, Fall, Winter

---

## Approach

- EDA — distribution analysis, boxplots by day/season, correlation heatmap, scatter plots
- Data preprocessing — one-hot encoding for categorical variables, train/test split (70/30)
- Linear regression (OLS) via statsmodels
- Full assumption testing:
  - **Linearity** — residuals vs fitted values plot
  - **Normality** — histogram + Q-Q plot of residuals
  - **Homoscedasticity** — Breusch-Pagan test
  - **Autocorrelation** — Durbin-Watson statistic
  - **Multicollinearity** — VIF for all predictors

---

## Model Performance

| Metric | Value |
|--------|-------|
| R² | **0.791** |
| Adjusted R² | **0.784** |
| F-statistic p-value | 7.57e-215 |
| Observations | 700 (test set) |

---

## Key Findings

| Driver | Direction | Significance |
|--------|-----------|-------------|
| Trailer views | ↑ Strong positive | ✅ Highly significant |
| Platform visitors | ↑ Positive | ✅ Highly significant |
| Major sports event | ↓ Negative | ✅ Highly significant |
| Day of release (Sat/Wed) | ↑ Positive | ✅ Significant |
| Season (Summer/Spring) | ↑ Positive | ✅ Significant |
| Genre | — No effect | ❌ Not significant |
| Ad impressions | Weak positive | ⚠️ Marginally significant |

**The most surprising finding: Genre does not significantly predict first-day viewership once marketing and timing factors are controlled for.**

---

## Assumption Validation

- **Linearity ✅** — residuals randomly scattered around zero, no pattern
- **Normality ✅** — residuals approximately normal (Jarque-Bera p = 0.202)
- **Homoscedasticity ✅** — Breusch-Pagan p-value = 0.708 (fail to reject → constant variance)
- **No autocorrelation ✅** — Durbin-Watson = 2.060
- **No multicollinearity ✅** — all VIF values below 3

---

## Business Recommendations

1. Invest heavily in trailer quality and promotion — it's the single strongest lever
2. Never release major content on days with large sports events
3. Plan important launches on Saturdays or Wednesdays — highest viewership days
4. Don't make content acquisition decisions based on genre alone — genre doesn't drive opening day numbers
5. Summer and Spring releases outperform — plan your content calendar accordingly

---

## Tech Stack

`Python` · `Statsmodels` · `Scikit-learn` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `Jupyter Notebook`

---

## Author

**Vishal Shaw** · Data Scientist  
[Portfolio](https://shaw-vishal.github.io) · [LinkedIn](https://linkedin.com/in/your-linkedin) · [Email](mailto:vishshaw6@gmail.com)
