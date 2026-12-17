# Car Price Prediction with Machine Learning

Internship project (CodeAlpha, Data Science, Task 3).

## About
This project predicts the selling price of used cars from features such as present price, age, kilometres driven, fuel type, selling type, transmission and number of owners.

## Dataset
About 300 used cars (299 after removing duplicates). Prices are in lakhs.

## Tools used
Python, Pandas, Scikit-learn, Matplotlib, Seaborn, Google Colab

## Steps
1. Loaded and explored the dataset
2. Removed duplicate rows
3. Created a new feature, Car_Age, from the manufacturing year
4. Dropped Car_Name and converted the text columns (fuel type, selling type, transmission) into numbers
5. Split the data into 80% training and 20% test data
6. Trained a Linear Regression model
7. Evaluated the model using R2, MAE and RMSE, and plotted actual vs predicted prices

## Results
- R2 score: about 0.75
- MAE: about 1.47 lakhs
- RMSE: about 2.53 lakhs
- Present price was the strongest signal for the selling price

## Limitations
- The model fits the training data better than the test data
- A few predictions came out negative, which is not possible for a real price
- Next steps: try Random Forest, handle outliers, and use cross-validation

## Files
- `Car_price_prediction.ipynb`: notebook with code, charts and explanations
- `car_data.csv`: dataset
