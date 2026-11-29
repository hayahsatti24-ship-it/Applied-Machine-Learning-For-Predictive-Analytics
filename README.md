# Applied Machine Learning for Predictive Analytics

### A Comparative Study of Classification, Regression, and Clustering Techniques

## Project Overview

This project explores the implementation and evaluation of machine learning techniques for biomedical predictive analysis using two publicly available datasets: the UCI Heart Disease dataset and the Scikit-learn Diabetes dataset.

Classification, regression, and clustering approaches are applied to examine different predictive tasks and compare model performance.

## Objectives

- Implement multiple machine learning algorithms for biomedical data analysis.
- Explore supervised and unsupervised learning techniques.
- Evaluate model performance using appropriate metrics.
- Compare classification models and examine feature importance.

## Datasets

**1. Heart Disease Dataset**
- Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/45/heart+disease)
- Original records: 303
- Features: 13
- Target: Five classes (0–4)
- Used for classification and clustering.

**2. Diabetes Dataset**
- Source: Scikit-learn built-in dataset
- Records: 442
- Features: 10
- Used for regression analysis.

## Machine Learning Techniques

### Classification
The following algorithms were implemented using the Heart Disease dataset:

- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes
- Decision Tree
- Random Forest
- Logistic Regression

### Clustering
- K-Means clustering
- Elbow method and Silhouette Score for cluster evaluation

### Regression
- Linear Regression using the Diabetes dataset

## Methodology

The project includes:

- Data loading and initial inspection
- Missing-value identification and handling
- Exploratory Data Analysis (EDA)
- Feature scaling where required
- 70:30 train-test split for classification and regression
- Model training and prediction
- Performance evaluation and comparison
- Feature importance analysis
- Data visualization

## Evaluation Metrics

**Classification:** Accuracy, Confusion Matrix, Classification Report, and ROC-AUC.

**Clustering:** Inertia and Silhouette Score.

**Regression:** Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and R² Score.

## Key Observations

- Different classification algorithms were compared on the Heart Disease dataset.
- KNN achieved its highest tested accuracy at K = 7.
- Multiclass ROC-AUC was evaluated using the One-vs-Rest approach.
- K-Means was used to explore patterns in patient records without using the target variable during clustering.
- Linear Regression was used to estimate a continuous target in the Diabetes dataset.

## Limitations

- Six records with missing values were removed from the original Heart Disease dataset.
- The Heart Disease dataset contains an imbalanced distribution across its five target classes.
- Evaluation was based on a single train-test split without cross-validation or external validation.
- The datasets are relatively small, which may limit generalizability.

## Tools and Libraries

Python, Google Colab, Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn.

## How to Run

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Install the required libraries if they are not already available.
3. Run the notebook cells in sequence.

---

**Project Type:** Academic Machine Learning Project  
**Domain:** Biomedical Data Analysis
