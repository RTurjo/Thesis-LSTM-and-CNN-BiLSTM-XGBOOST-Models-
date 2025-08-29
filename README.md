# Deep Learning Approaches for Cryptocurrency Price Prediction: Evaluating LSTM and CNN BiLSTM-XGBoost Models


This project explores advanced deep learning techniques to predict cryptocurrency prices, with a focus on Bitcoin. Given the high volatility and non-linear nature of cryptocurrency markets, traditional statistical models often fall short. To address this, the project evaluates LSTM and proposes a hybrid CNN–BiLSTM–XGBoost model for improved prediction accuracy.

## Objectives

Evaluate the effectiveness of LSTM in forecasting Bitcoin prices.

Develop and test a hybrid CNN–BiLSTM–XGBoost model.

Apply advanced preprocessing techniques (feature selection, normalization, sequence generation).

Compare models using metrics such as MSE, Accuracy, Precision, Recall, and F1-score.

Design a scalable and generalizable model adaptable to other financial markets.

## Dataset

Source: Kaggle – Bitcoin Historical Price Dataset

Features Used: Open, High, Low, Close, Volume, etc.

Total Records: 2714 (Training, Validation, and Testing)

## Methodology
1. Models Implemented:

   LSTM Model – Captures temporal dependencies.

   CNN–BiLSTM–XGBoost Hybrid Model – Extracts features (CNN), learns time-series dependencies (BiLSTM), and refines prediction (XGBoost).

2. Preprocessing Steps:

   Feature selection

   Handling missing/irregular values

   Normalization & scaling

   Temporal windowing and sequence creation

   Data split: 60% Training, 20% Validation, 20% Testing

## Results & Analysis

LSTM showed reasonable performance but struggled with noisy data.

The CNN–BiLSTM–XGBoost model outperformed LSTM, achieving higher accuracy and lower error rates.

Hybrid approach proved more robust and generalizable.

## Performance Metrics

Metrics Used: Accuracy, Precision, Recall, F1-score, MSE

Hybrid Model consistently achieved better results compared to standalone LSTM.

## Future Work

Extend the model to broader financial assets (stocks, forex).

Improve feature engineering and enable real-time prediction systems.

Focus on energy-efficient training to reduce environmental impact.

Ensure data privacy and ethical use in financial AI applications.

Enhance model explainability and scalability.

## Author

Md. Rezwan Hossain

B.Sc. in Electrical & Computer Engineering, RUET
