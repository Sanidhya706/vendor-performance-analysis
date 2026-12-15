# Vendor Performance Analysis – End-to-End Data Analytics Project

An end-to-end data analytics project that evaluates vendor performance, purchasing efficiency, sales performance, profitability, and inventory movement using **Python, SQL, SQLite, Pandas, NumPy, and Power BI**.

The project follows a business-focused analytics workflow: understand the business problem, inspect and combine data from multiple sources, build an aggregated database table, clean and enrich the data, perform exploratory and statistical analysis in Python, build an interactive Power BI dashboard, and communicate findings through a business insights report.

---

## Table of Contents

- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Tools and Technologies](#tools-and-technologies)
- [Data Sources](#data-sources)
- [End-to-End Workflow](#end-to-end-workflow)
- [Database and SQL Processing](#database-and-sql-processing)
- [Data Cleaning and Feature Engineering](#data-cleaning-and-feature-engineering)
- [Exploratory Data Analysis](#exploratory-data-analysis)
- [Business Questions and Analysis](#business-questions-and-analysis)
- [Statistical Analysis](#statistical-analysis)
- [Power BI Dashboard](#power-bi-dashboard)
- [Key Findings](#key-findings)
- [Business Recommendations](#business-recommendations)
- [Project Structure](#project-structure)
- [Installation and Execution](#installation-and-execution)
- [Challenges and Learning](#challenges-and-learning)
- [Limitations and Notes](#limitations-and-notes)
- [Author](#author)

---

## Business Problem

Effective inventory and sales management are important for maintaining profitability in the retail and wholesale industry. Businesses work with multiple vendors, purchase products from them, maintain inventory, and sell those products. However, high sales or high purchase volume alone do not necessarily mean that a vendor is profitable or performing efficiently.

The business needs to understand:

- Which vendors contribute the most to sales, purchases, and gross profit?
- Which vendors or brands are underperforming?
- Which products have high profit margins but low sales and may need promotional or pricing changes?
- How does bulk purchasing affect purchase price and unit cost?
- How efficiently is purchased inventory being sold?
- How much capital is tied up in slow-moving or unsold inventory?
- Is the business becoming too dependent on a small number of vendors?
- Do high-performing and low-performing vendors have meaningfully different profit margins?

The project focuses on reducing the business risks associated with **inefficient pricing, poor inventory turnover, and vendor dependency**.

## Project Objectives

1. Identify underperforming brands with low sales but high profit margins that may benefit from promotional or pricing adjustments.
2. Identify the top vendors and brands contributing to sales and gross profit.
3. Measure each vendor's contribution to total purchasing and understand vendor concentration.
4. Analyze bulk purchasing and the relationship between purchase quantity and unit cost.
5. Evaluate inventory movement using stock turnover and sales-to-purchase measures.
6. Identify vendors with low inventory turnover and products that remain unsold.
7. Compare profitability between high-performing and low-performing vendors.
8. Use confidence intervals and hypothesis testing to assess whether observed profit-margin differences are statistically significant.
9. Present the important KPIs, comparisons, and findings in a Power BI dashboard and a written business report.

---

## Tools and Technologies

| Area                  | Tools / Technologies | Purpose                                                                      |
| --------------------- | -------------------- | ---------------------------------------------------------------------------- |
| Programming           | Python               | Data processing, analysis, and automation                                    |
| Data manipulation     | Pandas, NumPy        | Reading, cleaning, transforming, and analysing data                          |
| Database              | SQLite               | Storing source tables and the final aggregated summary                       |
| SQL integration       | SQLAlchemy, SQLite3  | Connecting Python to SQLite and executing SQL                                |
| Data querying         | SQL                  | Filtering, joins, aggregations, GROUP BY, CTEs, and summary-table creation   |
| Visualization         | Matplotlib, Seaborn  | Distributions, box plots, correlation heatmaps, and business analysis charts |
| Statistics            | SciPy, Statsmodels   | Statistical analysis, t-tests, and related statistical methods               |
| Business intelligence | Power BI             | KPI reporting and interactive dashboard                                      |
| Spreadsheet support   | Excel                | Spreadsheet-based data review / supporting project work                      |

## Data Sources

The project uses multiple related CSV datasets representing different parts of the purchasing, sales, inventory, and vendor process. The source data is loaded into a SQLite database for structured querying.

The datasets discussed in the project include:

- **Purchases:** Purchase transactions and quantities.
- **Sales:** Sales transactions, sales quantities, sales dollars, sales prices, and related sales details.
- **Purchase Prices:** Product / brand purchase prices and actual prices.
- **Vendor Invoices:** Vendor invoice-level information, including purchase-related quantities and dollar values.
- **Beginning Inventory:** Inventory available at the beginning of the analysis period.
- **Ending Inventory:** Inventory remaining at the end of the analysis period.

The analysis period discussed for the project is **2024**. The exact source-data provider, original download URL, and dataset licence should be added here if available from the original dataset. Do not claim ownership of or redistribute source data unless its licence permits it.

---

## End-to-End Workflow

```text
Multiple CSV Datasets
        |
        v
Python Data Ingestion
        |
        v
SQLite Database
        |
        v
SQL Exploration, Filtering, Joins and Aggregations
        |
        v
PurchaseSummary + SalesSummary + FreightSummary
        |
        v
Aggregated vendor_sales_summary Table
        |
        v
Data Cleaning and Feature Engineering
        |
        v
Python EDA and Business Analysis
        |
        v
Statistical Analysis
        |
        v
Power BI Dashboard
        |
        v
Business Insights Report and Recommendations
```

### 1. Data Ingestion

- Read the source CSV files using Python and Pandas.
- Use SQLite / SQLAlchemy to load the data into a SQLite database.
- Keep related business data in separate tables so that it can be explored and queried in a structured way.

### 2. Database Exploration

- Inspect database tables, column names, data types, and sample records.
- Understand the level of detail in each table and identify the fields needed for the business questions.
- Use SQL to explore the relationships between purchases, sales, purchase prices, vendor invoices, and inventory.

### 3. SQL Transformation and Aggregation

- Filter irrelevant or invalid records.
- Use joins, `GROUP BY`, aggregate functions, and Common Table Expressions (CTEs).
- Create separate summaries for purchases, sales, and freight / vendor-invoice information.
- Join the summaries at the required vendor and brand level to create an analysis-ready table.
- Store the final aggregated table in SQLite so expensive transformations do not need to be repeated for every analysis or dashboard refresh.

### 4. Python Analysis

- Read the final summary table from SQLite into a Pandas DataFrame.
- Check data quality and perform further cleaning.
- Create business features such as gross profit, profit margin, stock turnover, and sales-to-purchase ratio.
- Perform EDA, answer business questions, create visualizations, and conduct statistical analysis.

### 5. Reporting

- Build Power BI visuals from the validated analysis and business KPIs.
- Prepare a written report with the methodology, EDA observations, business findings, statistical validation, and recommendations.

---

## Database and SQL Processing

The raw data contains a large number of records, particularly in the sales data. Joining all raw tables directly for every analysis can be slow and can also create duplicated totals if the transaction levels are not handled correctly.

To make the analysis more manageable, the project prepares separate aggregated summaries before combining them.

### Summary Tables

| Summary                  | Main purpose                                                                         |
| ------------------------ | ------------------------------------------------------------------------------------ |
| `PurchaseSummary`      | Summarizes purchase information at the required vendor / brand level                 |
| `SalesSummary`         | Summarizes sales quantities, sales dollars, sales prices, and relevant sales details |
| `FreightSummary`       | Summarizes relevant vendor invoice / freight information                             |
| `vendor_sales_summary` | Combines the required summaries into one analysis-ready table                        |

The final `vendor_sales_summary` table includes vendor and brand information along with relevant purchase, sales, price, quantity, and freight-related measures. The discussed table uses the combination of **vendor number and brand** as its identifying key.

### SQL Techniques Used

- `SELECT` and column selection
- `WHERE` filtering to remove invalid records
- `JOIN` operations to combine related summaries
- `GROUP BY` for vendor- and brand-level aggregation
- Aggregate functions such as `SUM`
- Common Table Expressions (CTEs) to organize complex query stages
- Ordering and filtering aggregated results
- Creating and loading the final summary table in SQLite

### Query Optimization and Reusable Summary

An initial attempt to combine large raw datasets in one query caused performance and database-size / disk-space issues. The workflow was improved by creating smaller aggregated summary tables first and then joining those summaries.

This reduced repeated calculations and made the final result faster to retrieve. The final summary was saved back into SQLite so Python analysis and Power BI reporting could use the prepared data instead of repeatedly executing expensive joins on the original raw tables.

The final summary discussed in the project contained **10,692 vendor-brand records** before the later analysis filters were applied.

---

## Data Cleaning and Feature Engineering

Data cleaning was performed on the aggregated summary before calculating business KPIs.

### Data Quality Checks

- Checked data types and summary statistics.
- Identified missing values in sales-related fields.
- Checked for zero purchase prices and invalid records.
- Identified leading / trailing whitespace in vendor names.
- Checked inconsistent data types, including the `volume` field being stored as text instead of a numeric value.
- Reviewed negative gross profit, zero sales quantities, and invalid or infinite profit-margin values.

### Cleaning Actions

- Excluded records with zero purchase price from the relevant purchase-price aggregation.
- Converted `volume` to a numeric type.
- Filled missing sales quantities and sales-dollar values with zero where the missing values represented products that had been purchased but had no recorded sales in the summary.
- Removed unnecessary whitespace from vendor names.
- Filtered out records with invalid values for the specific profitability analysis.
- Retained meaningful high-value observations and potential premium-brand outliers rather than automatically deleting every statistical outlier.

**Important:** The project used different filtering stages for different purposes. The complete summary was retained for understanding inventory and unsold products, while the profitability / brand analysis used records with positive gross profit, profit margin, and sales quantity. The analysis subset discussed in the notebook contained **8,565 records** after these filters. Do not apply that filtered count to every section of the project.

### Derived Business Features

| Feature                   | Calculation                                                                   | What it tells us                                 |
| ------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------ |
| Gross Profit              | Total Sales Dollars − Total Purchase Dollars                                 | Dollar profit or loss                            |
| Profit Margin (%)         | (Gross Profit ÷ Total Sales Dollars) × 100                                  | Profit as a percentage of sales                  |
| Stock Turnover            | Total Sales Quantity ÷ Total Purchase Quantity                               | Sales quantity compared with purchased quantity  |
| Sales-to-Purchase Ratio   | Total Sales Dollars ÷ Total Purchase Dollars                                 | Sales value generated relative to purchase value |
| Purchase Contribution (%) | Vendor Total Purchase Dollars ÷ Total Purchase Dollars of All Vendors × 100 | Each vendor's share of total purchasing          |

The project also calculated **unsold capital** in Power BI using the purchase quantity, sales quantity, and purchase price. The measure represents the purchase value associated with the quantity not sold:

`Unsold Capital = (Total Purchase Quantity - Total Sales Quantity) × Purchase Price`

Use the actual DAX expression and aggregation logic from the `.pbix` file when documenting the final dashboard measure.

### Understanding Stock Turnover

- A value near **1** means sales quantity is close to purchase quantity for the analysed period.
- A value **below 1** indicates that some of the purchased quantity remains unsold in the period.
- A value **above 1** can occur when sales include stock that was already available before the current period.

Stock turnover should therefore be interpreted with the beginning and ending inventory context, not as a standalone proof of efficiency.

---

## Exploratory Data Analysis

EDA was performed on the prepared `vendor_sales_summary` table using Pandas, Matplotlib, and Seaborn.

### 1. Summary Statistics

- Used descriptive statistics to review count, mean, standard deviation, minimum, maximum, and quartiles.
- Checked negative gross profit values to identify loss-making vendor-brand combinations.
- Identified zero sales quantities, which indicated products purchased but not sold in the analysis period.
- Checked infinite or undefined profit margins caused by division by zero.

### 2. Distribution Analysis

- Created histograms for numerical columns.
- Used box plots to inspect the spread of values and potential outliers.
- Reviewed purchase price, actual price, freight / cost-related values, purchase quantity, sales quantity, sales dollars, profit margin, and stock turnover.
- Observed that some high maximum values were far above the mean, indicating skewed distributions and potential high-value / premium products.

Outliers were not removed automatically. Some extreme values may represent genuine premium brands or bulk transactions, so the business meaning of an observation was considered before filtering it.

### 3. Categorical Analysis

- Used count plots to identify vendors with the most records.
- Reviewed the most frequently occurring product / brand descriptions.
- Examined the top ten vendor and product categories by record count.

### 4. Correlation Analysis

A correlation matrix and heatmap were used to understand relationships between numerical variables.

The discussed observations included:

- Purchase price had a very weak relationship with total sales dollars and gross profit in the analysed data.
- Total purchase quantity and total sales quantity showed a strong positive relationship.
- Profit margin had a negative relationship with sales price in the observed data.
- Stock turnover showed a weak negative relationship with gross profit and profit margin.

Correlation describes association, not causation. These observations should not be interpreted as proof that changing one variable will cause another variable to change.

---

## Business Questions and Analysis

The analysis was organized around business questions rather than creating charts without a business purpose.

### 1. Which Brands Have Low Sales but High Profit Margins?

**Purpose:** Identify brands that may need promotional support, better distribution, or pricing adjustments.

**Approach:**

- Group data by brand / product description.
- Calculate total sales dollars and average profit margin for each brand.
- Use the 15th percentile of total sales dollars as the low-sales threshold.
- Use the 85th percentile of profit margin as the high-margin threshold.
- Identify brands below the low-sales threshold and above the high-margin threshold.
- Visualize the target brands against other brands using a scatter plot.

**Finding discussed:** Approximately **198 brands** met the low-sales / high-margin conditions. These brands may be candidates for targeted promotions or pricing review.

### 2. Which Vendors and Brands Have the Highest Sales?

**Purpose:** Identify the vendors and brands generating the highest sales value.

**Approach:**

- Group by vendor and sum total sales dollars.
- Group by brand / product description and sum total sales dollars.
- Sort in descending order and identify the top ten.
- Use bar charts and readable currency formatting (for example, thousands and millions).

The analysis discussed Jack Daniel's as a leading brand, with sales of approximately **$7.96 million** in the displayed result. Use the final notebook output to verify this value before treating it as a final published metric.

### 3. Which Vendors Contribute the Most to Total Purchases?

**Purpose:** Understand vendor purchasing contribution and dependency on a small number of suppliers.

**Approach:**

- Group total purchase dollars by vendor.
- Divide each vendor's purchase dollars by total purchase dollars across all vendors.
- Multiply by 100 to calculate purchase contribution percentage.
- Sort vendors by contribution and inspect the leading vendors.
- Present vendor contribution using a ranked view and a Power BI donut chart.

The earlier project analysis discussed approximately **65.69% of purchasing contribution from the top ten vendors**. Verify the result against the final dataset and calculation before publishing it as a confirmed figure.

### 4. What Is the Impact of Bulk Purchasing on Unit Cost?

**Purpose:** Understand whether larger purchase quantities are associated with differences in unit purchase cost.

**Approach:**

- Compare purchase quantities and purchase-price information.
- Examine vendor- and brand-level purchasing patterns.
- Use the prepared summary to investigate the relationship between bulk quantities and unit cost.

Interpret this analysis carefully: an observed relationship does not by itself prove that bulk purchasing caused a lower unit cost.

### 5. Which Vendors Have Low Inventory Turnover?

**Purpose:** Identify vendors whose purchased products are not selling as quickly as expected and may be contributing to inventory holding costs.

**Approach:**

- Calculate stock turnover using sales quantity divided by purchase quantity.
- Focus on vendor-brand combinations with stock turnover below 1.
- Aggregate the average stock turnover by vendor.
- Identify the lowest-turnover vendors for closer review.
- Present the lowest-performing vendors in the Power BI report.

### 6. How Much Capital Is Tied Up in Slow-Moving Inventory?

**Purpose:** Estimate the purchase value of inventory that remains unsold.

**Approach:**

- Compare purchase quantity with sales quantity.
- Calculate the unsold quantity.
- Multiply the unsold quantity by the relevant purchase price.
- Use the resulting unsold-capital measure to understand the value tied up in unsold stock.

The earlier analysis discussed approximately **$2.71 million** in slow-moving / unsold inventory. Verify the exact definition, calculation, and final dashboard value before publishing this as a confirmed result.

### 7. Do High-Performing and Low-Performing Vendors Have Different Profit Margins?

**Purpose:** Compare vendor groups rather than relying only on sales volume.

**Approach:**

- Classify high-performing vendors using the upper quartile (75th percentile) of sales dollars.
- Classify low-performing vendors using the lower quartile (25th percentile) of sales dollars.
- Compare their profit-margin distributions.
- Calculate confidence intervals and perform a statistical test to assess the difference.

The analysis discussed an unexpected pattern: low-sales vendors showed higher average profit margins than high-sales vendors. This may reflect differences in product mix, premium pricing, or operating costs and should be investigated further rather than assumed to have one explanation.

---

## Statistical Analysis

Statistical methods were used to add validation to the business comparison.

### Confidence Interval

A **95% confidence interval** was calculated for the profit margins of high-performing and low-performing vendor groups.

The calculation used:

- Group mean
- Standard deviation
- Standard error
- Critical t-value
- Margin of error

The earlier notebook walkthrough reported approximate intervals of:

| Vendor group            | Discussed 95% confidence interval |
| ----------------------- | --------------------------------: |
| High-performing vendors |                    30.74%–31.61% |
| Low-performing vendors  |                    40.48%–42.62% |

These are historical values from the project discussion and should be checked against the final notebook output before publication.

### Hypothesis Testing

A two-sample t-test was used to test whether the mean profit margins of high-performing and low-performing vendors differed.

- **Null hypothesis (H₀):** There is no significant difference in the mean profit margins of high-performing and low-performing vendors.
- **Alternative hypothesis (H₁):** There is a significant difference in the mean profit margins of high-performing and low-performing vendors.

The discussed result showed a low p-value, indicating evidence of a statistically significant difference in the two groups' mean profit margins.

For a final report, include the actual t-statistic, p-value, significance level, and test assumptions from the executed notebook. Do not report a precise statistical result without verifying it.

---

## Power BI Dashboard

The Power BI dashboard presents the most relevant business KPIs and findings in a compact visual report.

### KPI Cards

The dashboard includes five headline measures:

1. **Total Sales:** Sum of total sales dollars.
2. **Total Purchases:** Sum of total purchase dollars.
3. **Gross Profit:** Sum of gross profit.
4. **Profit Margin:** Average profit margin, as configured in the report.
5. **Unsold Capital:** Estimated purchase value of the unsold quantity.

### Main Visualizations

| Dashboard visual                              | Business purpose                                                             |
| --------------------------------------------- | ---------------------------------------------------------------------------- |
| KPI cards                                     | Show total sales, purchases, gross profit, profit margin, and unsold capital |
| Purchase contribution donut chart             | Show the share of total purchases contributed by vendors                     |
| Top vendors by sales bar chart                | Compare the leading vendors by sales dollars                                 |
| Top brands by sales bar chart                 | Compare the leading brands by sales dollars                                  |
| Low-performing vendors funnel / ranked visual | Highlight vendors with the lowest average stock turnover                     |
| Low-sales, high-margin brand scatter chart    | Identify brands that may need promotional or pricing action                  |

### Dashboard Data Preparation

- Load the prepared `vendor_sales_summary` data into Power BI.
- Apply the relevant analysis filters, including positive sales quantity, gross profit, and profit margin for the profitability-focused visuals.
- Create supporting summary tables for purchase contribution, low-turnover vendors, and brand performance.
- Use DAX for calculated measures / columns such as unsold capital and other dashboard calculations.
- Format currency and percentage values for readability.

The report used a blue-and-green visual theme. The Power BI file is part of the project's GitHub portfolio materials. A Power BI Service workspace publication was not confirmed in the project discussions.

---

## Key Findings

The following findings were discussed during the project. They are useful portfolio highlights, but the numerical values should be rechecked against the final notebook, report, and `.pbix` file before being presented as verified results.

- Approximately **198 brands** had low sales performance but high profit margins, making them potential candidates for targeted promotions, pricing review, or improved distribution.
- The top ten vendors were discussed as contributing approximately **65.69%** of total purchasing, indicating potential vendor-concentration risk.
- Approximately **$2.71 million** was discussed as capital tied up in slow-moving / unsold inventory.
- The analysis found that low-performing vendors by sales could have higher profit margins than high-performing vendors. The confidence-interval and t-test analysis was used to investigate this difference.
- The correlation analysis showed that stock turnover did not necessarily translate into higher profitability.
- Purchase price alone did not show a strong relationship with sales dollars or gross profit in the analysed dataset.

---

## Business Recommendations

Based on the analysis, the project proposed the following actions:

1. **Review low-sales, high-margin brands:** Use targeted promotions, better product visibility, selective price adjustments, and improved distribution to increase sales without unnecessarily sacrificing margins.
2. **Diversify vendor partnerships:** Reduce excessive dependence on a small number of suppliers and manage supply risk.
3. **Use bulk-purchasing opportunities carefully:** Negotiate competitive unit costs while considering storage costs, demand, and inventory holding risk.
4. **Optimize slow-moving inventory:** Review purchasing quantities, introduce clearance strategies where appropriate, and improve inventory planning to reduce capital tied up in unsold stock.
5. **Improve low-performing vendor sales:** Work with vendors on marketing, competitive pricing, and distribution improvements.
6. **Monitor profitability as well as sales:** Evaluate vendors using sales, purchase contribution, gross profit, profit margin, and inventory turnover together.

Recommendations should be tied to the final verified metrics and business context.

---

## Project Structure

The following is a suggested documentation structure based on the files and workflow discussed. Update it to match the exact folders and filenames in the current GitHub repository.

```text
Vendor-Performance-Analysis/
│
├── data/
│   ├── purchases.csv
│   ├── sales.csv
│   ├── purchase_prices.csv
│   ├── vendor_invoice.csv
│   ├── begin_inventory.csv
│   └── end_inventory.csv
│
├── notebooks/
│   └── Vendor Performance Analysis.ipynb
│
├── src/
│   ├── ingestion_db.py
│   ├── get_vendor_summary.py
│   └── ...                         # Other project scripts, if present
│
├── Vendors_performance_dashboard.pbix
├── requirements.txt
└── README.md
```

The project discussions also referenced a local project-data folder named `dataset_for_vendor_project`. Keep the actual repository naming consistent with the GitHub version. Do not include temporary operating-system folders such as `__MACOSX`.

---

## Installation and Execution

The exact repository entry points and dependency versions should be checked before publishing these instructions.

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd Vendor-Performance-Analysis
```

### 2. Create and activate a virtual environment

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

If the repository does not yet contain a complete `requirements.txt`, include the packages actually used in the notebooks and scripts, such as:

```text
pandas
numpy
sqlalchemy
matplotlib
seaborn
scipy
statsmodels
```

SQLite is included with standard Python installations in typical environments; do not add an unrelated package unless the project requires it.

### 4. Run the data preparation workflow

Run the actual ingestion and summary-generation scripts from the repository. The discussed workflow uses an ingestion function and a vendor-summary generation / cleaning script to create and populate `vendor_sales_summary` in the SQLite database.

Update this section with the exact command used in the current repository, for example:

```bash
python src/get_vendor_summary.py
```

Only use this example if that exact file exists and is executable in the repository.

### 5. Run the analysis notebook

Open Jupyter Notebook or JupyterLab and run the Vendor Performance Analysis notebook after the database and summary table have been created.

### 6. Open the Power BI report

Open `Vendors_performance_dashboard.pbix` in Power BI Desktop. Ensure the report's data source points to the correct prepared data file or database location.

---

## Challenges and Learning

### Challenges

- Working with multiple related datasets containing different levels of detail.
- Combining large purchase and sales tables without duplicating aggregated values.
- Improving slow SQL joins and aggregations when the initial combined query caused database / disk-space issues.
- Handling SQLite database-locking and connection-management problems.
- Cleaning missing values, zero values, inconsistent data types, and whitespace in categorical fields.
- Interpreting skewed distributions and deciding which outliers were genuine business observations.
- Defining business KPIs correctly and ensuring that dashboard filters matched the analysis.
- Comparing vendor groups using statistical methods rather than relying only on visual differences.

### Skills Practiced

- End-to-end data analytics workflow
- Python data ingestion and processing
- SQL joins, filtering, aggregation, CTEs, and query optimization
- SQLite database management and reusable summary tables
- ETL concepts and Python scripting / logging
- Data cleaning and feature engineering
- Exploratory data analysis and data visualization
- Business KPI development and interpretation
- Statistical confidence intervals and hypothesis testing
- Power BI dashboard development and business reporting
- Translating analysis into practical business recommendations

---

## Limitations and Notes

- The project analyses the supplied dataset and its recorded period; findings should not automatically be generalized to other businesses or time periods.
- Stock turnover and unsold-capital calculations depend on the correct interpretation of beginning inventory, ending inventory, purchases, and sales.
- Correlation does not prove causation.
- A high or low profit margin may be influenced by product mix, pricing, volume, and costs; the analysis alone may not identify the exact cause.
- The numerical findings listed in this README are retained from earlier project discussions and must be reconciled with the final notebook and dashboard before being treated as definitive.
- The Power BI `.pbix` file is a portfolio artifact. Live Power BI Service deployment has not been confirmed.
- The source dataset URL and licence should be documented before redistributing the data.
