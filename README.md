# Medical Appointment No-Show Analysis

This project analyzes a real-world medical appointment dataset to identify key factors that influence whether a patient attends or misses their scheduled appointment.

The study combines exploratory data analysis (EDA), correlation analysis, and a Logistic Regression model to predict No-Show behavior.

---

## 1. Problem Definition

Missed hospital appointments cause wasted medical resources, longer waiting lists, and financial loss.  
The goal of this project is to answer the question:

**“Can we predict whether a patient will miss their appointment based on demographic and behavioral features?”**

---

## 2. Data & Preprocessing

Dataset source: *Kaggle – Medical Appointment No-Show Dataset*

Key preprocessing steps applied:
- Removed invalid age values
- Converted categorical features to numeric
- Created `waiting_days` feature
- Standardized column names
- Handled missing / inconsistent values

---

## 3. Correlation Analysis

A correlation matrix was generated to examine the relationships between features and the **No-Show outcome**.

Main observations:
- Weak negative correlation between Age and No-Show
- Slight positive correlation between SMS_received and No-Show
- Chronic conditions show minimal correlation
- No feature alone is a strong predictor — behavior is multi-factor

---

## 4. Model & Methodology

Machine learning model used:
- Logistic Regression (train-test split = 75/25)

Model outputs:
- Accuracy score
- Confusion matrix
- Classification report

---

## 5. Results & Evaluation

Key findings:
- Majority of missed appointments occur in younger age groups
- Receiving an SMS reminder does **not always guarantee attendance**
- Health conditions (diabetes, hypertension, alcoholism) show weak impact
- Behavioral and social factors likely play a larger role

---

## 6. AI Prompt Log

A dedicated **Prompt Log** was created to transparently document how AI was used during the project.  
This supports academic integrity and reproducibility.

---

## 7. Source Code

All analyses and model training are implemented in the notebook:

**`Untitled0.ipynb`**

The file contains:
- Data cleaning steps  
- Exploratory analysis  
- Correlation visualization  
- Logistic Regression model training & evaluation  

---

## 8. Notebook Download

To view or run the project:
1. Download the notebook file from this repository  
2. Open it in Google Colab or Jupyter Notebook  
3. Run all cells

---

## 9. Author

Project owner: Omer Akpinar, Orkan Aytekin

---

## 10. License

This repository is for academic research and learning purposes.
