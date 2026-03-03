# Tsunami Prediction from Earthquake Data

## Overview

This project aims to predict tsunami occurrence based on global earthquake data (2001-2022).

## Problem Statement

The goal is to build a binary classification model that predicts whether a given earthquake will generate a tsunami based on its seismological characteristics.

## Dataset

The dataset contains global earthquake records from 2001 to 2022, including various seismological attributes such as magnitude, depth, location, and intensity measures.

The binary target variable (tsunami) indicates tsunami occurrence (0/1).

During the analysis, inconsistencies were identified in the original tsunami labels. Therefore, the target variable was reconstructed by cross-referencing each earthquake with the official tsunami database provided by the National Centers for Environmental Information (NCEI).

If an earthquake appeared in the official tsunami database, the tsunami indicator was set to 1; otherwise, it was set to 0. The tsunami database was additionally cleaned to handle missing values.

Kaggle dataset:
https://www.kaggle.com/datasets/ahmeduzaki/global-earthquake-tsunami-risk-assessment-dataset

NCEI tsunami database:
https://www.ncei.noaa.gov/products/natural-hazards/tsunamis-earthquakes-volcanoes/tsunamis

## Methodology
- Exploratory Data Analysis
- Data validation and target variable reconstruction
- Feature correlation analysis
- Class imbalance handling using:
  - SMOTE (Synthetic Minority Over-sampling Technique)
  - Tomek Links (under-sampling / noise cleaning)
  - NearMiss (under-sampling technique)
- Supervised classification models:
  - K-Nearest Neighbors (KNN)
  - Logistic Regression
  - Random Forest

## Technologies
Python, Pandas, NumPy, Seaborn, Matplotlib, Cartopy, Scikit-learn, Imbalanced-learn (SMOTE, Tomek Links, NearMiss)

## How to run
Open the notebook in Google Colab or run locally with required dependencies.
