# Pandas for Data Manipulation and Analysis

Pandas is a powerful Python library for data manipulation and analysis, built on top of NumPy. It provides data structures and operations for working with structured data, making it indispensable for data science tasks.

## Objectives
- Master Pandas data structures: Series and DataFrame.
- Perform data cleaning and preprocessing.
- Conduct exploratory data analysis (EDA).
- Merge, join, and group data efficiently.

## Key Concepts
- Creating and manipulating Series and DataFrames.
- Data indexing, selection, and filtering.
- Handling missing data and data types.
- Grouping and aggregation operations.
- Time series data handling.
- Reading and writing data from various formats (CSV, Excel, SQL).

## Detailed Exercises
Complete the following tasks in the `exercise.py` file to reinforce the key concepts:

1. **Series and DataFrame Creation**: Create a Pandas Series from a list and a dictionary. Create a DataFrame from a dictionary of lists and from a list of dictionaries. Set custom indices for both.  
   *This exercise introduces Pandas' core data structures, essential for handling one-dimensional (Series) and two-dimensional (DataFrame) data in data science.*

2. **Data Selection and Indexing**: Load a sample dataset (or create one) and practice selecting columns, rows by index, and using `.loc` and `.iloc` for advanced indexing. Filter data based on conditions.  
   *This exercise covers data selection techniques, crucial for accessing and manipulating specific parts of datasets efficiently.*

3. **Data Cleaning**: Create a DataFrame with missing values. Use `isnull()`, `dropna()`, and `fillna()` to handle missing data. Convert data types using `astype()` and handle duplicate rows.  
   *This exercise teaches data cleaning methods, a critical step in data preprocessing to ensure data quality and reliability.*

4. **Data Transformation**: Add new columns to a DataFrame using existing columns. Apply functions to columns using `apply()`. Use `map()` for element-wise operations on Series.  
   *This exercise demonstrates data transformation techniques, enabling you to create new features and modify existing data for analysis.*

5. **Grouping and Aggregation**: Group data by one or more columns and perform aggregations like sum, mean, count. Use `groupby()` with multiple functions and reset indices.  
   *This exercise introduces group operations, fundamental for analyzing data by categories and performing summary statistics.*

6. **Merging and Joining**: Create two DataFrames and practice different types of joins (inner, outer, left, right) using `merge()`. Concatenate DataFrames vertically and horizontally.  
   *This exercise covers data combination techniques, essential for integrating multiple datasets in real-world data analysis scenarios.*

7. **Time Series Handling**: Create a time series DataFrame with date indices. Resample data to different frequencies and perform time-based operations like shifting and rolling windows.  
   *This exercise introduces time series manipulation, crucial for analyzing temporal data in finance, economics, and other time-dependent fields.*

8. **Data Input/Output**: Read data from a CSV file (create a sample CSV if needed). Write DataFrames to different formats (CSV, Excel). Handle different separators and encoding.  
   *This exercise teaches data import/export operations, necessary for working with various data sources and formats in data science projects.*

9. **Exploratory Data Analysis**: Load a dataset and perform EDA: check data types, summary statistics, correlations. Create pivot tables and cross-tabulations.  
   *This exercise introduces exploratory data analysis techniques, the first step in understanding dataset characteristics and relationships.*

10. **Real-world Application**: Create a dataset of sales data with dates, products, and amounts. Perform analysis to find top-selling products, monthly trends, and customer segmentation.  
    *This exercise applies Pandas concepts to a practical business scenario, demonstrating end-to-end data analysis workflow.*
