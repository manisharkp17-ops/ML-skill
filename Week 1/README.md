# Week 1 – Sample Superstore Sales Prediction using Linear Regression

## 📌 Project Overview

This project focuses on analyzing the Sample Superstore dataset and predicting sales using Machine Learning. Python libraries such as NumPy, Pandas, Matplotlib, and Scikit-learn are used to process the data and build a Linear Regression model.

## 🎯 Objectives

- Import and explore the Sample Superstore dataset.
- Understand dataset rows, columns, and data types.
- Perform basic data cleaning.
- Convert columns into numerical values.
- Select input features and target variables.
- Split the dataset into training and testing data.
- Build a Linear Regression model.
- Predict sales and evaluate model performance.

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## 📂 Dataset Description

The Sample Superstore dataset contains sales information about customers, products, orders, and profits.

Important columns include:

- Order ID
- Customer Name
- Segment
- City
- Region
- Category
- Sub-Category
- Sales
- Quantity
- Discount
- Profit

## ⚙️ Project Workflow

### 1. Import Libraries
Imported the required Python libraries for data analysis and machine learning.

### 2. Load Dataset
Loaded the Sample Superstore CSV file using Pandas.

### 3. Data Exploration
Used the following functions:
- `head()` – Displays the first five rows.
- `tail()` – Displays the last five rows.
- `describe()` – Displays statistical information.
- `info()` – Displays column details and data types.
- `shape` – Displays the number of rows and columns.

### 4. Data Cleaning
- Converted Quantity, Discount, and Sales into numerical values.
- Removed missing values from selected columns.

### 5. Feature Selection
- Input Features (X): Quantity and Discount.
- Target Variable (y): Sales.

### 6. Train-Test Split
Split the dataset into:
- 80% Training Data
- 20% Testing Data

### 7. Model Building
Created and trained a Linear Regression model using Scikit-learn.

### 8. Sales Prediction
Used the trained model to predict sales values.

### 9. Model Evaluation
Evaluated the model using:
- Mean Absolute Error (MAE)
- R² Score

## 📊 Results

- Total Records: 9,994
- Total Original Columns: 21
- Training Records: 7,995
- Testing Records: 1,999
- Mean Absolute Error (MAE): 274.98
- R² Score: 0.0363

## 📌 Conclusion

This project helped in understanding the basic concepts of Data Analysis and Machine Learning. The Sample Superstore dataset was explored, cleaned, and used to build a Linear Regression model for sales prediction. Model performance was evaluated using MAE and R² Score.

## 👩‍💻 Author

**Manisha**


