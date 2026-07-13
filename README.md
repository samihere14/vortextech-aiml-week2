## MUHAMMAD SAMI
AI & ML Internship Track — Week 2 of 4
Task: Build a Classification Model

## What this project does
This builds on the Week 1 task — I used the same cleaned Titanic dataset (`titanic_cleaned.csv`) and trained a classification model to predict `survived` (0/1), a clean binary target.

In the notebook I:
- Select feature columns and drop the ones that would leak the answer directly (`alive`,
  which is just a text copy of `survived`; `class` and `embark_town`, which duplicate
  `pclass` and `embarked`)
- One-hot encode the categorical features (`sex`, `embarked`, `who`) with `pd.get_dummies()`
- Split the data 80/20 into training and testing sets
- Train a **Logistic Regression** model and evaluate it with accuracy, precision, recall, and F1-score
- Train a **Decision Tree** as a second model for comparison
- Compare both models side by side and write up a short interpretation of the results,
  including what limited performance and what I'd try next

## Results (this run)
| Metric    | Logistic Regression | Decision Tree |
|-----------|----------------------|---------------|
| Accuracy  | 0.806                | 0.716         |
| Precision | 0.750                | 0.625         |
| Recall    | 0.750                | 0.667         |
| F1-score  | 0.750                | 0.645         |

## Files
- `Week2_Classification_Model.ipynb` — main notebook with code, markdown explanations, and outputs
- `titanic_cleaned.csv` — cleaned dataset from Week 1, used as input here

## How to run
1. Install dependencies:
   ```
   pip install pandas scikit-learn jupyter
   ```
2. Launch Jupyter:
   ```
   jupyter notebook
   ```
3. Open `Week2_Classification_Model.ipynb` and run all cells (`Cell -> Run All`).
