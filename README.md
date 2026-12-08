# House Price Prediction in Nigeria (Linear Regression)

## Overview
A regression project in Python that predicts house prices in Nigeria from property features and location.

## Dataset
- File: `data/NHD.csv`
- 24,326 rows, 8 columns: bedrooms, bathrooms, toilets, parking_space, title, town, state, price
- Target: price
- No missing values

## Tools and Libraries
Python, Jupyter Notebook, pandas, NumPy, seaborn, scikit-learn

## Methodology
1. Explored the data (head, tail, shape, summary statistics, missing values)
2. Visualised price against bedrooms, bathrooms and town with seaborn
3. Split into 70% training and 30% testing (random_state=2)
4. Converted categorical columns (title, town, state) into numbers with one-hot encoding
5. Trained a Linear Regression model
6. Evaluated with R², MAE and RMSE

## Results
- R²: 0.0007
- MAE: about 515 million naira
- RMSE: about 21.7 billion naira

The model performs poorly. Prices contain extreme outliers (the highest is 350 billion naira, while the median is 85 million), which distort a linear model.

## Next Steps
- Remove or cap extreme price outliers
- Apply a log transform to price
- Try other models such as Random Forest

## How to Run
1. Clone this repository
2. Install the libraries: `pip install -r requirements.txt`
3. Open `house_model.ipynb` in Jupyter and run all cells

## Author
Mitche-y
