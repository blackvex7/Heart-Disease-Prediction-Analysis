# Heart Disease Prediction & Analysis

![Python](https://img.shields.io/badge/Language-Python-blue)
![Machine Learning](https://img.shields.io/badge/Domain-Machine%20Learning-green)
![Scikit-learn](https://img.shields.io/badge/Library-Scikit--learn-orange)
![Google Colab](https://img.shields.io/badge/Platform-Google%20Colab-yellow)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/blackvex7/Heart-Disease-Prediction-Analysis/blob/main/Heart_Disease_Prediction.ipynb)

## Overview

This project explores heart disease classification and maximum heart rate prediction using data science and machine learning techniques.

It demonstrates an end-to-end analytical workflow, including data preprocessing, exploratory data analysis, model training, performance evaluation, and visualization.

## Project Objectives

- Explore relationships between cardiovascular health variables.
- Perform data cleaning and preprocessing.
- Compare classification algorithms.
- Predict maximum heart rate using regression models.
- Evaluate machine learning model performance.
- Present analytical findings through visualizations.

## Dataset Features

| Feature | Description |
|---|---|
| age | Age |
| sex | Sex |
| cp | Chest pain type |
| trestbps | Resting blood pressure |
| chol | Serum cholesterol |
| fbs | Fasting blood sugar indicator |
| restecg | Resting ECG results |
| thalach | Maximum heart rate achieved |
| exang | Exercise-induced angina |
| oldpeak | ST depression |
| slope | ST segment slope |
| ca | Number of major vessels |
| thal | Thalassemia-related category |
| target | Heart disease classification label |

The notebook requires a local heart.csv dataset. The original dataset source and redistribution license must be verified.

## Data Science Workflow

1. Data collection and loading
2. Dataset inspection
3. Missing value analysis
4. Duplicate removal
5. Exploratory data analysis
6. Feature scaling
7. Training and testing split
8. Machine learning model training
9. Performance evaluation
10. Visualization and interpretation

## Machine Learning Models

### Classification

- Logistic Regression
- K-Nearest Neighbors (KNN)

Classification models explore the prediction of the heart disease target label.

### Regression

- Simple Linear Regression
- Multiple Linear Regression

Regression models explore the prediction of maximum heart rate using age and other available features.

## Evaluation Metrics

### Classification Metrics

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### Regression Metrics

- R-squared (R²)
- Mean Squared Error (MSE)

## Data Visualization

- Target distribution
- Age distribution
- Cholesterol distribution
- Correlation heatmap
- Chest pain analysis
- Confusion matrices
- Feature coefficients
- Actual vs predicted values
- Residual plots
- Model comparison dashboard

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| NumPy | Numerical computation |
| Pandas | Data manipulation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning |
| Google Colab | Development environment |
| GitHub | Project publication |

## Project Structure

    Heart-Disease-Prediction-Analysis/
    |
    |-- Heart_Disease_Prediction.ipynb
    |-- README.md

## How to Run

1. Open the notebook using the Google Colab link.
2. Obtain the original heart.csv dataset from an authorized source.
3. Upload the dataset to Google Colab.
4. Update the CSV file path to match its uploaded location.
5. Select Runtime > Run all.
6. Explore the generated results and visualizations.

## Learning Outcomes

- Data cleaning and preprocessing
- Exploratory data analysis
- Supervised machine learning
- Classification and regression
- Model performance evaluation
- Statistical visualization
- Analytical interpretation

## Limitations

- KNN hyperparameter selection uses the test set, which may produce optimistic performance estimates.
- Some final interpretations contain manually entered metrics.
- Missing value handling should be applied consistently across all models.
- Independent dataset validation has not been performed.
- The original dataset source requires verification.

## Future Improvements

- Hugging Face dataset integration
- Cross-validation
- Hyperparameter optimization using GridSearchCV
- Random Forest and Decision Tree models
- ROC-AUC analysis
- Automated evaluation reports
- Improved reproducibility

## Author

**Muhammad Danish Mumtaz**

Data Science Undergraduate  
University of Central Punjab

Interests: Data Science, Artificial Intelligence and Machine Learning.

GitHub: https://github.com/blackvex7

## Disclaimer

This project is intended for educational and machine learning research purposes only. It is not a clinically validated medical diagnostic tool.
