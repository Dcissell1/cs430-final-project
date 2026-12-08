# Predicting Online Purchases from Browsing Behavior

CS430: Machine Learning, Final Project. Aidan Cissell

## Research question
Can session browsing data predict whether a visitor buys something?

## Dataset
Online Shoppers Purchasing Intention Dataset (Sakar et al., 2019), UCI Machine Learning Repository, CC BY 4.0.
https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset

12,330 website sessions, 17 features, target `Revenue` (about 15.5% purchases).

## Files
| File | What it is |
|---|---|
| `CS430_Final_Project_Cissell.ipynb` | Notebook: EDA, cleaning, models, comparison, interpretation |
| `online_shoppers_intention.csv` | Dataset |
| `CS430_Final_Report_Cissell.docx` | Written report |
| `proposal.pdf` | Project proposal |
| `figures/` | Figures saved by the notebook |
| `outputs/` | Cleaning log and model comparison table saved by the notebook |

## How to run
1. Put the notebook and `online_shoppers_intention.csv` in the same folder.
2. Install the packages: `pip install pandas numpy matplotlib seaborn scikit-learn`
3. Run all cells from top to bottom (about 5-6 minutes, mostly GridSearchCV).

All randomness uses `random_state = 42`.

## Models
Dummy baselines, Logistic Regression, Random Forest (tuned with GridSearchCV) and Gradient Boosting, each run with and without `PageValues`.

## AI-use statement
Claude (Anthropic) helped write and understand some of the code used. The interpretations, written answers and report are my own, and Claude checked them for grammar and accuracy.
