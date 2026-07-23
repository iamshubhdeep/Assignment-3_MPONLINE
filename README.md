# Salary Prediction using Polynomial Regression

## Details

- Name : Shubhdeep Singh
- Application No. : IN26011804
- College Reg. No. : 23BCE11460
- Batch No. : 1(A)
- Email Id : shubhdeep.23bce11460@vitbhopal.ac.in

## Objective
The objective of this project is to build a Polynomial Regression model (Degree = 3) to predict employee salaries based on their position level, capturing the non-linear relationship between hierarchy and compensation.

## Dataset Link
- [Kaggle: Position Salaries Dataset](https://www.kaggle.com/datasets/akram24/position-salaries)

## Methodology
1. **Data Understanding**: Inspected the dataset, verified feature types, and confirmed `Level` as the input feature and `Salary` as the target variable.
2. **Data Preprocessing**: Checked for missing values and split the dataset into 80% training and 20% testing sets using `train_test_split`.
3. **Model Development**: Transformed `Level` using `PolynomialFeatures(degree=3)` and trained a `LinearRegression` model on the transformed features.
4. **Model Evaluation**: Evaluated performance using MAE, MSE, and $R^2$ score, along with a continuous polynomial regression curve overlay.

## Libraries Used
- `pandas`
- `numpy`
- `matplotlib`
- `scikit-learn`
- `kaggle`

## Results
- **MAE:** 70,635.25
- **MSE:** 6,263,853,282.86
- **$R^2$ Score:** 0.8763

## Conclusion
Polynomial Regression (Degree 3) effectively models the non-linear relationship in the Position Salaries dataset ($R^2 \approx 0.8763$). While Linear Regression assumes a straight-line fit, Polynomial Regression incorporates higher-degree feature terms to fit exponential growth trends, making it well-suited for executive salary structures.
