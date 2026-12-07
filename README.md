# Simple Linear Regression Using Python

## Project Overview

This project demonstrates the implementation of Simple Linear Regression (SLR) using Python and Machine Learning techniques. The Sample Superstore dataset is used to analyze the relationship between Quantity and Sales.

The main objective is to explore the dataset, identify independent and dependent variables, perform descriptive statistical analysis, and split the data into training and testing sets.

## Dataset Description

- **Dataset Name:** Sample - Superstore.csv
- **Total Rows:** 9,994
- **Total Columns:** 21
- **File Format:** CSV
- **Data Source:** Sample Superstore Dataset

The dataset contains information about orders, customers, products, sales, quantity, discounts, and profit.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- Scikit-learn
- Machine Learning

## Project Implementation

### 1. Importing Libraries
Imported the Pandas library for data manipulation and analysis.

### 2. Dataset Loading
Loaded the Sample Superstore CSV dataset using Pandas.

### 3. Descriptive Statistics
Used `df.describe()` to calculate statistical values such as mean, standard deviation, minimum, and maximum.

### 4. Dataset Shape
Used `df.shape` to identify the number of rows and columns.

### 5. Data Types
Used `df.dtypes` to identify the data types of different columns.

### 6. Sales Column
Displayed the first five values of the Sales column.

### 7. Dataset Information
Used `df.info()` to understand the dataset structure and column information.

### 8. Missing Value Analysis
Used `df.isnull().sum()` to check for missing values.

**Result:** No missing values were found in the dataset.

### 9. Independent and Dependent Variables

- **Independent Variable (X):** Quantity
- **Dependent Variable (Y):** Sales

Quantity is used to analyze its relationship with Sales.

### 10. Train-Test Split

Used Scikit-learn's `train_test_split()` function to divide the dataset.

- Training Data: 80% (7,995 records)
- Testing Data: 20% (1,999 records)
- Random State: 42

## Conclusion

This project helped to understand the basic steps involved in Simple Linear Regression using Python. The Sample Superstore dataset was successfully loaded and analyzed. Descriptive statistics, data types, missing values, and independent and dependent variables were identified. Finally, the dataset was divided into training and testing sets for further machine learning analysis.
