# Data Preprocessing for House Prices Dataset

This project demonstrates a complete data preprocessing workflow for the "House Prices: Advanced Regression Techniques" dataset from Kaggle. The goal is to prepare a clean and processed dataset ready for regression modeling.

## Features

- **Memory Management:** Optimizing data types to reduce memory usage.
- **Handling Missing Values:** Using median for numerical columns and custom categories for categorical columns instead of dropping rows.
- **Exploratory Data Analysis (EDA):** 
  - Correlation heatmaps
  - Scatter plots of GrLivArea vs SalePrice
  - Average SalePrice per Neighborhood
- **Feature Engineering:** 
  - Creating `TotalSF` (Total Square Feet)
  - Label Encoding for ordinal columns (`ExterQual`, `KitchenQual`)
  - One-Hot Encoding for nominal columns (`Neighborhood`, `BldgType`)
- **Target Transformation:** Log-transform of `SalePrice` to reduce skewness.

## Requirements

- Python 3.x  
- pandas  
- numpy  
- matplotlib  
- seaborn  
- scikit-learn  

## How to Run

1. Clone this repository:
   git clone https://github.com/Jomana31/HousePrices.git
