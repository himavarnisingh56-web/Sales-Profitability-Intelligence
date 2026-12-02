# Sales & Profitability Intelligence

A Databricks SQL portfolio project using the Sample Superstore dataset to analyze retail sales, profitability, product performance, customer segments, regional performance, and discount patterns.

## Project Overview

The analysis is organized into six sections:

1. **Project Overview** – business context and analytical objectives.
2. **Data Loading & Setup** – loading the Orders, Returns, and People datasets into Databricks.
3. **Data Exploration** – understanding schemas, identifiers, product mix, numerical fields, and date ranges.
4. **Data Quality Checks** – checking missing values, duplicate records, numerical validity, date consistency, and referential integrity.
5. **Sales & Profitability Analysis** – evaluating overall performance, categories and sub-categories, customer segments, regions, sales trends, loss-making products, and discount bands.
6. **Business Insights & Conclusion** – summarizing findings and business implications.

## Tools & Technologies

- Databricks
- SQL
- Jupyter Notebook format (.ipynb)
- Sample Superstore dataset

## Data

The project uses three datasets:

- **Orders** – transaction-level sales, profit, quantity, discount, customer, product, and shipping details.
- **Returns** – returned order information.
- **People** – regional manager information.

## Historical Analysis Cutoff

The Section 5 business analysis uses **December 2, 2026** as its historical cutoff. Orders placed after this date are excluded. Records with future shipping dates are investigated separately in the data quality section; historical orders are not excluded solely because their ship date is in the future.

## Key Analysis Areas

- Overall sales, profit, and profit margin
- Category and sub-category performance
- Customer segment performance
- Regional performance
- Monthly and yearly sales and profit trends
- Loss-making sub-categories
- Discount-band profitability patterns

## Repository Contents

- `Sales_Profitability_Intelligence.ipynb` – Databricks SQL analysis notebook.
- `README.md` – project documentation.

## Note

The notebook contains the SQL queries, validation steps, findings, and business conclusions. The SQL is intended to be run in a Databricks environment with the project datasets loaded.
