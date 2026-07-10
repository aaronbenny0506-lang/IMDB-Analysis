# Intro to Data Science / ML — IMDB Dataset EDA

Preprocessing, exploratory data analysis (EDA), and basic analysis on an IMDB-style movie dataset, done as part of the μLearn "Intro to Data Science / ML" task.

## Project Structure
```
├── data/
│   ├── imdb_movies.csv            # raw dataset
│   └── imdb_movies_cleaned.csv    # cleaned dataset (after preprocessing)
├── notebook/
│   └── imdb_analysis.ipynb        # full analysis notebook (with outputs)
├── report/
│   ├── imdb_analysis_report.md    # written summary of approach & findings
│   ├── summary_statistics.csv
│   ├── correlation_matrix.csv
│   └── key_stats.json
├── images/                        # exported charts (PNG)
├── analysis.py                    # standalone script version of the pipeline
└── requirements.txt
```

## What was done
1. **Preprocessing** — cleaned inconsistent text, removed duplicates, handled missing values, fixed dtypes, engineered `Decade` and `Rating_Category` features.
2. **EDA** — summary statistics, rating distribution, genre breakdown, average rating by genre, rating trend by decade, votes-vs-rating relationship, and a correlation matrix.
3. **Analysis / write-up** — see [`report/imdb_analysis_report.md`](report/imdb_analysis_report.md) for the full findings.

## Data note
`data/imdb_movies.csv` is a locally generated dataset matching the schema and typical messiness of public IMDb movie datasets. Swap in the real dataset (same column names) to reproduce results on live data — see the report for details.

## Running it yourself
```bash
pip install -r requirements.txt
python analysis.py          # regenerates cleaned data, plots, and stats
# or open notebook/imdb_analysis.ipynb in Jupyter
```

## Task reference
Submitted for the μLearn task **"Intro to Data Science / ML"** (400 karma points), Part 2.
