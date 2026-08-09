# Week 2 – Data Handling & Analysis

## Project Overview

This project is part of my Week 2 internship task on **Data Handling & Analysis**.  
The project demonstrates how Python can be used to load, inspect, clean, analyze, and visualize a dataset.

For this project, I used the **Tips dataset** instead of the commonly used Titanic dataset. The dataset contains restaurant billing and tipping information.

## Dataset

The Tips dataset contains information about restaurant customers and their bills.

### Main columns

- `total_bill` – total bill amount
- `tip` – tip amount
- `sex` – gender of the customer
- `smoker` – whether the customer was a smoker
- `day` – day of the restaurant visit
- `time` – Lunch or Dinner
- `size` – number of people in the dining group

The dataset is loaded directly using Seaborn, so no external CSV file is required.

## Tools and Libraries Used

The project uses the following Python libraries:

- **NumPy** – numerical operations, arrays, and vectorized calculations
- **Pandas** – data loading, inspection, cleaning, filtering, grouping, and analysis
- **Matplotlib** – creating visualizations
- **Seaborn** – statistical visualizations and EDA

## Project Objectives

The main objectives of this project are:

1. Load a dataset using Python.
2. Understand the structure and contents of the dataset.
3. Check for missing values and duplicate records.
4. Perform basic data cleaning.
5. Use NumPy arrays and vectorized operations.
6. Use Pandas for filtering and grouping.
7. Perform Exploratory Data Analysis (EDA).
8. Create different charts and graphs.
9. Identify useful patterns and relationships.
10. Summarize the findings in a final conclusion.

## Data Handling and Cleaning

The dataset is first inspected using:

- `head()`
- `shape`
- `columns`
- `info()`
- `describe()`

The dataset is also checked for:

- Missing values
- Duplicate rows

Duplicate records are removed using Pandas when necessary.

## NumPy Analysis

NumPy is used to convert the `total_bill` column into a NumPy array.

A vectorized operation is then performed to calculate the bill after adding a hypothetical 10% service charge.

This demonstrates that mathematical operations can be performed efficiently on an entire array.

## Pandas Analysis

Pandas is used for several data analysis tasks, including:

### Creating a New Column

A `tip_percentage` column is created to calculate the percentage of the total bill given as a tip.

### Filtering

The project filters records such as:

- Bills greater than $30
- Tips greater than $5

### Grouping

The data is grouped to compare:

- Average bill and tip by day
- Average bill and tip by gender
- Average bill and tip by time
- Number of observations by day

## Exploratory Data Analysis (EDA)

Several visualizations are created using Matplotlib and Seaborn.

### 1. Histogram

**Distribution of Total Bill**

Shows how total bill amounts are distributed.

### 2. Boxplot

**Total Bill Distribution by Day**

Compares the distribution and variation of bills across different days.

### 3. Scatter Plot

**Relationship Between Total Bill and Tip**

Shows the relationship between the total bill and the tip amount.

### 4. Bar Chart

**Average Tip by Day**

Compares the average tip amount for different days.

### 5. Count Plot

**Number of Customers by Day**

Shows how many observations are recorded for each day.

### 6. Correlation Heatmap

Shows correlations between numerical variables and helps identify relationships between variables.

### 7. Pairplot

Provides an overview of relationships between numerical variables.

## Key Findings

The EDA provides several useful observations:

- The dataset contains restaurant billing and tipping information.
- The data was checked for missing values and duplicate records.
- NumPy was used for arrays and vectorized calculations.
- Pandas was used for filtering, grouping, and creating new columns.
- Total bill and tip generally have a positive relationship.
- Average bills and tips vary across different days and times.
- Visualizations make patterns and relationships easier to understand.
- The correlation analysis helps identify relationships between numerical variables.

## Conclusion

This project demonstrates the basic process of **Data Handling, Data Analysis, and Exploratory Data Analysis using Python**.

The Tips dataset was loaded directly through Seaborn and analyzed using NumPy and Pandas. Data cleaning and inspection were performed before applying filtering, grouping, and numerical calculations.

Matplotlib and Seaborn were then used to create different visualizations, including histograms, boxplots, scatter plots, bar charts, count plots, heatmaps, and pairplots.

Overall, this project helped demonstrate how Python libraries can be used to transform raw data into meaningful information and visual insights.

## How to Run the Project

1. Open the Google Colab notebook.
2. Run the cells from top to bottom.
3. The Tips dataset will be loaded automatically through Seaborn.
4. Run the analysis and visualization cells.
5. Review the charts and written insights.

## Files

- `Week2_Data_Handling_Analysis.ipynb` – Google Colab/Jupyter Notebook containing the complete analysis.
- `README.md` – Project documentation and explanation.

## Author

**Week 2 Internship Project – Data Handling & Analysis**
