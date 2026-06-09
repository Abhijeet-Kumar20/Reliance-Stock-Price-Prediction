# Reliance Stock Price Prediction using LSTM

LSTM-based stock price forecasting using historical stock market data for Reliance Industries Ltd. sourced from Yahoo Finance.

---

## Overview

This project leverages Long Short-Term Memory (LSTM) neural networks to forecast stock closing prices using historical OHLCV (Open, High, Low, Close, Volume) data. The objective is to analyze historical market trends and predict future stock price movements using deep learning techniques.

---

## Technologies Used

- Python
- TensorFlow / Keras
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Seaborn
- Yahoo Finance (yFinance)

---

## Dataset

Historical stock market data for **Reliance Industries Ltd. (RELIANCE.NS)** was obtained from Yahoo Finance.

### Features Used

- Open
- High
- Low
- Close
- Volume

---

## Project Workflow

1. Data Collection using Yahoo Finance API
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Selection
5. Data Scaling and Normalization
6. LSTM Model Development
7. Model Training and Validation
8. Performance Evaluation
9. Visualization of Predictions

---

## Exploratory Data Analysis

### Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)

The correlation heatmap was used to analyze relationships among stock market features. Strong positive correlations were observed between Open, High, Low, and Close prices, indicating similar market movement patterns. This analysis helped identify redundant features and supported feature selection prior to model training.

---

## Model Architecture

The forecasting model consists of:

- Multiple LSTM layers
- Dropout layers for regularization
- Dense output layer for price prediction

---

## Model Training

### Training vs Validation Loss

![Loss Curve](images/loss_curve.png)

The training and validation loss curves demonstrate stable convergence during training and indicate effective learning without significant overfitting.

---

## Results

### Actual vs Predicted Stock Prices

![Prediction Plot](images/prediction_plot.png)

Comparison of actual and predicted Reliance Industries stock prices on the test dataset.

### Model Performance

The trained LSTM model achieved strong forecasting performance on unseen test data:

- **MAPE:** 5.94%
- **MAE:** ₹85.54
- **RMSE:** ₹90.63
- **Normalized RMSE:** 6.37%

These results indicate that the model was able to forecast stock prices with an average prediction error of approximately 6%.

---

## Future Improvements

- Incorporate financial news and sentiment analysis
- Perform hyperparameter optimization
- Extend the model to multiple stocks
- Explore Transformer-based time-series architectures
- Deploy the model as a web application

---

## Development Environment

- Google Colaboratory
- Python 3.x

---

## Author

**Abhijeet Kumar**
