# 🏈 NFL Airborne Coverage Dynamics & Defensive Intelligence

### Advanced Sports Analytics | Python | Machine Learning | Power BI

## 📌 Project Overview

This project analyzes NFL player movement during the period when the football is in the air after a pass is thrown.

Using NFL Next Gen Stats tracking data from the 2023 season, this project investigates defensive player trajectories, movement efficiency, convergence toward the recorded ball landing point, and relationships between defensive movement patterns and pass outcomes.

The goal is to develop interpretable sports analytics metrics and identify patterns that may help explain defensive movement during passing plays.

## 🎯 Research Objectives

- Analyze defensive player movement during airborne passes.
- Measure initial, final and minimum distance to the ball landing point.
- Develop a Defensive Landing-Point Convergence metric.
- Compare defensive movement across player positions.
- Investigate relationships between movement metrics and pass outcomes.
- Train and evaluate machine learning models.
- Build interactive sports analytics visualizations.

## 📊 Dataset

**Source:** NFL Big Data Bowl 2026 – Analytics, hosted on Kaggle.

**Season:** 2023

**Data components:**
- Weekly input tracking files.
- Weekly output tracking files.
- Supplementary game and play information.

The input files contain pre-throw tracking information, while output files provide actual post-throw player coordinates.

## 🛠️ Technology Stack

| Technology | Application |
|---|---|
| Python | Main programming language |
| Pandas | Data processing |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Scikit-learn | Machine learning |
| Power BI | Interactive dashboard |
| Excel | Analytical reporting |
| Kaggle | Notebook execution |
| GitHub | Project documentation and source control |

## 🔍 Methodology

### 1. Data Engineering
- Multi-week dataset processing.
- Data-quality validation.
- Duplicate and missing-value investigation.
- Player and play identifier matching.

### 2. Exploratory Data Analysis
- Player role distribution.
- Speed and acceleration distributions.
- Offensive and defensive movement characteristics.

### 3. Feature Engineering

Developed movement features include:

- Initial landing-point distance.
- Final landing-point distance.
- Minimum landing-point distance.
- Net convergence distance.
- Closing rate.
- Trajectory length.
- Path efficiency.
- Directional alignment.

### 4. Proposed Analytical Metric

**Defensive Landing-Point Convergence Index (DLCI)**

Net Convergence:

Initial Distance − Final Distance

Normalized DLCI:

((Initial Distance − Final Distance) / Initial Distance) × 100

Positive values indicate that the defender ended closer to the recorded ball landing point.

This is an exploratory proposed metric, not an official NFL statistic.

### 5. Machine Learning

Models investigated:

- Logistic Regression.
- Random Forest.
- Dummy Classifier baseline.

Evaluation techniques:

- Game-grouped train/test splitting.
- Grouped cross-validation.
- Accuracy.
- Balanced accuracy.
- Precision and recall.
- F1 score.
- ROC-AUC.
- Permutation feature importance.

### 6. Visualization and Reporting

- Weekly convergence analysis.
- Defensive position comparison.
- Player performance rankings.
- Pass outcome comparisons.
- Movement trajectory visualization.
- Model performance analysis.
- Power BI dashboard.

## 📈 Expected Project Deliverables

- Python analytical notebook.
- Processed analytical tables.
- Defensive convergence metrics.
- Machine learning evaluation.
- Power BI dashboard.
- Excel analytical workbook.
- Research report.

## ⚠️ Research Limitations

1. The convergence metric measures distance to a fixed ball landing point, not separation from a moving receiver.
2. Output tracking represents selected players rather than necessarily every player on the field.
3. Positive convergence does not prove a successful defensive play.
4. Machine learning features use post-throw movement. Therefore, the classifier is retrospective, not a pre-throw prediction model.
5. Findings should be treated as descriptive and exploratory unless further validation supports stronger claims.

## 📂 Repository Structure

```text
NFL-Airborne-Defensive-Analytics/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── NFL_Advanced_Analytics.ipynb
│
├── dashboard/
│   ├── NFL_Advanced_Dashboard.pbix
│   └── dashboard_preview.png
│
├── reports/
│   └── NFL_Advanced_Research_Report.pdf
│
├── visualizations/
│   ├── weekly_convergence.png
│   ├── position_comparison.png
│   ├── pass_outcome.png
│   └── model_comparison.png
│
└── outputs/
    ├── position_comparison.csv
    ├── player_analysis.csv
    └── model_performance.csv
```

## 🚀 How to Run the Project

1. Open the Kaggle notebook.
2. Attach the NFL Big Data Bowl 2026 Analytics dataset.
3. Execute the notebook cells in sequence.
4. Generate the analytical datasets and visualizations.
5. Import the dashboard workbook into Power BI.
6. Review the research results and model evaluations.

## 📚 Data Attribution

Michael Lopez, Tom Bliss, Ally Blake, and Addison Howard.

NFL Big Data Bowl 2026 – Analytics.

Dataset source: https://www.kaggle.com/competitions/nfl-big-data-bowl-2026-analytics

Dataset license: Attribution-NonCommercial 4.0 International (CC BY-NC 4.0).

The NFL tracking dataset is subject to its original license. Do not redistribute raw data without complying with its terms.

## 👨‍💻 Project Author

**Avinash Vishwakarma**

Aspiring Data Analyst | Python | SQL | Excel | Power BI | Machine Learning

This project is an independent educational sports analytics portfolio project.
