# Heart Disease Risk Prediction using Machine Learning & Deep Learning

## Overview

This project focuses on predicting the **risk level of heart disease** using **Machine Learning and Deep Learning techniques**.  
The system analyzes physiological and environmental health parameters to classify individuals into **High Risk** or **Low Risk** categories.

The goal of this project is to demonstrate how **data-driven healthcare models** can assist in early detection of cardiovascular risk and support preventive healthcare systems.

Two approaches were implemented:

- **Machine Learning Model (Random Forest)**
- **Deep Learning Model (Artificial Neural Network)**

Both models were trained and evaluated to analyze performance and feature importance.

## Dataset

The dataset contains health-related physiological signals and environmental parameters.

### Features

- Temperature  
- Humidity  
- Ambient Sound  
- Heart Rate  
- Body Temperature  
- Skin Conductivity  

### Target Variable

**RiskLevel**

- High Risk  
- Low Risk  

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- TensorFlow / Keras  
- Matplotlib  
- Seaborn  

## Data Preprocessing

The dataset was preprocessed using the following steps:

- Data cleaning  
- Label Encoding  
- Feature Scaling using **StandardScaler**  
- Handling class imbalance using **SMOTE**  
- Train-Test Split  


## Machine Learning Model

### Random Forest Classifier

The Random Forest algorithm was used to identify important features affecting heart disease risk.

#### Model Performance

- **Accuracy:** 86.21%  
- **F1 Score:** 86.40%

The Random Forest model helped identify the most important health indicators influencing heart disease risk.

## Deep Learning Model

### Artificial Neural Network (ANN)

A Deep Learning model was implemented using **TensorFlow / Keras**.

#### Model Architecture

- Input Layer – Health features  
- Hidden Layers – Dense layers  
- Dropout Layer – Prevent overfitting  
- Output Layer – Binary classification  

The ANN model was trained to classify individuals based on their health parameters.

## Data Visualization

Visualization was used to understand feature importance and model performance.

Examples include:

- Feature Importance Graph  
- Confusion Matrix  
- Model Accuracy Evaluation  

## Project Workflow

1. Data Collection  
2. Data Preprocessing  
3. Feature Engineering  
4. Model Training  
5. Model Evaluation  
6. Feature Importance Analysis  
7. Visualization
   
## Applications

This system can be used in:

- Smart Healthcare Monitoring Systems  
- Early Heart Disease Detection  
- IoT-based Health Monitoring Devices  
- Healthcare Data Analytics Platforms  
