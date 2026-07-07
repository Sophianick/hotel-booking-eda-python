# Hotel Booking Exploratory Data Analysis

## Project Overview

This project explores the Hotel Booking Dataset using Python and Jupyter Notebook. The aim was to clean the dataset, perform exploratory data analysis (EDA), visualize trends, and generate business insights from hotel booking records.

## Dataset Information

- Dataset: Hotel Booking Dataset
- Source: Kaggle
- Rows (Original): 119,390
- Columns: 32

## Tools Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Data Cleaning

The following preprocessing steps were performed:

- Checked data structure and data types using `df.info()`
- Identified missing values using `df.isnull().sum()`
- Converted `reservation_status_date` to datetime format
- Filled missing values in Country, Agent, and Children
- Removed the Company column due to excessive missing values
- Removed 32,001 duplicate records

After cleaning, the dataset contained **87,396 rows**.

## Exploratory Data Analysis

The following visualizations were created:

1. Hotel Type Distribution
2. Booking Cancellation Distribution
3. Lead Time Distribution
4. Average Daily Rate (ADR) Boxplot
5. Hotel Type vs Booking Cancellation
6. Monthly Booking Trend

## Key Insights

- City Hotels recorded the highest number of bookings.
- Resort Hotels accounted for a significant portion of bookings but fewer than City Hotels.
- A considerable number of bookings were cancelled.
- Most customers booked shortly before their arrival date.
- ADR contained several outliers.
- City Hotels experienced more cancellations.
- August and July recorded the highest booking volumes.

## Conclusion

The analysis highlights booking behaviour, cancellation patterns, and seasonal demand, providing useful insights that can support pricing decisions, operational planning, and customer management.
