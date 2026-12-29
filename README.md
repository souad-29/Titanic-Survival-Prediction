# Titanic Survival Prediction

## Project Overview
A supervised machine learning project that predicts whether a passenger
survived the Titanic disaster.

## What the Notebook Covers
- Exploratory data analysis
- Feature engineering and preprocessing with a scikit-learn pipeline
- Logistic Regression, Random Forest and XGBoost with cross-validation
- Hyperparameter tuning with GridSearchCV
- Evaluation, feature importance and bias analysis
- Predictions for the test set

## Results
The selected model is a tuned Random Forest.

| Metric | Score |
|---|---|
| Cross-validation accuracy | 0.833 |
| Validation accuracy | 0.816 |
| Precision | 0.781 |
| Recall | 0.725 |
| F1-score | 0.752 |
| ROC-AUC | 0.856 |

Performance differs across sex and passenger class. For example, the model
identified only 7% of the male first-class survivors.

## How to Run
1. Create and activate a virtual environment.
2. Run `pip install -r requirements.txt`.
3. Download the data from [Kaggle](https://www.kaggle.com/competitions/titanic/data)
   and put `train.csv`, `test.csv` and `gender_submission.csv` in `data/`.
4. Open `notebooks/titanic-survival-prediction.ipynb` and choose **Run All**.

## Project Structure
- `notebooks/`: the analysis notebook
- `data/`: dataset files (downloaded separately)
- `requirements.txt`: Python dependencies