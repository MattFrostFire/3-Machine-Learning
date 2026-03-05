# 3-Machine-Learning
Machine Learning Assignment
# Assignment 5: Breast Cancer Classification (INFO-B 211)

## Purpose
The purpose of this assignment is to utilize the Scikit Learn module to perform machine learning classification on a real-world breast cancer dataset. This project builds and evaluates three models to demonstrate how machine learning facilitates early cancer detection, a key factor in reducing mortality rates.

## Class Design and Implementation
This project uses an object-oriented approach with the `BreastCancerClassifier` class to handle the end-to-end machine learning pipeline.

### Class Attributes 
* **`self.data`**: The built-in Scikit Learn breast cancer dataset.
* **`self.X` / `self.y`**: The feature matrices and target labels used for training.
* **`self.models`**: A dictionary containing Logistic Regression, Random Forest, and SVM instances.
* **`self.X_train` / `self.X_test`**: Data split following the standard division process (80/20).

### Class Methods 
* **`prepare_data`**: Splits the data and applies `StandardScaler` to ensure the SVM and Logistic Regression models converge correctly.
* **`train_and_evaluate`**: Trains all three models and generates classification metrics (precision, recall, and f1-score).
* **`optimize_random_forest`**: Utilizes `GridSearchCV` to find optimal hyperparameters for the Random Forest model.

### Implementation Results
* **Best Model**: Support Vector Machine (SVM)
* **Accuracy**: 98.25%
* **Key Benefit**: Perfect precision for identifying malignant cases (Class 0), ensuring high diagnostic reliability.

## Limitations 
* The model relies on a static dataset; in a clinical setting, real-time data streaming would be necessary.
* While SVM performed best here, its performance is highly dependent on proper feature scaling.

## Generative AI Disclosure
All use of generative AI (Gemini) for code troubleshooting and documentation drafting is documented in the chat log link included in this repository here: https://gemini.google.com/share/82f02a350434
