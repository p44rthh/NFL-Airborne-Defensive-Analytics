# 🏈 NFL Airborne Coverage Dynamics & Defensive Intelligence

**Advanced sports analytics portfolio project | Python · Statistical Analysis · Machine Learning · Power BI**

## Project overview

This project studies selected NFL player trajectories during the post-throw, airborne period of pass plays using the NFL Big Data Bowl 2026 – Analytics dataset (2023 season). The analysis measures how tracked defenders move relative to the recorded ball landing point, examines associations with pass outcomes and coverage context, and evaluates exploratory machine-learning classifiers.

The primary research metric is **net landing-point convergence**:

`initial distance to landing point − final distance to landing point`

A positive value means the defender ended closer to the fixed landing point; a negative value means the defender ended farther away. The normalized version is called the **Defensive Landing-Point Convergence Index (DLCI)** in this project. DLCI is a proposed exploratory metric, not an official NFL statistic.

## Verified results from the saved notebook

| Analysis | Result |
|---|---:|
| Tracking weeks processed | 18 |
| Defensive player-play records | 31,937 |
| Unique defenders in the defensive subset | 716 |
| Games represented | 272 |
| Mean net convergence | 3.145 yards |
| Median net convergence | 2.360 yards |
| Records with positive net convergence | 75.26% |
| Mean closing rate | 2.169 yards/second |
| Weekly output-to-input metadata match rate | 100% in each of the 18 weeks |

These are descriptive results from the notebook's saved outputs. Positive convergence does not by itself indicate a pass breakup, a prevented catch, or successful defensive execution.

## Pass-outcome comparison

| Pass result | Plays | Mean convergence |
|---|---:|---:|
| Completed (C) | 8,686 | 2.248 yards |
| Incomplete (I) | 3,945 | 4.496 yards |
| Interception (IN) | 335 | 4.466 yards |

The comparison is descriptive. It does not establish that convergence caused a particular pass outcome.

## Machine-learning evaluation

The notebook aggregates defender movement features to the play level and classifies completed passes versus incomplete passes/interceptions. The split is grouped by game, and grouped cross-validation is used on the training games.

**Held-out test results for Random Forest**

| Metric | Result |
|---|---:|
| ROC-AUC | 0.7151 |
| Accuracy | 0.6760 |
| Balanced accuracy | 0.6477 |
| Precision | 0.7685 |
| Recall | 0.7338 |
| F1 score | 0.7507 |
| PR-AUC | 0.8184 |

Grouped cross-validation ROC-AUC: **0.7110 ± 0.0127** across five valid folds.

The dummy baseline has ROC-AUC 0.5000 and balanced accuracy 0.5000. Its apparently higher F1 score is driven by predicting the majority class and should not be read as superior model quality.

**Important:** the model uses post-throw trajectory features. It is a retrospective classification experiment, not a pre-throw or real-time prediction model.

## Methods and tools

- **Data engineering:** weekly file discovery, metadata joins, validation and one-week-at-a-time processing.
- **Feature engineering:** initial/final/minimum landing-point distance, net convergence, normalized convergence, closing rate, trajectory length, path efficiency and directional alignment.
- **Statistical analysis:** pass-outcome summaries and an exploratory Kruskal–Wallis comparison.
- **Machine learning:** Dummy Classifier, Logistic Regression, Random Forest, game-grouped train/test split, StratifiedGroupKFold and permutation importance.
- **Reporting:** pandas, NumPy, Matplotlib, scikit-learn, Excel and Power BI Desktop.

## Repository contents and artifact status

- [Current analysis notebook](notebookdf7e91c03d%20%281%29.ipynb) — the executed notebook currently stored at the repository root. A cleaner `notebooks/` location is documented in [notebooks/README.md](notebooks/README.md), but the notebook has not yet been moved.
- [Dashboard folder](dashboard/README.md) — status and instructions for the Power BI deliverable.
- [Reports folder](reports/README.md) — research-report status.
- [Visualizations folder](visualizations/README.md) — chart-export status.
- [Outputs folder](outputs/README.md) — guidance for derived CSV exports.
- [Python dependencies](requirements.txt).

### Artifact status at this revision

The existing GitHub repository contains the executed analysis notebook, README, requirements file, `.gitignore`, and a dashboard folder containing a README. The native Power BI `.pbix`, PDF report, exported chart PNGs and derived CSV files were **not present in the repository when it was reviewed**. These files must be uploaded before describing them as published deliverables.

## Reproducing the analysis

1. Open the notebook in Kaggle.
2. Attach the NFL Big Data Bowl 2026 – Analytics competition dataset.
3. Run the notebook cells in order.
4. The notebook expects competition files under `/kaggle/input` and writes generated artifacts under `/kaggle/working`.
5. For local execution, adapt the input/output paths and ensure that the dataset is available under its license terms.

Install dependencies with:

```bash
pip install -r requirements.txt
```

## Research limitations

1. The metric measures distance to a **fixed ball landing point**, not separation from a moving receiver.
2. The post-throw output contains selected predicted players, not necessarily every player on the field.
3. Player-play observations are nested within games and plays; inferential comparisons should account for this dependence.
4. A statistically significant unadjusted group comparison is not evidence of causation.
5. The ML task is retrospective because its predictors use post-throw trajectories.
6. Position, starting distance, flight duration, route, coverage and play context can affect observed convergence.

## Data attribution and license

Dataset: **NFL Big Data Bowl 2026 – Analytics**, 2023 season, hosted on Kaggle.

Competition page: https://www.kaggle.com/competitions/nfl-big-data-bowl-2026-analytics

The competition materials identify the dataset license as CC BY-NC 4.0. Attribute the source and comply with the non-commercial and other license conditions. This repository does not include the raw competition CSVs.

## Author

**Avinash Vishwakarma**

Independent educational portfolio project.
