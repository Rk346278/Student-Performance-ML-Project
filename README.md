 Project Overview
This project implements a complete Machine Learning workflow to predict student academic performance using regression and classification techniques.
The project focuses on comparing multiple ML algorithms and evaluating their performance using appropriate metrics.
 Objectives
Predict students’ total score using Linear Regression
Classify student performance (High/Low) using:
Logistic Regression
K-Nearest Neighbors (KNN)
Naive Bayes
Compare classification model performance
Dataset
The dataset contains the following features:
Weekly self study hours
Attendance percentage
Class participation
Total score
Grade
A binary target variable (grade_binary) was created for classification.
 Machine Learning Workflow
Data loading and preprocessing
Feature engineering
Train-test split
Feature scaling (for Logistic Regression and KNN)
Model training
Model evaluation
Model comparison
 Algorithms Used
Linear Regression
R² Score: 0.66
MSE: ~80.8
Indicates moderate explanatory power using behavioral features.
 Logistic Regression
Accuracy: ~89%
 K-Nearest Neighbors (KNN)
Accuracy: ~87%
 Naive Bayes
Accuracy: ~89%
 Model Comparison
Logistic Regression and Naive Bayes achieved the highest accuracy, suggesting that the dataset is reasonably structured and suitable for linear decision boundaries.
Technologies Used
Python
Pandas
NumPy
Scikit-learn
Jupyter Notebook
