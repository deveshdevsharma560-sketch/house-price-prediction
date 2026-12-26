# House Price Prediction

Predicting house prices in the Seattle area using regression models.

## Dataset
4,600 houses (Kaggle: House Price Prediction dataset). 18 features including
bedrooms, sqft, condition, year built and location. After cleaning,
about 4,505 rows were used for modeling.

## Steps
1. Removed rows with zero price and the top 1% outliers
2. Created house_age from year built
3. Used zip code (one-hot encoded) for location
4. Log-transformed price
5. Compared Linear Regression, Random Forest and Gradient Boosting
6. Validated the final model with 5-fold cross-validation

## Results
| Model | MAE | R2 |
|---|---|---|
| Linear Regression (city) | $98K | 0.687 |
| Linear Regression (zip code) | $82.7K | 0.782 |
| Gradient Boosting (zip code) | $106K | 0.679 |

5-fold cross-validation (R² on log-price) for Linear Regression with zip code: **0.81 ± 0.07**

## Key learnings
- Location (zip code) had the biggest impact on accuracy
- Simple Linear Regression outperformed tree models on this small dataset
- Scores vary slightly between folds because some zip codes have few houses

## Tools
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn