# Statistical Analysis of Factors Influencing IPL Match Outcomes

Data Analytics module project, MSc Human-Centred AI, TU Dublin. Team project (3 members).

**My part:** *add what you built here, for example the data cleaning, a model or the charts.*

## Questions
1. Which match factors most affect the chance of winning?
2. Does batting first or chasing change the chance of winning?

## Data
IPL Men's Cricket Matches Data 2008–2023 (Tomar, 2023, Kaggle). About 240,000 ball-by-ball rows. After cleaning, **681 matches** were used. Add the dataset link here. Do not upload the raw file if the licence does not allow it.

## What I did
- **Cleaned the data:** merged renamed teams (for example Delhi Daredevils → Delhi Capitals), removed short-lived teams, kept India venues only, fixed season formats
- **Built features:** home and neutral venue flags, runs per ball, boundary rate, dot-ball rate, over-to-over volatility
- **Checked the data:** outliers kept on purpose (they are real match events), VIF used to check overlapping features
- **Modelled:**
  - OLS regression for runs per over
  - PCA to find the main patterns
  - Logistic Regression and Random Forest to predict the winner
- **Checked fairness of predictions by team** (actual vs predicted win rate)

## Key results
| Finding | Result |
|---|---|
| Logistic Regression | ~71% accuracy, ROC-AUC ~0.77 |
| Random Forest | ~69% accuracy, ROC-AUC ~0.77 |
| Chasing vs batting first | Chasing won 53%, batting first won 47% |
| Home advantage (team 1 win rate) | 53% at home vs 41% neutral/away |
| PCA | PC1 ≈ 36% of variance (batting efficiency), PC2 ≈ 13%, PC3 ≈ 11% |
| Top predictors | Runs per ball, boundary rate, dot-ball rate, volatility, home advantage |

## Model details
- Data split: 70% train / 30% test (random_state = 42). The test set has **205 matches**.
- Logistic Regression: accuracy 0.712, ROC-AUC 0.766, F1 0.72 (team 2 wins) and 0.70 (team 1 wins)
- Random Forest: accuracy 0.688, ROC-AUC 0.768
- The best Logistic Regression pipeline is saved with joblib (`ipl_match_winner_logreg_pipeline.joblib`). It is created when you run the notebook.

## Limits and ethics
- Accuracy around 71% is moderate, and the test set is small (205 matches). Cricket has a lot of luck, so results should not be used for betting.
- The data has no personal attributes. The model is for understanding, not for decisions about people.

## Tech
Python · Pandas · NumPy · Scikit-learn · Statsmodels · Matplotlib · Seaborn

## How to run
```bash
git clone https://github.com/kellannishanth/ipl-match-outcome-analysis.git
cd ipl-match-outcome-analysis
pip install -r requirements.txt
jupyter notebook ipl_match_outcome_analysis.ipynb
```
The notebook reads `match_data.csv`. Download it from the Kaggle dataset linked above and put it in the same folder as the notebook.
