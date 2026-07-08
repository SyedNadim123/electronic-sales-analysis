# Electronic Sales Analysis (September 2023 – September 2024)

An end-to-end exploratory data analysis of one year of electronic product sales, covering data quality checks, cleaning, revenue analysis, cancellation patterns, loyalty programme impact, add-on performance, ratings, and customer segmentation by age and gender.

The analysis was carried out in a Jupyter Notebook using Python, pandas, NumPy, matplotlib, and seaborn.

## Repository Contents

| File | Description |
|------|-------------|
| `Datacove Internship.ipynb` | Main analysis notebook with all code, tables, and visualisations |
| `Electronic_sales_Sep2023-Sep2024.csv` | Source dataset containing 20,000 transaction records |
| `README.md` | Project documentation |
| `.gitignore` | Files and folders excluded from version control |

## Dataset Overview

The dataset contains 20,000 transactions across the following fields:

- Customer information: Customer ID, Age, Gender, Loyalty Member
- Product information: Product Type, SKU, Unit Price, Quantity, Total Price
- Order information: Order Status, Payment Method, Shipping Type, Purchase Date
- Add-on information: Add-ons Purchased, Add-on Total
- Customer feedback: Rating

## Analysis Workflow

The notebook is organised into nineteen sequential steps.

### Step 1 – Import Libraries
Loaded pandas, NumPy, matplotlib, and seaborn. Configured display settings for readable output including formatted numeric display and consistent chart styling.

### Step 2 – Load the Data
Imported the CSV file into a pandas DataFrame and confirmed row and column counts.

### Step 3 – Understand the Columns
Reviewed column names and data types to identify which fields would require conversion during cleaning.

### Step 4 – Check for Missing Values
Calculated missing value counts and percentages for every column to identify data quality issues.

### Step 5 – Check for Duplicates
Verified that no duplicate rows existed in the dataset.

### Step 6 – Check Unique Values in Key Columns
Inspected the distinct categories in Gender, Loyalty Member, Product Type, Order Status, Payment Method, and Shipping Type to detect inconsistencies.

### Step 7 – Sanity Check on Numeric Columns
Generated summary statistics for Age, Rating, Unit Price, Quantity, Total Price, and Add-on Total. Verified whether Total Price equals Unit Price multiplied by Quantity, and confirmed that Add-on Total is not included in Total Price. This informed the creation of a corrected revenue field later.

### Step 8 – Data Cleaning
Applied four cleaning actions:
1. Standardised the Payment Method category by replacing Paypal with PayPal
2. Filled missing Add-ons Purchased entries with None
3. Converted Purchase Date from string to datetime format
4. Created an Order Revenue column defined as Total Price plus Add-on Total to reflect true order value

### Step 9 – Revenue Overview
Filtered the dataset to completed orders only and produced a headline revenue summary including total orders, unique customers, product revenue, add-on revenue, true total revenue, average order value, and the contribution of add-ons to total revenue.

### Step 10 – Revenue by Product Type
Aggregated total revenue by product category, calculated each category's revenue share, and visualised the breakdown using a bar chart.

### Step 11 – Monthly Revenue Trend
Resampled completed orders by month using the Purchase Date field and plotted the twelve-month revenue trend to identify seasonality and growth patterns.

### Step 12 – Cancellation Analysis
Calculated the overall cancellation rate and lost order value, then broke cancellation rates down by Product Type and Payment Method to identify where cancellations were concentrated.

### Step 13 – Cancellation Chart
Produced a side-by-side visualisation of cancellation rates across product categories, payment methods, and shipping options.

### Step 14 – Loyalty Member Analysis
Compared loyalty members against non-members on total orders, unique customers, total revenue, average order value, and average quantity per order. Also calculated the average number of orders per customer in each group to assess repeat purchase behaviour.

### Step 15 – Add-on Analysis
Measured the add-on attach rate by product category, the total add-on revenue generated per category, and the average add-on value per order to identify which products drove the most add-on income.

### Step 16 – Ratings Analysis
Analysed customer ratings by order status and by product type, and reviewed the overall rating distribution to gauge customer satisfaction.

### Step 17 – Age Group Analysis
Grouped customers into six age brackets from 18-25 through to 66-80 and compared each group on total orders, unique customers, total revenue, and average order value.

### Step 18 – Gender Analysis
Compared revenue, order volume, average order value, and average quantity between male and female customers.

### Step 19 – Repeat vs One-Time Customers
Counted orders per customer and split the customer base into one-time and repeat buyers. Reported the share of each group and the maximum number of orders placed by a single customer.

## Tools and Libraries

- Python 3
- pandas for data manipulation
- NumPy for numerical operations
- matplotlib for charting
- seaborn for statistical visualisation
- Jupyter Notebook as the development environment

## How to Run

1. Clone the repository:
   ```
   git clone https://github.com/SyedNadim123/electronic-sales-analysis.git
   ```
2. Install the required libraries:
   ```
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Open the notebook:
   ```
   jupyter notebook "Datacove Internship.ipynb"
   ```
4. Update the file path in Step 2 to point to your local copy of the CSV, then run all cells in order.

## Author

Syed Nadimul Haque  
