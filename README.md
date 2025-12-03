Sales Forecasting Project

A complete data analytics and forecasting project using multi-source restaurant sales data to analyze trends, merge datasets, perform EDA, and predict future sales.

Project Overview

This project analyzes three datasets — items, restaurants, and sales — by merging them into a single dataset to derive insights about restaurant performance, item popularity, and historical sales patterns.

It includes:

Multi-table data merging

Exploratory Data Analysis (EDA)

Time-series trend analysis

Item-level and restaurant-level insights

Forecasting preparations

Predictive modeling (ARIMA/ML based on later cells)

Objectives

Understand key drivers of restaurant sales

Identify top-selling stores and items

Analyze seasonality, trends, and patterns

Build a forecasting-ready dataset

Predict future sales to support business planning

Tech Stack

Python

Pandas

NumPy

Matplotlib / Seaborn

Scikit-learn

Statsmodels / Prophet / ARIMA (depending on model later in notebook)

Project Structure
Sales_Forcasting.ipynb
items.csv
restaurants.csv
sales.csv
README.md
assets/
   └── plots/   (optional)

Detailed Workflow
Data Import & Exploration

Loaded three datasets:

items.csv — item details

restaurants.csv — restaurant metadata

sales.csv — historical sales transactions

Performed initial checks:

Shape, info, missing values

Statistical summaries

Data Merging

Merged the datasets using:

sales.item_id = items.id
sales.store_id = restaurants.store_id


This created one unified dataset containing:

Item name

Restaurant name

Calories

Price

Transaction timestamp

Units sold

Exploratory Data Analysis

Checked data distributions

Visualized restaurant performance

Identified top-selling items

Time-based aggregation (daily/weekly/monthly sales)

Heatmaps for correlations

Feature Engineering

Typical steps done in your notebook:

Extracted date-related features (day, month, week, weekday)

Grouped sales by item/restaurant/date

Removed/handled missing values

Prepared aggregated dataset for forecasting

Sales Forecasting (based on upcoming cells)

Once data is cleaned and aggregated:

Time-series modeling

ARIMA or Prophet-based forecasting

Train/test split

Evaluation metrics (MAPE, RMSE, etc.)

Insights

Certain restaurants contributed significantly higher sales

Some items consistently topped revenue charts

Clear weekly/monthly sales seasonality observed

Time-based trends showed strong demand cycles

How to Run the Notebook
Install dependencies:
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels prophet

Open the notebook:
jupyter notebook Sales_Forcasting.ipynb

Dataset Description
items.csv

Item ID

Item name

Calories

Price

restaurants.csv

Store ID

Store name

Location details

sales.csv

Transaction date

Item ID

Store ID

Units sold

Future Enhancements

Deploy a forecasting dashboard using Streamlit

Add LSTM deep learning model for improved performance

Weekly and holiday-based feature engineering

Build API endpoints for real-time forecasting

Author


Pavan Chinta
GitHub: https://github.com/pavan123chinta
