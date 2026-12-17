
#  Credit Card Transaction Fraud Detection Using Machine Learning

## 📌 Project Overview

This project focuses on detecting fraudulent financial transactions using Machine Learning classification algorithms. It uses transaction-related information and user behaviour patterns to classify transactions as fraudulent or non-fraudulent.

The project includes data preprocessing, Exploratory Data Analysis (EDA), data visualisation, model building, hyperparameter tuning, and model evaluation.

## 📂 Dataset Information

- **Dataset:** fraud_detection_elite_v3.csv
- **Total Records:** 12,000
- **Total Features:** 21
- **Target Variable:** `is_fraud`

### Target Distribution

| Class | Transactions | Percentage |
|---|---:|---:|
| Non-Fraud (0) | 11,536 | 96.13% |
| Fraud (1) | 464 | 3.87% |

The dataset contains no missing values.

### Dataset Features

| Feature | Description |
|---|---|
| transaction_id | Unique transaction ID |
| user_id | User identification |
| amount | Transaction amount |
| transaction_type | Type of transaction |
| merchant_category | Merchant category |
| timestamp | Transaction date and time |
| transaction_frequency | Transaction frequency |
| avg_user_amount | Average user transaction amount |
| deviation_from_avg | Deviation from average amount |
| transaction_gap_seconds | Time gap between transactions |
| account_age_days | Account age |
| failed_attempts | Failed transaction attempts |
| device_type | Device used |
| location | Transaction location |
| is_foreign_transaction | Foreign transaction indicator |
| unusual_amount_flag | Unusual amount indicator |
| velocity_flag | Transaction velocity indicator |
| new_device_flag | New device indicator |
| location_change_flag | Location change indicator |
| night_transaction_flag | Night transaction indicator |
| is_fraud | Target variable |

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## 🔍 Project Workflow

### 1. Data Collection
Loaded the financial transaction dataset using Pandas.

### 2. Data Inspection
- Dataset shape
- Column information
- Data types
- Missing value checking
- Statistical summary

### 3. Exploratory Data Analysis (EDA)

Performed data analysis and visualisation to understand:

- Fraud vs Non-Fraud transactions
- Transaction types
- Merchant categories
- Device types
- Transaction locations

### 4. Data Preprocessing

- Removed unnecessary identifier and time-related columns.
- Encoded categorical variables using LabelEncoder.
- Separated independent and dependent variables.
- Split the dataset into training and testing sets.
- Used 70% training data and 30% testing data.

## 🤖 Machine Learning Algorithms

Four classification algorithms were implemented.

### 1. K-Nearest Neighbors (KNN)

Used KNN to classify transactions based on neighbouring data points.

**Hyperparameter Tuning using GridSearchCV:**

- n_neighbors: [3, 5, 7, 9, 11]
- weights: ['uniform', 'distance']
- Cross-validation: 10 folds

**Best Parameters Recorded:**
- n_neighbors = 11
- weights = distance

### 2. Random Forest Classifier

Implemented Random Forest using multiple decision trees.

**Parameters:**
- n_estimators = 100
- random_state = 42
- class_weight = balanced

### 3. Gaussian Naive Bayes

Applied Gaussian Naive Bayes for probabilistic classification based on Bayes' theorem.

### 4. Decision Tree Classifier

Implemented Decision Tree classification using the entropy criterion.

## 📊 Model Performance

The following accuracy values were recorded in the notebooks.

| Algorithm | Accuracy |
|---|---:|
| KNN | 96.00% |
| Random Forest | 96.67% |
| Gaussian Naive Bayes | 94.39% |
| Decision Tree | 94.69% |

### Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

**Important:** The dataset is highly imbalanced. Therefore, accuracy alone is not sufficient. Fraud-class recall and F1-score are important when evaluating the ability to identify fraudulent transactions.

## 📁 Project Structure

```text
Fraud-Detection/
│
├── fraud_detection_elite_v3.csv
│
├── fraud.ipynb
│
├── fraud.random_forest.ipynb
│
├── fraud_bayes.ipynb
│
├── fraud_decision_tree.ipynb
│
└── README.md
```

## ⚙️ Installation

Install the required libraries:

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

## ▶️ How to Run the Project

1. Download or clone the repository.
2. Keep all notebooks and the CSV dataset in the same folder.
3. Open Command Prompt or Terminal.
4. Navigate to the project folder.
5. Run:

```bash
jupyter notebook
```

6. Open the notebooks and execute the cells one by one.

**Note:** Make sure the CSV filename matches the filename used in the notebook code.

## 🚀 Future Improvements

- Improve fraud detection recall.
- Apply SMOTE for handling class imbalance.
- Perform advanced hyperparameter tuning.
- Implement additional classification algorithms.
- Compare models using Precision-Recall curves.
- Develop an interactive fraud detection application using Streamlit.
- Save trained models for future predictions.

## ⚠️ Limitations

- The dataset contains imbalanced classes.
- The recorded models have relatively low fraud-class recall.
- The models have not been validated for real-world financial deployment.
- Further preprocessing and evaluation are required before production use.

#
## 🎯 Conclusion

This Fraud Detection project demonstrates the application of Machine Learning techniques to identify potentially fraudulent financial transactions.

By implementing and comparing four classification algorithms — K-Nearest Neighbors (KNN), Random Forest, Gaussian Naive Bayes, and Decision Tree — the project explores different approaches to fraud classification.

Among the tested models, Random Forest achieved the highest recorded accuracy of **96.67%**. However, the evaluation also highlights the challenges of imbalanced datasets, particularly the need to improve fraud detection recall.

Overall, this project provided practical experience in data preprocessing, Exploratory Data Analysis, data visualisation, model training, hyperparameter tuning, and performance evaluation.

It also provides a foundation for further improvements in building more reliable and effective fraud detection systems.










