# Megaline Plan Recommendation — Intro to Machine Learning

This project trains a simple classifier to recommend one of two Megaline plans (Smart or Ultra) to subscribers based on their usage behavior. The goal is to build a model with accuracy >= 0.75.

## Files
- `Intro_Machine_Learning.ipynb` — Jupyter notebook that loads the dataset, splits it (60/20/20), trains a Decision Tree model (max_depth tuned), compares to a DummyClassifier baseline, and evaluates on the test set.

## Dataset
The notebook loads the dataset directly from:

`https://practicum-content.s3.us-west-1.amazonaws.com/datasets/users_behavior.csv`

The target column is `is_ultra` (1 = Ultra, 0 = Smart).

## Quick setup (PowerShell)
1. Ensure you have Python 3.8+ installed.
2. (Optional) Create and activate a virtual environment.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

3. Install minimal dependencies:

```powershell
python -m pip install --upgrade pip
pip install pandas scikit-learn jupyter
```

## How to run
- Open `Intro_Machine_Learning.ipynb` in Jupyter or VS Code and run the cells in order.
- The notebook will:
  - load the CSV from the URL above,
  - split data into train/validation/test sets (60/20/20),
  - train a DummyClassifier baseline and a DecisionTreeClassifier (tuned for max_depth 1–5),
  - print validation and test accuracies.

## Model summary
- Target: `is_ultra`
- Models used: DummyClassifier (most_frequent baseline), DecisionTreeClassifier (max_depth tuned)
- Data split: 60% train, 20% validation, 20% test
- Project accuracy goal: 0.75

## Next steps / improvements
- Add feature engineering and scaling where appropriate.
- Use cross-validation and GridSearchCV for more robust hyperparameter tuning.
- Try ensemble models (RandomForest, XGBoost) and compare precision/recall.
- Add a small unit test or notebook output cell that saves final model metrics for reproducibility.

## Notes
- The notebook is self-contained and downloads the data at runtime. No extra dataset files are included in the repo.

---
Generated to provide a concise project overview and run instructions; see `Intro_Machine_Learning.ipynb` for implementation details and results.
