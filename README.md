# Heart_Disease_Prediction
An end-to-end Heart Disease Prediction project using Machine Learning. Includes data preprocessing, EDA, feature engineering, and comparison of six classification algorithms: Logistic Regression, Decision Tree, Random Forest, KNN, SVM, and XGBoost. Model evaluation using Accuracy, Precision, Recall, F1-score, ROC-AUC, and 5-Fold Cross-Validation.
# ❤️ Heart Disease Prediction using Machine Learning

## 📌 Project Overview
This project aims to predict the presence of heart disease using Machine Learning classification algorithms based on patients' clinical and medical attributes. It demonstrates an end-to-end Data Science workflow, from data preprocessing and exploratory data analysis to model training, evaluation, and prediction.

This project is part of the **DataMites AI Internship Capstone Program**.

## 🎯 Problem Statement
To build a machine learning classification system that predicts whether a patient has heart disease based on medical features and compares multiple algorithms to identify the best-performing model.

## 📂 Dataset
The project uses two CSV files:
- `values.csv` – Contains patient input features.
- `labels.csv` – Contains target labels indicating heart disease presence.

Both datasets are merged using the common `patient_id` column.

## 🛠️ Technologies Used
- Python
- Pandas & NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- Jupyter Notebook

## ⚙️ Project Workflow
1. Data Loading and Merging
2. Data Understanding and Cleaning
3. Exploratory Data Analysis (EDA)
4. Data Preprocessing
5. Feature Engineering and One-Hot Encoding
6. Train-Test Split (80:20)
7. Feature Scaling using StandardScaler
8. Machine Learning Model Training
9. Model Evaluation and Comparison
10. Stratified 5-Fold Cross-Validation
11. Best Model Selection
12. Permutation Feature Importance
13. Final Prediction

## 🤖 Machine Learning Algorithms
Six classification algorithms are implemented and compared:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. K-Nearest Neighbors (KNN)
5. Support Vector Machine (SVM)
6. XGBoost Classifier

## 📊 Model Evaluation Metrics
Models are evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix
- ROC Curve
- Stratified 5-Fold Cross-Validation

The final model is selected based on cross-validated F1-score, with ROC-AUC as a secondary criterion.

## 📁 Project Structure

```text
Heart-Disease-Prediction/
│
├── Heart_Disease_Prediction.ipynb
├── values.csv
├── labels.csv
└── README.md
```

## 🚀 How to Run the Project

**1. Clone the repository**

```bash
git clone YOUR_REPOSITORY_URL
```

**2. Navigate to the project folder**

```bash
cd Heart-Disease-Prediction
```

**3. Install the required libraries**

```bash
pip install numpy pandas matplotlib scikit-learn xgboost jupyter
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open and execute**

Open `Heart_Disease_Prediction.ipynb` and run the cells sequentially.

Ensure that `values.csv` and `labels.csv` are available in the project directory.

## 💡 Key Learnings
- Hands-on experience with data preprocessing and EDA.
- Understanding and implementing multiple classification algorithms.
- Feature engineering and data scaling.
- Evaluating models using different performance metrics.
- Applying cross-validation for reliable model comparison.
- Understanding feature importance and model selection.

## ⚠️ Disclaimer
This project is developed for educational purposes only. Its predictions are not clinically validated and should not be used as a substitute for professional medical diagnosis.

## 👨‍💻 Author
**Sudarsi Guruchandra**

Machine Learning | Data Science | Python

