#  Stock Price Prediction Using Machine Learning

##  Overview

This project predicts stock closing prices using Machine Learning techniques and historical stock market data. The objective is to analyze stock trends and compare the performance of different regression algorithms for short-term stock price prediction.

The project uses historical stock data containing Open, High, Low, Close, and Volume values and applies feature engineering techniques such as moving averages to improve prediction accuracy.

---

##  Objectives

- Analyze historical stock market data.
- Perform feature engineering using moving averages.
- Train and evaluate Machine Learning regression models.
- Compare prediction performance using statistical metrics.
- Visualize actual and predicted stock prices.
- Identify the most influential features affecting stock prices.

---

##  Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Jupyter Notebook

---

##  Dataset Features

The dataset contains the following stock market attributes:

- Open Price
- High Price
- Low Price
- Closing Price (Target Variable)
- Trading Volume

Additional engineered features:

- MA5 (5-Day Moving Average)
- MA20 (20-Day Moving Average)

---

## Machine Learning Models

### 1. Linear Regression

A statistical regression model that predicts stock prices by learning the relationship between input features and closing prices.

### 2. Random Forest Regressor

An ensemble learning algorithm that combines multiple decision trees to make predictions.

---

##  Model Evaluation Metrics

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

---

##  Results

### Linear Regression

- MAE: 0.91
- RMSE: 1.21
- R² Score: 0.9992

### Random Forest

- MAE: 35.01
- RMSE: 52.45
- R² Score: -0.5808

### Conclusion

The Linear Regression model significantly outperformed the Random Forest model and produced highly accurate stock price predictions.

---

##  Visualizations

The project generates the following visualizations:

### 1. Linear Regression Prediction
Comparison between actual stock prices and Linear Regression predictions.

### 2. Random Forest Prediction
Comparison between actual stock prices and Random Forest predictions.

### 3. Error Comparison Chart
Bar chart comparing MAE and RMSE values of both models.

### 4. Feature Importance Analysis
Shows which features contributed most to Random Forest predictions.

Key finding:

- High Price was the most important feature.
- Low Price was the second most important feature.
- Volume and MA20 had minimal influence.

---

 
 
##  Learning Outcomes

Through this project, the following concepts were implemented:

- Data Cleaning
- Data Preprocessing
- Feature Engineering
- Machine Learning Regression
- Model Evaluation
- Data Visualization
- Stock Market Analysis

---

 

## 👨‍💻 Author
TOOBA FATIMA
AI Industrial Training Project  
Batch 2026
