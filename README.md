# Indian Liver Patient Diagnosis

This notebook demonstrates the implementation of supervised machine learning models to predict whether a patient has liver disease based on clinical and biochemical attributes.

The work focuses on structured medical data preprocessing, exploratory analysis, and classification model evaluation using Scikit-learn.

---

## Notebook Overview

The objective of this notebook is to classify patients into:

* Liver Disease
* No Liver Disease

The notebook includes:

* Domain understanding of liver-related medical features
* Data cleaning and preprocessing
* Exploratory Data Analysis (EDA)
* Handling categorical and numerical variables
* Feature scaling
* Train-test data splitting
* Implementation of classification algorithms
* Model evaluation and comparison

The purpose is to apply supervised learning techniques to a real-world healthcare dataset and understand how machine learning assists in medical diagnosis.

---

## Dataset

The notebook uses the **Indian Liver Patient Dataset (ILPD)**, which contains medical records of patients.

### Features

* Age
* Gender
* Total Bilirubin
* Direct Bilirubin
* Alkaline Phosphotase
* Alamine Aminotransferase (SGPT)
* Aspartate Aminotransferase (SGOT)
* Total Proteins
* Albumin
* Albumin and Globulin Ratio

### Target Variable

* Dataset label indicating:

  * 1 → Liver Disease
  * 2 → No Liver Disease

The dataset is structured for supervised binary classification modeling.

---

## Domain Analysis

Liver disease diagnosis is based on biochemical markers that reflect liver function and damage:

* **Bilirubin levels** indicate liver processing efficiency
* **SGPT and SGOT enzymes** reflect liver cell damage
* **Alkaline Phosphotase** indicates bile duct function
* **Protein levels and Albumin ratio** reflect liver synthesis capability

These medical indicators collectively help determine the presence or absence of liver disease.

---

## Data Preprocessing

The notebook includes:

* Initial dataset inspection (`head()`, `info()`, `describe()`)
* Handling missing values
* Encoding categorical variable (Gender)
* Feature scaling using `StandardScaler`
* Train-test split
* Class distribution verification

---

## Mathematical Foundation

The implemented models follow supervised classification principles where:

* Input features (X) represent clinical measurements
* Target variable (y) represents liver disease diagnosis
* The model learns patterns from medical indicators to predict disease presence

Performance evaluation includes:

* Accuracy
* Precision
* Recall
* Confusion Matrix
* Classification Report

In medical diagnosis tasks, recall is particularly important to reduce false negatives.

---

## Workflow

Import required libraries
Load dataset
Perform exploratory data analysis
Encode categorical features
Separate features and target variable
Scale numerical features
Split data into training and testing sets
Train classification models
Evaluate and compare model performance

---

## Models Implemented

* Logistic Regression
* K-Nearest Neighbors (KNN)
* Decision Tree Classifier

Each model is trained and evaluated to compare predictive performance.

---

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn

---

## Training Credit

This notebook was completed as part of the Machine Learning training conducted by Codinza.

### Learning Outcome

* Gained experience working with healthcare datasets
* Understood preprocessing of clinical and biochemical data
* Applied encoding and feature scaling techniques
* Implemented and compared multiple classification models
* Strengthened understanding of supervised learning in medical diagnosis

---

## Author

Kavya Garlapati || Developer || [LinkedIn ↗](https://www.linkedin.com/in/kavya-garlapati/)
