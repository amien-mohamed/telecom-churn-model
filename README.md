# Telecom Churn Model

Ranking telecommunications customers by their risk of leaving, so a retention team can decide who to contact first.

## Problem

Company A (anonymised, telecommunications) is losing customers and needs to know which ones to contact first, because every retention offer costs money. The questions: which customers are most likely to leave, which of their characteristics are linked to leaving, and who should the retention team contact first?

## Data

- `Client.csv`: 100,000 rows, 50 columns of customer and account information.
- `Record.csv`: 100,000 rows, 51 columns of usage, billing, call quality and the churn label.
- Merged one-to-one on `Customer_ID`: 100,000 customers, 100 columns.
- Target: `churn` = 1 if the customer left within 31 to 60 days after the observation date, 0 if they stayed. 49,562 customers (49.6%) left and 50,438 (50.4%) stayed.
- 98 fields used as model inputs: 77 numeric and 21 text. `churn` and `Customer_ID` are not inputs.

The original data files are not included in this repository.

## Models

An 80/20 train/test split (80,000 / 20,000 rows, `random_state` 42), evaluated with ROC AUC and precision in the highest-risk group.

| Model | Notes | ROC AUC |
| --- | --- | --- |
| Logistic regression | Median imputation, standardisation, one-hot encoding of text | 0.630 (3-fold CV) |
| HistGradientBoosting | Native missing-value handling, text as category codes | 0.688 (3-fold CV), 0.690 on the test set |

## Targeting result

Selecting the top 10% highest-risk customers on the test set (2,000 customers) gave 1,567 who left, or 78.4%, against 49.6% in the whole test set. Precision 0.784, recall 0.158, lift 1.58.

This shows the model finds customers who tend to leave. It does not show that an offer would make them stay.

## Limitations

- One train/test split, and no model tuning.
- Exploration used all 100,000 labelled rows before the split.
- The sample is nearly balanced, so these churn shares are not market rates.
- Precision depends on the churn rate of the customers it is applied to.
- ROC AUC 0.69 is moderate: the model ranks customers, it does not predict each one with certainty.
- The data description does not state when each feature was measured relative to the 31-60 day churn window; we treat features as known before it, and could not verify this.
- The findings are associations, not causes.

## Files

- `mohamedamein.ipynb`: the notebook (preprocessing, models and results).
- `mohamedamein.pdf`: final presentation slides.
