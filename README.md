# Global Superstore Data Analysis

## Project Overview
This project performs data cleaning and exploratory data analysis (EDA) on the Global Superstore dataset using Python and Pandas.  
The goal is to understand sales performance, profit distribution, and customer trends across different regions and product categories.

## Dataset
The dataset used in this project is the Global Superstore dataset, which contains sales records of a global retail company.

### Key Columns
- Order ID
- Order Date
- Ship Date
- Customer Name
- Segment
- City / State / Country
- Category
- Sub-Category
- Product Name
- Sales
- Quantity
- Discount
- Profit
- Shipping Cost

## Tools & Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Data Cleaning Steps
1. Loaded dataset using Pandas
2. Checked dataset structure using `.info()` and `.shape()`
3. Identified missing values using `.isnull().sum()`
4. Dropped the `Postal Code` column due to large number of missing values
5. Removed duplicate rows
6. Converted `Order Date` and `Ship Date` to datetime format
7. Converted categorical columns to category type
8. Exported cleaned dataset to a new CSV file

## Exploratory Data Analysis
EDA was performed to understand:

- Sales distribution
- Profit trends
- Category performance
- Regional sales performance
- Impact of discount on profit

## Key Visualizations
- Sales by Category
- Profit by Region
- Sales Distribution
- Discount vs Profit

## Conclusion
This project demonstrates how Python can be used to clean and analyze retail sales data to extract meaningful business insights
