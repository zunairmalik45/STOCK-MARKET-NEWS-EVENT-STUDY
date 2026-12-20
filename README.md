# Stock Market News Event Study (2017–2019)

## Project Overview
This project analyses how different types of financial news affect stock price movements. It combines Natural Language Processing (NLP), financial data analysis, and event study methodology to measure market reactions.

## Research Question
Which types of financial news are associated with the strongest stock price reactions?

## Data
- **Source:** FNSPID dataset
- **Period:** 2017–2019
- **Companies:** 38 Nasdaq-listed companies
- **News headlines:** 64,017
- **Market proxy:** SPY (S&P 500 ETF Trust)

## Methodology
- Financial news cleaning and preprocessing.
- News classification into six categories: Earnings, Analyst, Merger, Legal, Product, and Other.
- Keyword-based and zero-shot NLP classification.
- Market-adjusted abnormal return calculation.
- Two-day cumulative abnormal return: CAR[0,+1].
- Welch's t-tests and 95% confidence intervals.
- Robustness checks.

## Key Findings

| News Type | Mean Absolute CAR |
|---|---:|
| Legal | 3.20% |
| Analyst | 2.33% |
| Earnings | 2.26% |
| Merger | 2.11% |
| Product | 2.04% |
| Other | 1.81% |
| No-news baseline | 1.36% |

Legal news showed the largest average absolute price reaction.

## Project Files
- `01_load_news.ipynb` – Data collection and preprocessing.
- `02_analysis.(1)ipynb` – Classification and event study analysis.
- `labeled.csv` – Manually labelled headlines.
- `labeled_with_predictions.csv` – Classification predictions.
- `classifier_accuracy.csv` – Model performance.
- `results_by_type.csv` – Event study results.
- `fig_reaction_by_type.png` – Main visualization.

## Technologies
Python, Pandas, NumPy, Matplotlib, SciPy, Scikit-learn, Hugging Face Transformers, and Google Colab.

## Limitations
Results measure the magnitude of price reactions rather than the direction of all news effects. News timing and overlapping events may also affect the estimates.
