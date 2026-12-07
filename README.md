# Financial Stress Prediction

This repository contains the data and exploratory notebooks for the [Zindi Financial Stress Prediction Challenge](https://zindi.world/competitions/financial-stress-prediction-challenge-2026-12-01).

## Challenge

The goal is to predict which mobile money customers are likely to experience financial stress in the 30 days after the observation period. Each customer record summarizes six months of mobile money behaviour. The intended use of an early-warning prediction is to help financial institutions identify customers who may benefit from timely support; a model score is not a diagnosis or a substitute for human review.

The challenge data is tabular and contains customer profile information alongside monthly transaction summaries. It does not contain a row for every individual transaction.

## Repository contents

| File | Description |
| --- | --- |
| `Train.csv` | Labeled training data: 40,000 customer records and 184 columns. |
| `Test.csv` | Unlabeled test data: 30,000 customer records and 183 columns. |
| `data_dictionary.csv` | Descriptions and data types for the dataset columns. |
| `StarterNotebook.ipynb` | Starter end-to-end workflow using logistic regression, validation, and submission generation. |
| `Explatory_data_analysis.ipynb` | Notebook for initial exploration of the training data. |
| `data_dictionary_and_initial_hypotheses.ipynb` | Notebook for reviewing the data dictionary and recording initial feature hypotheses. |
| `pyproject.toml`, `uv.lock`, `.python-version` | Python project dependencies and environment configuration. |

## Data overview

The training data contains 182 potential input features, the target, and a row identifier. The test data contains the same input features and identifier, but no target. In the provided files, each `ID` is unique. The training target has 34,000 negative examples and 6,000 positive examples (15% positive).

The target column is `liquidity_stress_next_30d`:

- `1`: the customer experienced financial stress in the 30 days after the observation period.
- `0`: the customer did not experience financial stress in that period.

The test set does not include this column. The six-month monthly features use `M1` for the most recent month and `M6` for the oldest month. Feature families include:

- **Customer profile:** age, gender, region, smartphone status, segment, and earning pattern.
- **Activity and revenue:** ARPU and activity rate over the last 90 days.
- **Monthly mobile money behaviour:** transaction volume, total and largest transaction values, and counts of counterparties or service providers across categories such as paybill, merchant payments, transfers, deposits, withdrawals, and received or sent money.
- **Balances:** monthly average daily balance features.

Refer to `data_dictionary.csv` for column-level definitions. The supplied CSVs currently have no missing cells; preprocessing should still be fitted carefully to the training data and applied consistently to validation and test data.

## Getting started

The project requires Python 3.13 or newer. Dependencies are declared in `pyproject.toml` and pinned in `uv.lock`. With [uv](https://docs.astral.sh/uv/) installed, create the project environment from the repository root:

```bash
uv sync
```

Open `StarterNotebook.ipynb` in VS Code or another Jupyter-compatible environment using the project environment. The starter notebook loads `Train.csv` and `Test.csv`, builds a baseline, validates it, then writes a submission file.

## Baseline workflow

The starter notebook demonstrates:

1. Loading the train and test files and inspecting the data.
2. Separating features, the training label, and the customer identifier.
3. One-hot encoding categorical features and aligning train/test feature columns.
4. Splitting training data into a stratified training and validation set.
5. Training a class-weighted logistic regression model and checking validation ROC-AUC.
6. Refitting on all labeled records and predicting probabilities for the test set.
7. Saving those probabilities to `submission.csv`.

The target column used for fitting is **`liquidity_stress_next_30d`**. The submission file instead uses **`Target`** for the prediction column. Keep `ID` for matching predictions to test records, but do not use it as a model feature. Submission requirements and the official scoring metric can change; confirm the latest instructions on the [competition page](https://zindi.world/competitions/financial-stress-prediction-challenge-2026-12-01) before submitting.

Predictions should be probabilities between 0 and 1, not thresholded class labels. Because the positive class is a minority, use stratified validation and metrics appropriate to probabilistic, imbalanced classification. Do not select a classification threshold or interpret a score without considering the intended use and the costs of false positives and false negatives.

## Suggested next steps

- Inspect the target distribution, feature ranges, and relationships between recent and older monthly behaviour.
- Establish a repeatable validation strategy and compare models using the official competition metric.
- Test feature transformations and models against the same validation split; avoid tuning repeatedly against the public leaderboard.
- Check probability calibration and investigate performance across relevant customer groups before treating scores as actionable.
- Keep `ID` out of training features, prevent target leakage, and ensure preprocessing is learned only from training folds.
- Record experiments and retain a reproducible path from training data to the final submission.

## Responsible use

Mobile money patterns can be sensitive and may reflect circumstances beyond an individual’s control. Restrict access to customer data, follow applicable privacy and competition rules, assess model performance for disparate impacts, and use predictions only as cautious prompts for supportive human follow-up—not as the sole basis for denying services or making other high-impact decisions.