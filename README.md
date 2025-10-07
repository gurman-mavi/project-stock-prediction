# aimlstock

S&P 500 Stock Price Movement Prediction

This project uses historical data of the S&P 500 index (^GSPC) to predict whether the market will close up or down on the following day. It employs a Random Forest Classifier and a robust backtesting methodology to evaluate the model's performance.

📋 Table of Contents
Project Goal

Methodology

Results

How to Run

Dependencies

🎯 Project Goal
The primary objective is to create a machine learning model that can accurately predict the direction of the S&P 500's closing price for the next day. The key metric for success is precision, which measures the accuracy of the positive predictions (i.e., when the model predicts the market will go up, how often is it correct?).

🛠️ Methodology
The project follows a structured machine learning workflow:

1. Data Acquisition
Historical S&P 500 data is downloaded using the yfinance library.

The data is saved to a sp500.csv file to avoid re-downloading on subsequent runs.

2. Data Cleaning and Feature Engineering
The initial dataset is filtered to include data from January 1, 1990, onwards.

Unnecessary columns like Dividends and Stock Splits are removed.

A target variable is created:

Tomorrow: The closing price of the next day.

Target: A binary variable that is 1 if Tomorrow's price is higher than the current day's Close price, and 0 otherwise.

3. Initial Modeling
A RandomForestClassifier is trained on a basic set of predictors: Close, Volume, Open, High, and Low.

A simple train-test split is performed (last 100 days as the test set).

This initial model achieved a precision of 55%.

4. Backtesting
To get a more realistic measure of performance on time-series data, a backtesting strategy was implemented.

The model is trained on an initial block of data (the first 2500 days).

It makes predictions on the next 250 days (the test set).

The training window is then expanded by 250 days, and the process repeats until the entire dataset is covered.

This ensures that the model only uses past data to make future predictions, simulating real-world application.

5. Model Improvement and Advanced Features
The initial model was improved by adding more sophisticated features and tuning the prediction process.

New Predictors: Rolling averages and trends over various time horizons (2, 5, 60, 250, and 1000 days) were added as new features. These give the model context about short-term and long-term market momentum.

Model Tuning: The RandomForestClassifier was adjusted with more estimators (n_estimators=200) and a higher minimum samples split (min_samples_split=50).

Prediction Threshold: Instead of simply predicting 0 or 1, the model was modified to predict the probability of the market going up. A higher threshold of 60% was set; the model only predicts a price increase if it is at least 60% confident. This strategy aims to increase precision by making fewer but more accurate positive predictions.

📊 Results
The implementation of advanced features, backtesting, and a higher prediction threshold led to a significant improvement in performance.

Model Version	Predictors	Prediction Threshold	Precision Score
Initial Model	OHLCV	50%	0.550
Backtested Model	OHLCV	50%	0.517
Final Improved Model	OHLCV + Rolling Averages & Trends	60%	0.597

Export to Sheets
The final model achieved a precision of ~59.7%. This means that when the model predicts the market will close higher the next day, it is correct nearly 60% of the time. While this model is not a financial strategy on its own, it demonstrates a clear predictive edge over a random guess.

🚀 How to Run
Clone the repository:

Bash

git clone <repository-url>
Navigate to the project directory:

Bash

cd <project-directory>
Install the required dependencies:

Bash

pip install -r requirements.txt
(Note: A requirements.txt file should be created from the notebook's dependencies for this to work).

Run the Jupyter Notebook:

Bash

jupyter notebook dg.ipynb
📦 Dependencies
The project requires the following Python libraries:

pandas

numpy

matplotlib

scikit-learn

yfinance

notebook