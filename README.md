# Sales Data Analysis & Feature Engineering

Beginner-level EDA and Feature Engineering internship project.

## Objective
Analyze sales data to understand factors associated with revenue, identify data-quality issues, clean the dataset, create meaningful features, and prepare the data for basic machine learning.

## Dataset
- 1,020 original rows
- 5 original columns
- Target: `revenue`

## Workflow
1. Load and inspect the dataset
2. Check data types and statistics
3. Detect missing values and duplicates
4. Identify invalid numerical values
5. Explore distributions and relationships
6. Analyze correlations
7. Clean the dataset
8. Create `gross_sales` and `discount_amount`
9. Re-check the cleaned data
10. Separate `X` and `y`

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn

## Files
- `Sales_Data_EDA_Feature_Engineering.ipynb` — complete notebook
- `04_sales_data_cleaned.csv` — cleaned and feature-engineered dataset
- `Sales_Data_Project_Report.pdf` — project documentation
- `Sales_Data_Supporting_Material.pdf` — EDA visual evidence

## Target
`revenue`

## Feature Engineering
- `gross_sales = units_sold * price_per_unit`
- `discount_amount = gross_sales * discount_percent / 100`

