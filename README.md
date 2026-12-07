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

## Charts

| | |
|---|---|
| ![Batting first vs chasing](images/batting-first-vs-chasing.png)<br>Chasing teams won a little more often than teams batting first. | ![Home advantage](images/home-advantage.png)<br>Team 1 won more often at home than at neutral or away venues. |
| ![PCA scatter plot](images/pca-scatter.png)<br>PCA of match-level features (PC1 vs PC2). The two outcomes overlap a lot, so the result is hard to predict. | ![Random Forest feature importance](images/feature-importance-random-forest.png)<br>Top features for win probability (Random Forest). Batting efficiency features rank highest. |
| ![Residuals vs fitted](images/residuals-vs-fitted.png)<br>Residuals of the over-level regression. The spread grows in later overs. | ![Runs off the bat](images/runs-off-bat-distribution.png)<br>Most balls are dot balls or singles. |

The charts come from the project report and notebook.

## Model details
- Data split: 70% train / 30% test (random_state = 42). The test set has **205 matches**.
- Logistic Regression: accuracy 0.712, ROC-AUC 0.766, F1 0.72 (team 2 wins) and 0.70 (team 1 wins)
- Random Forest: accuracy 0.688, ROC-AUC 0.768
- The best Logistic Regression pipeline is saved with joblib (`ipl_match_winner_logreg_pipeline.joblib`). It is created when you run the notebook.

## Limits and ethics
- Accuracy around 71% is moderate, and the test set is small (205 matches). Cricket has a lot of luck, so results should not be used for betting.
- The model uses match statistics such as runs per ball and boundary rate. These are known only during or after the match, so the model shows what is linked to winning. It is not a tool to predict a match before it starts.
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
