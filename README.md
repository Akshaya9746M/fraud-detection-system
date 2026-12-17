
#  Credit Card Transaction Fraud Detection Using Machine Learning

## 1. Project Overview

This project focuses on detecting fraudulent financial transactions using different Machine Learning classification algorithms.

The main objective is to identify fraudulent and legitimate transactions and compare the performance of multiple ML models.


The model classifies transactions into two categories:

- 0 – Non-Fraudulent
- 1 – Fraudulent

## 2. Dataset Information

Dataset Name: fraud_detection_elite_v3.csv

The dataset contains 12,000 rows and 16 columns.

### Features

- amount
- transaction_type
- merchant_category
- transaction_frequency
- avg_user_amount
- account_age_days
- failed_attempts
- device_type
- location
- is_foreign_transaction
- unusual_amount_flag
- velocity_flag
- new_device_flag
- location_change_flag
- night_transaction_flag
- is_fraud (Target Variable)

## 3. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## 4. Project Workflow

### Step 1: Import Libraries

Import the required Python libraries.

### Step 2: Load Dataset

Load the CSV dataset using Pandas.

### Step 3: Data Understanding

- Check dataset shape.
- Display first and last records.
- Check data types.
- Identify missing values.

### Step 4: Data Cleaning

Remove unnecessary columns such as transaction IDs, user IDs, and timestamp-related fields where present.

### Step 5: Exploratory Data Analysis (EDA)

Analyze the dataset using value counts and understand the distribution of fraud and non-fraud transactions.

### Step 6: Data Visualization

Create bar charts to visualize:
- Fraud distribution
- Transaction type
- Merchant category
- Device type
- Transaction location

### Step 7: Label Encoding

Convert categorical columns into numerical values using LabelEncoder.

### Step 8: Feature Selection

Separate independent variables (X) and dependent variable (y).

- X – Input features
- y – Target variable (is_fraud)

### Step 9: Train-Test Split

Split the dataset into training and testing data.

- Training: 70%
- Testing: 30%
- Random State: 42

### Step 10: Feature Scaling

Apply StandardScaler to normalize the feature values.

### Step 11: Model Building

Build the K-Nearest Neighbors classifier using KNeighborsClassifier.

### Step 12: Model Training

Train the KNN model using the training dataset.

### Step 13: Prediction

Predict fraud and non-fraud transactions using the testing dataset.

### Step 14: Model Evaluation

Evaluate the model using:

- Accuracy Score
- Confusion Matrix
- Classification Report
- Precision
- Recall
- F1-Score

### Step 15: Hyperparameter Tuning

Use GridSearchCV to find suitable KNN parameters.

Parameters tested:
- n_neighbors: 3, 5, 7, 9, 11
- weights: uniform, distance
- Cross-validation: 10 folds

Best Parameters:

- n_neighbors = 11
- weights = distance

### Step 16: Final Model

Train the final KNN model using the best parameters and evaluate its performance.


## 5. Model Accuracy

The following accuracy values were obtained from the uploaded notebooks:

| Machine Learning Algorithm | Accuracy |
|---|---:|
| K-Nearest Neighbors (KNN) | 96.00% |
| Random Forest | 96.67% |
| Naive Bayes | 94.39% |
| Decision Tree | 94.69% |
| Support Vector Machine (SVM) | 96.17% |

**Best Accuracy:** Random Forest achieved the highest accuracy of 96.67%.

## 6. Installation

Install the required libraries:

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

## 7. How to Run the Project

1. Download or clone the project.
2. Install the required libraries.
3. Place the CSV dataset in the project folder.
4. Open Jupyter Notebook or VS Code.
5. Open the fraud detection notebook.
6. Run all cells sequentially.
7. View the model evaluation results.

## 8. Project Structure

```text
Fraud-Detection/
│
├── fraud(2).ipynb
├── fraud_detection_elite_v3.csv
└── README.md
```

## 9. Conclusion

This project demonstrates how Machine Learning can be used to identify fraudulent transactions using the KNN classification algorithm.

It covers data preprocessing, exploratory data analysis, visualization, model training, evaluation, and hyperparameter tuning.




