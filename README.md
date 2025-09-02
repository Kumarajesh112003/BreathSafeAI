# BREATHSAFEAI

This repository provides a comprehensive workflow for analyzing global air pollution data, predicting Air Quality Index (AQI) values, and classifying health risks using machine learning models. The project is structured for clarity and modularity, making it easy to extend or adapt for similar datasets.

## Features
- **Exploratory Data Analysis (EDA):** Visualize and understand the distribution and relationships in the air pollution dataset.
- **Data Preprocessing:** Clean, encode, and prepare data for modeling.
- **Regression Modeling:** Predict AQI values using models such as Linear Regression, Support Vector Machines, and Random Forest Regressor.
- **Classification Modeling:** Classify health risk categories based on AQI and pollutant levels using Logistic Regression, SVM, and Random Forest.
- **Model Comparison:** Evaluate and compare the performance of different models for both regression and classification tasks.
- **Modular Codebase:** All model training and preprocessing scripts are organized in the `ml_model_comparison/src/` directory for easy reuse.

## Repository Structure

Classification_compare_Models.ipynb               # Classification model comparison notebook
EDA.ipynb                                         # Exploratory Data Analysis notebook
global air pollution dataset.csv                   # Main dataset
Regression.ipynb                                  # Regression model comparison notebook
ml_model_comparison/
    README.md                                      # Module-specific documentation
    requirements.txt                               # Python dependencies
    src/
        data_preprocessing.py                      # Data cleaning and encoding
        model_linear_regression.py                 # Linear Regression model
        model_logistic_regression.py               # Logistic Regression model
        model_random_forest_regressor.py           # Random Forest Regressor
        model_random_forest.py                     # Random Forest Classifier
        model_svm_regressor.py                     # SVM Regressor
        model_svm.py                               # SVM Classifier
        regression_data_preprocessing.py           # Regression-specific preprocessing
```

## Getting Started

1. **Install dependencies:**
   ```bash
   pip install -r ml_model_comparison/requirements.txt
   ```
2. **Run the notebooks:**
   Open the `.ipynb` files in Jupyter or VS Code to explore EDA, regression, and classification workflows.

## Dataset
The dataset (`global air pollution dataset.csv`) contains air quality and pollutant measurements from various countries, including AQI values and health risk categories.

## Notebooks
- **EDA.ipynb:** Data exploration and visualization.
- **Regression.ipynb:** AQI value prediction using regression models.
- **Classification_compare_Models.ipynb:** Health risk classification using multiple classifiers.

## License
This project is for educational and research purposes.

## Authors
- Rajesh Kumar

---
Feel free to contribute or raise issues for improvements!
# Machine Learning Model Comparison

This project implements three different machine learning models to compare their accuracy scores and classification reports on a dataset related to air quality index (AQI) prediction.

## Project Structure

```
ml-model-comparison
├── src
│   ├── data_preprocessing.py        # Functions for loading and preprocessing the dataset
│   ├── model_random_forest.py       # Implementation of the Random Forest model
│   ├── model_svm.py                 # Implementation of the Support Vector Machine model
│   ├── model_logistic_regression.py  # Implementation of the Logistic Regression model
│   ├── evaluate_models.py            # Functions to evaluate the models
│   └── utils.py                      # Utility functions for visualization and formatting
├── requirements.txt                  # List of dependencies
└── README.md                         # Project documentation
```

## Setup Instructions

1. Install the required dependencies:
   ```
   pip install -r requirements.txt
   ```

## Usage

1. **Data Preprocessing**: Use the `load_and_preprocess_data()` function from `data_preprocessing.py` to load and preprocess the dataset.

2. **Model Training**: 
   - For Random Forest, use the `RandomForestModel` class from `model_random_forest.py`.
   - For Support Vector Machine, use the `SVMModel` class from `model_svm.py`.
   - For Logistic Regression, use the `LogisticRegressionModel` class from `model_logistic_regression.py`.

3. **Model Evaluation**: Use the `evaluate_model()` function from `evaluate_models.py` to get accuracy scores and classification reports for each model.

4. **Visualization**: Use the `plot_results(results)` function from `utils.py` to visualize the performance of the models.

## Models Implemented

- **Random Forest**: An ensemble learning method that constructs multiple decision trees and outputs the mode of their predictions.
- **Support Vector Machine (SVM)**: A supervised learning model that finds the hyperplane that best separates the classes in the feature space.
- **Logistic Regression**: A statistical model that uses a logistic function to model a binary dependent variable.

## License

This project is licensed under the MIT License.