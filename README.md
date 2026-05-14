# Insurance Cost Prediction

Machine learning regression project predicting medical insurance charges using multiple regression and ensemble learning models.

## Dataset
- Medical Cost Personal Dataset (Kaggle)
- Features include:
  - age
  - sex
  - BMI
  - number of children
  - smoking status
  - region

## Project Workflow
- Exploratory Data Analysis (EDA)
- Missing value inspection
- One-hot encoding for categorical variables
- Log transformation of insurance charges
- Model comparison and evaluation

## Models Used
- Linear Regression
- LASSO Regression
- Random Forest Regressor
- XGBoost Regressor

## Results

| Model | RMSE | R² |
|---|---|---|
| Linear Regression | ~0.24 | ~0.78 |
| LASSO Regression | ~0.24 | ~0.78 |
| Random Forest | ~0.18 | ~0.88 |
| XGBoost | ~0.16 | ~0.90 |

## Key Insights
- Insurance charges were heavily right-skewed, so a log transformation improved model performance significantly.
- Smoking status had one of the strongest impacts on medical costs.
- Ensemble models (Random Forest and XGBoost) outperformed linear models by capturing nonlinear relationships and interactions.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- Jupyter Notebook