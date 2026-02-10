Task 2: Stock Price Prediction - DevelopersHub Corporation

Task Objective                                                                                                                                                                                                       
The main objective of this task is to predict the next day’s closing price of a stock using historical stock data.
Understanding short-term trends in stock prices is a fundamental skill in AI/ML pipelines, especially for financial forecasting.

Specifically, this task focuses on:                                                                                                                                                                                  
1.Fetching historical stock data from Yahoo Finance using Python.                                                                                                                                                    
2.Preparing the dataset so that today’s features predict tomorrow’s closing price.                                                                                                                                   
3.Training regression models (Linear Regression and Random Forest) to make next-day predictions.                                                                                                                     
4.Evaluating model performance using Mean Absolute Error (MAE).                                                                                                                                                      
5.Visualizing actual vs predicted prices to assess prediction accuracy.                                                                                                                                                
 
Dataset Used                                                                                                                                                                                                         
Name: Apple (AAPL) stock data
Source: Yahoo Finance (via Python yfinance library)
Time Period: 2020-01-01 to 2024-01-01
Samples: Varies by trading days (~1000+ rows)

Features Used:
Open
High
Low
Volume

Target:
Next day Close price

Models Applied                                                                                                                                                                                                       
Linear Regression: Simple regression model to predict continuous values.
Random Forest Regressor (optional): Non-linear ensemble model that often gives more accurate predictions.

Tools and methods used:
yfinance: Fetch historical stock data.
pandas: Handle tabular data and perform feature engineering.
scikit-learn: Train regression models and evaluate performance.
matplotlib: Visualize actual vs predicted stock prices.

Steps Performed
1. Import Libraries
Imported Python libraries for data fetching, manipulation, modeling, and visualization.

2. Load Dataset
Downloaded Apple stock data from Yahoo Finance using yfinance.download().
Displayed first few rows using .head() to inspect data.

3. Data Preparation
Created a new column Next_Close by shifting the Close column up by one row to use as the target for next-day prediction.
Removed the last row (NaN in Next_Close) using dropna().

4. Feature Selection
Selected Open, High, Low, and Volume as input features.
Used Next_Close as the target variable.

5. Train-Test Split
Split data into training (older days) and testing (recent days) sets without shuffling (important for time-series data).

6. Train Models
Trained Linear Regression on the training set.
Optionally, trained Random Forest Regressor to improve accuracy.

7. Make Predictions
Predicted next-day closing prices on the test set.

8. Evaluate Model
Calculated Mean Absolute Error (MAE) to measure average prediction error.

9. Visualization
Plotted Actual vs Predicted next-day closing prices to see model performance visually.

Key Results and Findings                                                                                                                                                                                             
1.Prediction Accuracy:
MAE for Linear Regression ~1.6 USD (example from output)
Random Forest often performs slightly better due to capturing non-linear trends.

2.Graphical Insights:
Predicted prices (blue line) follow the trend of actual prices (black line) closely.
Small gaps indicate minor errors, larger gaps occur during sudden market changes.

3.Feature Observations:
Open, High, Low, and Volume provide useful information for predicting next-day Close price.
The model works well for short-term trends but cannot capture sudden, unexpected market events.

Insights                                                                                                                                                                                                             
Short-term stock price prediction using historical prices is feasible but has limitations due to market volatility.
The Random Forest model can capture more complex patterns than Linear Regression.
Data preparation (shifting the Close column, removing last row) is essential for proper model training.
Visualization of predictions helps understand where the model succeeds and where it fails.
