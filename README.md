# heart-disease-analysis
Identifying Potential Heart Disease Patient with Machine Learning


## Project Overview

This project analyzes a heart disease dataset to understand the medical and demographic factors associated with heart disease.

The analysis focuses on:

* Data cleaning
* Exploratory data analysis
* Data visualization
* Handling invalid medical values
* Categorical analysis
* Feature preprocessing
* Data preparation for classification modeling

The dataset is prepared for building a machine-learning classification model that can predict whether a patient is likely to have heart disease.

---

## Business Problem

Heart disease can be influenced by several medical and lifestyle-related factors.

Some of the main factors examined in this project include:

* Age
* Gender
* Chest pain type
* Resting blood pressure
* Cholesterol level
* Fasting blood sugar
* Maximum heart rate
* Exercise-induced angina
* Electrocardiogram results
* ST-segment measurements

The main objective is to study how these variables relate to heart disease and prepare the data for predictive classification modeling.

---

## Dataset

The dataset contains medical and demographic information about patients.

| Column           | Description                              |
| ---------------- | ---------------------------------------- |
| `Age`            | Age of the patient                       |
| `Sex`            | Gender of the patient                    |
| `ChestPainType`  | Type of chest pain experienced           |
| `RestingBP`      | Resting blood pressure                   |
| `Cholesterol`    | Serum cholesterol level                  |
| `FastingBS`      | Fasting blood sugar indicator            |
| `RestingECG`     | Resting electrocardiogram result         |
| `MaxHR`          | Maximum heart rate achieved              |
| `ExerciseAngina` | Indicates exercise-induced angina        |
| `Oldpeak`        | ST depression caused by exercise         |
| `ST_Slope`       | Slope of the peak exercise ST segment    |
| `HeartDisease`   | Target variable indicating heart disease |

---

## Target Variable

The target variable is:

```text
HeartDisease
```

It contains two classes:

| Value | Meaning                |
| ----- | ---------------------- |
| `0`   | No heart disease       |
| `1`   | Heart disease detected |

This makes the project a binary classification problem.

---

## Project Workflow

The project follows the steps below:

1. Import the required Python libraries.
2. Load and inspect the dataset.
3. Review the dataset structure and data types.
4. Check for missing values.
5. Identify duplicate records.
6. Analyze the target-variable distribution.
7. Examine numerical feature distributions.
8. Identify invalid zero values in medical columns.
9. Replace invalid values using valid observations.
10. Compare distributions before and after cleaning.
11. Analyze categorical variables.
12. Visualize relationships with heart-disease outcomes.
13. Encode categorical features.
14. Prepare the final dataset for classification modeling.

---

## Data Cleaning

The dataset contained zero values in certain medical columns where a value of zero may not represent a realistic clinical measurement.

For example, the project checks and cleans variables such as:

* Resting blood pressure
* Cholesterol

The invalid zero values were treated as missing or incorrect measurements and replaced using values calculated from valid observations.

This process improves the overall quality and reliability of the dataset before machine-learning modeling.

---

## Exploratory Data Analysis

Exploratory data analysis was performed to understand patient characteristics and identify variables that may be associated with heart disease.



## Data Preprocessing

The preprocessing stage prepares the dataset for machine-learning models.

The process includes:

* Handling invalid medical values
* Removing duplicate records
* Encoding categorical variables
* Reviewing numerical distributions
* Preparing input features
* Separating the target variable
* Structuring the data for classification

These steps help convert the original dataset into a machine-learning-ready format.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---


## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/daishik10/heart-disease-analysis.git
```

### 2. Open the project directory

```bash
cd heart-disease-analysis
```

### 3. Install the required libraries

```bash
pip install -r requirements.txt
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the notebook

```text
notebooks/heart_disease_analysis.ipynb
```

---

## Current Project Status

The current version of the project includes:

* Data cleaning
* Duplicate detection
* Exploratory data analysis
* Target-variable analysis
* Numerical feature analysis
* Categorical feature analysis
* Invalid-value handling
* Data visualization
* Feature preprocessing
* Preparation for classification modeling

The next stage of the project is to train and compare machine-learning classification models.

Potential models include:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier
* Gradient Boosting Classifier
* Support Vector Machine

The models can be evaluated using:

* Accuracy
* Precision
* Recall
* F1-score
* Confusion matrix
* Classification report
* ROC-AUC score
* Cross-validation

---

## Key Skills Demonstrated

* Healthcare-data analysis
* Data cleaning
* Exploratory data analysis
* Data visualization
* Handling invalid medical values
* Categorical-variable analysis
* Feature preprocessing
* Binary classification preparation
* Python-based data analysis
* Jupyter Notebook documentation

---

## Future Improvements

Future versions of this project may include:

* Training multiple classification models
* Comparing model performance
* Hyperparameter tuning
* Cross-validation
* Confusion-matrix visualization
* ROC curve and AUC analysis
* Feature-importance analysis
* Class-imbalance handling
* Model interpretation
* Model deployment using Streamlit or Flask

---

## Author

**Daishik Kothari**

Master’s in Business Analytics

Data Analyst | Power BI | SQL | Python | Machine Learning
