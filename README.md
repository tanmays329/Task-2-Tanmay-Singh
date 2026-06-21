# Task 2: Fraud Detection Pipeline

This repository contains Project 2 of the DecodeLabs Data Science Internship assignment.

## Overview

Project 2 builds and evaluates a fraud detection model using a synthetic imbalanced dataset.

### Key features
- Custom SMOTE implementation for class imbalance handling
- Logistic Regression and Random Forest classifiers
- Hyperparameter tuning with GridSearchCV
- Model evaluation using precision, recall, ROC-AUC, and classification reports
- Pipeline integration with scaling and resampling

## Files
- Project_2_Fraud_Detection.ipynb — Jupyter notebook for the fraud detection project
- equirements.txt — Python dependencies required to run the notebook
- .gitignore — Git ignore rules for local files

## Installation

`ash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
`

## Usage

`ash
.venv\Scripts\activate
jupyter notebook Project_2_Fraud_Detection.ipynb
`
"@; Set-Content -Path .\requirements.txt -Value @"
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
