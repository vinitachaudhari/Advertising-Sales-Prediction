# Advertising Sales Prediction using Linear Regression

## Project Overview
This project analyzes how advertising expenditure on three different channels — TV, Radio, and Newspaper — influences product sales.

The main objective is to identify the best advertising channel and build a Linear Regression model to predict sales based on TV advertising expenditure.

## Problem Statement
A company spends money on three advertising channels: TV, Radio, and Newspaper.

The marketing team wants to:
- Understand how advertising expenditure influences product sales.
- Identify the best advertising channel among the three.
- Build a Linear Regression model to predict sales when 50 units are spent on TV advertising.

## Dataset Information
The dataset contains 200 records and 5 columns.

| Column | Description |
|---|---|
| No | Record number |
| TV | TV advertising expenditure |
| Radio | Radio advertising expenditure |
| Newspaper | Newspaper advertising expenditure |
| Sales | Product sales |

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

### 1. Data Loading
- Imported the required Python libraries.
- Loaded the Advertising dataset using Pandas.

### 2. Exploratory Data Analysis (EDA)
- Checked dataset shape and information.
- Generated statistical summaries.
- Checked unique values.
- Removed the unnecessary `No` column.
- Checked missing values, duplicate records, and negative values.

### 3. Data Visualization
- Used Pair Plot to understand relationships between variables.
- Used a Correlation Heatmap to analyze relationships between advertising channels and sales.

### 4. Key Finding
TV advertising has the highest correlation with Sales among the three advertising channels. Therefore, TV was selected as the input feature for the Linear Regression model.

### 5. Machine Learning Model
- Used Simple Linear Regression.
- Selected TV expenditure as the independent variable (X).
- Selected Sales as the dependent variable (y).
- Split the dataset into 80% training data and 20% testing data.
- Trained the model using Scikit-learn.

### 6. Model Evaluation
The model was evaluated using:

| Metric | Result |
|---|---:|
| R² Score | 0.5646 |
| Mean Squared Error (MSE) | 11.3824 |
| Mean Absolute Error (MAE) | 2.6851 |

### 7. Sales Prediction
The trained model was used to predict sales when TV advertising expenditure is 50 units.

The saved model coefficients give an estimated prediction of approximately **9.24 units of sales**.

## Conclusion
This project helped analyze the relationship between advertising expenditure and product sales.

The analysis identified TV as the advertising channel with the strongest correlation with sales. A Simple Linear Regression model was developed to predict sales using TV advertising expenditure.

This project demonstrates practical knowledge of Data Analysis, Data Visualization, and Machine Learning using Python.

## Project File
- `advertising_.ipynb` – Complete Jupyter Notebook containing data analysis, visualization, model building, evaluation, and prediction.
