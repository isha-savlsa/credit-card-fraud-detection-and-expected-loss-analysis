# Credit Card Fraud Detection and Expected Loss Analysis

## Project Overview
This project focuses on detecting fraudulent credit card transactions using Machine Learning techniques. It analyzes transaction data, identifies fraudulent and non-fraudulent transactions, compares different classification models, and calculates the expected financial loss associated with potential fraud cases.

The main objective is to understand how Machine Learning can help identify suspicious transactions and support financial risk management.

## Dataset
The project uses a credit card transaction dataset containing numerical transaction features and a target variable named `Class`.

- **Class 0:** Non-Fraudulent Transaction
- **Class 1:** Fraudulent Transaction

## Technologies and Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras (imported in the notebook)

## Project Workflow

### 1. Data Loading and Exploration
- Load the credit card transaction dataset.
- Check the shape and structure of the data.
- Analyze fraudulent and non-fraudulent transactions.
- Examine the distribution of the target variable.

### 2. Data Preprocessing
- Identify numerical features.
- Handle missing values.
- Separate independent features and the target variable.
- Apply StandardScaler for feature scaling.
- Split the dataset into 80% training and 20% testing data.

### 3. Machine Learning Models
Three classification algorithms are implemented:

- **Logistic Regression:** Used to classify transactions as fraudulent or non-fraudulent.
- **Random Forest:** Uses multiple decision trees to improve classification.
- **Decision Tree:** Classifies transactions based on feature-based decision rules.

Class balancing is applied to address the imbalanced dataset.

### 4. Model Evaluation
The models are evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix
- ROC Curve

The performance of all three models is compared to identify the best-performing model based on Recall and ROC-AUC.

### 5. Expected Loss Analysis
The project calculates Expected Loss using the formula:

**Expected Loss = PD × LGD × EAD**

Where:
- **PD:** Probability of Default or predicted fraud probability used in this analysis.
- **LGD:** Loss Given Default, assumed to be 40%.
- **EAD:** Exposure at Default, represented by the original transaction amount.

The project also identifies the top 10 transactions with the highest calculated expected loss.

## Key Learning Outcomes
- Understanding credit card fraud detection.
- Learning data preprocessing and feature scaling.
- Implementing classification algorithms.
- Evaluating models using different performance metrics.
- Understanding imbalanced classification problems.
- Applying expected loss calculations in financial risk analysis.

## Conclusion
This project demonstrates how Machine Learning models can be used to identify potentially fraudulent credit card transactions. By comparing Logistic Regression, Random Forest, and Decision Tree models and calculating expected loss, the analysis provides an approach to identifying transactions that may require further investigation.# Credit Card Fraud Detection and Expected Loss Analysis

## Project Overview
This project focuses on detecting fraudulent credit card transactions using Machine Learning techniques. It analyzes transaction data, identifies fraudulent and non-fraudulent transactions, compares different classification models, and calculates the expected financial loss associated with potential fraud cases.

The main objective is to understand how Machine Learning can help identify suspicious transactions and support financial risk management.

## Dataset
The project uses a credit card transaction dataset containing numerical transaction features and a target variable named `Class`.

- **Class 0:** Non-Fraudulent Transaction
- **Class 1:** Fraudulent Transaction

## Technologies and Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras (imported in the notebook)

## Project Workflow

### 1. Data Loading and Exploration
- Load the credit card transaction dataset.
- Check the shape and structure of the data.
- Analyze fraudulent and non-fraudulent transactions.
- Examine the distribution of the target variable.

### 2. Data Preprocessing
- Identify numerical features.
- Handle missing values.
- Separate independent features and the target variable.
- Apply StandardScaler for feature scaling.
- Split the dataset into 80% training and 20% testing data.

### 3. Machine Learning Models
Three classification algorithms are implemented:

- **Logistic Regression:** Used to classify transactions as fraudulent or non-fraudulent.
- **Random Forest:** Uses multiple decision trees to improve classification.
- **Decision Tree:** Classifies transactions based on feature-based decision rules.

Class balancing is applied to address the imbalanced dataset.

### 4. Model Evaluation
The models are evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix
- ROC Curve

The performance of all three models is compared to identify the best-performing model based on Recall and ROC-AUC.

### 5. Expected Loss Analysis
The project calculates Expected Loss using the formula:

**Expected Loss = PD × LGD × EAD**

Where:
- **PD:** Probability of Default or predicted fraud probability used in this analysis.
- **LGD:** Loss Given Default, assumed to be 40%.
- **EAD:** Exposure at Default, represented by the original transaction amount.

The project also identifies the top 10 transactions with the highest calculated expected loss.

## Key Learning Outcomes
- Understanding credit card fraud detection.
- Learning data preprocessing and feature scaling.
- Implementing classification algorithms.
- Evaluating models using different performance metrics.
- Understanding imbalanced classification problems.
- Applying expected loss calculations in financial risk analysis.

## Conclusion
This project demonstrates how Machine Learning models can be used to identify potentially fraudulent credit card transactions. By comparing Logistic Regression, Random Forest, and Decision Tree models and calculating expected loss, the analysis provides an approach to identifying transactions that may require further investigation.
