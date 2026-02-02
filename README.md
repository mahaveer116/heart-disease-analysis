 Heart Disease Exploratory Data Analysis (EDA)
 Project Overview

This project focuses on Exploratory Data Analysis (EDA) of a heart disease dataset to understand patterns, distributions, and relationships between clinical features and the presence of heart disease.

The analysis uses Python, Pandas, Matplotlib, and Seaborn to visualize both numerical and categorical variables, helping uncover insights that may be useful for predictive modeling.

 Files in Repository
heart.ipynb        # Jupyter Notebook containing full EDA
README.md          # Project documentation

Technologies Used

Python 

Pandas

NumPy

Matplotlib

Seaborn

Jupyter Notebook

Dataset Description

The dataset contains medical attributes of patients along with a target variable:

Target Variable

HeartDisease

0 → No heart disease

1 → Heart disease present

Key Features

Age

Sex

RestingBP

Cholesterol

FastingBS

MaxHR

Oldpeak

ChestPainType

Exploratory Data Analysis Performed
1️) Target Variable Distribution

Bar plot of HeartDisease shows slight class imbalance

More patients have heart disease compared to those without

Insight:
Class imbalance should be considered during model training.

2️) Distribution of Numerical Features

Histograms with KDE were plotted for:

Age

Resting Blood Pressure

Cholesterol

Maximum Heart Rate (MaxHR)

Observations:

Age follows a near-normal distribution, centered around middle age

Cholesterol shows right-skewness with visible outliers

MaxHR decreases as heart disease risk increases

3️) Gender vs Heart Disease

Count plot of Sex vs HeartDisease shows:

Males have a significantly higher heart disease count

Females show lower prevalence comparatively

4️) Chest Pain Type Analysis

Chest pain types analyzed:

ATA

NAP

ASY

TA

Key Insight:

ASY (Asymptomatic) chest pain has the highest association with heart disease

ATA and NAP are more common in non-heart-disease patients

5️) Fasting Blood Sugar (FastingBS)

Patients with FastingBS = 1 show a higher proportion of heart disease

6️) Cholesterol vs Heart Disease (Box Plot)

Median cholesterol is slightly higher in heart disease patients

Significant outliers present in both classes

7️) Age vs Heart Disease (Violin Plot)

Heart disease patients tend to be older

Distribution shifts towards higher age values for positive cases

8️) Correlation Heatmap

Correlation between numerical features and heart disease:

Strong Correlations

Oldpeak → Positive correlation with heart disease

MaxHR → Negative correlation with heart disease

Moderate Correlations

Age and FastingBS show mild positive correlation

Insight:
Oldpeak and MaxHR are strong predictors and should be prioritized in modeling.

Key Insights Summary

Older age increases heart disease risk

Males are more affected than females

Asymptomatic chest pain is a strong indicator

Higher Oldpeak and lower MaxHR are associated with heart disease

Cholesterol alone is not a strong predictor due to overlap and outliers

Next Steps

Feature engineering and encoding categorical variables

Handle class imbalance

Train ML models (Logistic Regression, Random Forest, XGBoost)

Evaluate using ROC-AUC, Precision-Recall, F1-score

Author

K. Mahaveer
CSE Student | Data Science & Machine Learning Enthusiast
IIIT Nagpur
