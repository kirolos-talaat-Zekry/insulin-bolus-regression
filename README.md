# Insulin Dosage Estimation (Regression)

Machine Learning Course Project
Helwan National University, Faculty of Computers and Information Technology
Fall Semester 2026/2027

## About the Project

This project estimates the insulin bolus given to people with type 1 diabetes using machine learning regression models.

- **Dataset:** HUPA-UCM diabetes dataset, 309,392 real records from 25 patients.
- **Target:** insulin bolus amount (`bolus_volume_delivered`).
- **Challenge:** about 98.8% of the target values are zero.
- **Goal:** academic only. It is not for real insulin dosing.

## What We Did

1. Cleaned the data (missing values, duplicates, negative values, outliers).
2. Built features from past glucose, activity and carbohydrate records.
3. Encoded and scaled the data inside pipelines.
4. Split the data by patient (20 for training, 5 for testing).
5. Trained all the models we studied and compared them.
6. Tuned models with GridSearchCV.
7. Evaluated with MAE, MSE, RMSE and R².

## Models

- Simple Linear Regression
- Multiple Linear Regression
- SGD Regressor
- Decision Tree Regressor
- Random Forest Regressor
- Polynomial Regression
- Support Vector Regression (SVR)
- Neural Network (MLP)
- XGBoost (Bonus)
- LightGBM (Bonus)

## Results

- **Best model:** LightGBM, selected by cross-validation.
- **Best model using past information only:** SGD Regressor.
- On unseen patients the results are weak, mainly because of the large number of zero values.

## How to Run

1. Open `Insulin_Dosage_Estimation.ipynb` in Google Colab.
2. Upload the dataset file when the notebook asks for it.
3. Click **Runtime > Run all**.

## Team and Task Distribution

| Member | Tasks |
|---|---|
| **1. Kirolos Talaat Zekry** | Steps 1-7: Data Understanding, EDA, Cleaning and Outliers. Step 14: Simple Linear Regression |
| **2. Amal Mahmoud Kamal Ibrahim** | Steps 8-13: Feature Engineering, Preprocessing and Baseline Models. Step 16: SGD Regressor. Step 24: Sample Weight Optimization |
| **3. Ramez** | Step 15: Multiple Linear Regression. Step 21: Neural Network (MLP). Step 32: GUI Application |
| **4. Abdulrahman Ismail Ahmed** | Step 19: Polynomial Regression. Step 22: Feature Engineering Review. Step 23: Improved Feature Engineering. Step 26: XGBoost (Bonus) |
| **5. Nesma Yasser Hussein** | Step 17: Decision Tree Regressor. Step 18: Random Forest Regressor. Step 25: GridSearchCV |
| **6. Huda Mohamed Abo Elfarah** | Step 27: LightGBM (Bonus). Step 28: Final Model Selection. Step 29: Independent Test Evaluation |
| **7. Nigar Mohamed El-Sayed Heikal** | Step 20: Support Vector Regression (SVR). Step 30: Actual vs Predicted Analysis. Step 31: Saving Models and Results |

**All members:** Step 33 (Conclusion and References), Step 34 (GitHub), Step 35 (Discussion Preparation).

Each member prepares their own steps for the individual discussion, and all members understand the full project.
