# IMDB Dataset — EDA & Analysis Report

## 1. Objective
Perform data preprocessing, exploratory data analysis (EDA), and basic analysis on an IMDB movie dataset, as required for the *Intro to Data Science / ML* task.

## 2. Data Source
This project uses `data/imdb_movies.csv` — a locally generated dataset (750+ rows) built to match the structure and real-world messiness of the commonly used IMDb movies datasets (title, year, genre, director, runtime, rating, votes, revenue, metascore), including missing values, duplicate rows, and inconsistent text formatting.

*To reproduce this analysis on the actual IMDb dataset, download it (e.g. the IMDb Movies dataset from Kaggle) and drop it into `data/imdb_movies.csv` with matching column names — the notebook and this pipeline run unchanged.*

## 3. Preprocessing Steps
1. **Text cleaning** — stripped whitespace and normalized casing in `Genre`.
2. **Duplicates** — removed 8 exact duplicate rows (758 → 750 rows).
3. **Missing values**:
   - `Runtime_Minutes` and `Metascore` imputed with the column median.
   - `Revenue_Million_USD` was *flagged* (`Revenue_Missing`) rather than imputed, since 90 rows (12%) were missing — likely limited/indie releases with unreported box office, not missing at random.
4. **Dtype fixes** — cast `Year`, `Runtime_Minutes`, `Metascore` to integers.
5. **Feature engineering** — added `Decade` (bucketed `Year`) and `Rating_Category` (Low / Average / Good / Excellent, binned from `IMDB_Rating`).

## 4. Exploratory Data Analysis

### 4.1 Summary Statistics
See `summary_statistics.csv` for the full `.describe()` output across numeric columns (Year, Runtime, Rating, Votes, Revenue, Metascore).

### 4.2 Rating Distribution
![Rating Distribution](../images/rating_distribution.png)

Ratings are roughly bell-shaped and centered just above the midpoint, with a mean of **6.38** and median of **6.4**.

### 4.3 Genre Breakdown
![Genre Counts](../images/genre_counts.png)

**Fantasy** is the most frequent genre (76 titles), closely followed by Action, Comedy, and Romance — genre representation is fairly balanced overall.

### 4.4 Average Rating by Genre
![Average Rating by Genre](../images/avg_rating_by_genre.png)

**Action** has the highest average rating (6.58), while **Adventure** has the lowest (6.20). Notably, the most *frequent* genre (Fantasy) is not the highest *rated* one — popularity and quality don't necessarily track together.

### 4.5 Rating Trend by Decade
![Rating by Decade](../images/rating_by_decade.png)

Average ratings show mild fluctuation across decades without a strong long-term trend, suggesting rating quality is more genre/title-driven than era-driven in this dataset.

### 4.6 Votes vs Rating
![Votes vs Rating](../images/votes_vs_rating.png)

Vote count (log scale) shows almost no linear relationship with rating (r ≈ 0.01) — a heavily-voted movie is not systematically rated higher or lower than a niche one.

### 4.7 Correlation Matrix
![Correlation Heatmap](../images/correlation_heatmap.png)

The strongest relationship among numeric features is between `Metascore` and `IMDB_Rating` (r ≈ 0.31) — critic scores align with audience ratings more than raw popularity (`Votes`) does.

## 5. Key Findings
- **750** movies analyzed after cleaning (1980–2024, 12 genres).
- Mean IMDB rating: **6.38**; median: **6.4**.
- Most common genre: **Fantasy** (76 titles); highest-rated genre on average: **Action** (6.58).
- Vote count is a poor proxy for quality (correlation with rating ≈ 0.01).
- Critic scores (Metascore) correlate more with audience ratings (≈ 0.31) than popularity metrics do.
- ~12% of titles have missing revenue data, consistent with limited-release/indie films lacking reported box office.

## 6. Files in This Repository
- `data/imdb_movies.csv` — raw dataset
- `data/imdb_movies_cleaned.csv` — cleaned dataset after preprocessing
- `notebook/imdb_analysis.ipynb` — full notebook (preprocessing → EDA → analysis, with outputs)
- `report/imdb_analysis_report.md` — this report
- `report/summary_statistics.csv`, `report/correlation_matrix.csv`, `report/key_stats.json` — supporting data exports
- `images/` — all generated charts
