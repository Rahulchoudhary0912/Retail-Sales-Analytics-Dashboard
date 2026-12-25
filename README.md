# Retail Sales Analytics Dashboard | Power BI

An interactive Power BI project built with the Superstore retail sales dataset. The dashboard explores business performance, product profitability, customer activity, and geographic sales patterns to support data-driven decisions.

## Project Overview

Retail businesses need to understand which products and regions generate revenue, where profit is being made or lost, and how customers contribute to overall performance. This project uses Power BI to turn transactional sales data into an interactive, multi-page analytics dashboard.

## Dashboard Pages

### 1. Business Overview

A high-level view of overall business performance.

- KPI cards: Total Sales, Total Profit, Total Orders, Total Customers, and Average Order Value.
- Sales Trend Over Time.
- Sales by Category.
- Customers by State using a Shape Map.
- Top 10 Products by Sales.
- Profit Margin Trend.
- Sales by Customer Segment.
- Slicers for Year, Category, Region, and Segment.

### 2. Product Performance

A detailed view of product and category profitability.

- KPI cards: Total Products, Total Sales, Total Profit, and Average Discount.
- Top 10 Products by Profit.
- Sales vs. Profit by Sub-Category.
- Top 10 Loss-Making Products.
- Category Performance matrix.
- Product Performance Details table.

### 3. Customer Insights

A view of customer distribution and customer-level performance.

- KPI cards: Total Customers, Total Orders, Average Order Value, and Repeat Customer Rate.
- Customers by State using a Shape Map.
- Top 10 Customers by Sales.
- Low-Performing States by Sales.
- States with the Fewest Customers.
- Customer and order details for further analysis.

> The exact visuals on each page may be adjusted as the report is refined. Only include a visual in the final portfolio description once it has been built and checked in the PBIX file.

## Dashboard Screenshots

Add screenshots exported from your completed Power BI report to the `images/` folder using the filenames below. The images will then appear directly in this README on GitHub.

### 1. Business Overview

![Business Overview Dashboard](images/business-overview.png)

### 2. Product Performance

![Product Performance Dashboard](images/product-performance.png)

### 3. Customer Insights

![Customer Insights Dashboard](images/customer-insights.png)

> **To add the screenshots:** Create an `images` folder in the repository, save each Power BI page screenshot with the exact filename shown above, and upload the folder to GitHub. Replace the image links if you choose different filenames.

## Dataset

**Superstore Dataset – Kaggle**  
https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

The dataset contains retail order information such as order dates, customer details, geographic fields, product categories, sales, quantity, discount, and profit. Download the CSV from Kaggle and use it as the source file for the report.

## Tools and Technologies

- **Power BI Desktop** – report development and data visualization
- **Power Query** – data cleaning and transformation
- **DAX** – measures and calculated columns
- **Superstore CSV dataset** – source data

## Key DAX Measures

The measures below use a table named `Superstore`. Adjust the table or column names if they differ in your PBIX file.

### Total Sales

```dax
Total Sales =
SUM(Superstore[Sales])
```

### Total Profit

```dax
Total Profit =
SUM(Superstore[Profit])
```

### Total Orders

```dax
Total Orders =
DISTINCTCOUNT(Superstore[Order ID])
```

### Total Customers

```dax
Total Customers =
DISTINCTCOUNT(Superstore[Customer ID])
```

### Total Quantity

```dax
Total Quantity =
SUM(Superstore[Quantity])
```

### Profit Margin

```dax
Profit Margin =
DIVIDE([Total Profit], [Total Sales], 0)
```

Format this measure as a percentage.

### Average Order Value

```dax
Average Order Value =
DIVIDE([Total Sales], [Total Orders], 0)
```

### Total Products

```dax
Total Products =
DISTINCTCOUNT(Superstore[Product ID])
```

### Average Discount

```dax
Average Discount =
AVERAGE(Superstore[Discount])
```

Format this measure as a percentage.

### Repeat Customers

```dax
Repeat Customers =
COUNTROWS(
    FILTER(
        VALUES(Superstore[Customer ID]),
        CALCULATE(
            DISTINCTCOUNT(Superstore[Order ID])
        ) > 1
    )
)
```

### Repeat Customer Rate

```dax
Repeat Customer Rate =
DIVIDE([Repeat Customers], [Total Customers], 0)
```

Format this measure as a percentage. In this project, repeat customer rate means the share of distinct customers with more than one distinct order in the dataset. It is not a cohort-based retention rate.

## Data Preparation

The data preparation workflow in Power Query includes:

1. Import the Superstore CSV into Power BI Desktop.
2. Check column names and data types.
3. Convert `Order Date` and `Ship Date` to Date data types, using the correct locale if date conversion errors occur.
4. Check for blank or invalid values.
5. Confirm numeric data types for `Sales`, `Profit`, `Quantity`, and `Discount`.
6. Apply the transformations and load the cleaned data into the model.

## How to Use the Project

1. Download the Superstore CSV from the dataset link above.
2. Open the `.pbix` report in Power BI Desktop.
3. If prompted, update the source path to the downloaded CSV using **Transform data → Data source settings**.
4. Select **Refresh** to reload the data.
5. Use the report slicers to filter by Year, Category, Region, and Segment.
6. Select chart elements to cross-filter other visuals and explore the results.

## Business Questions Explored

- How do sales and profit change over time?
- Which categories and sub-categories contribute most to sales and profit?
- Which products generate the highest profit, and which generate losses?
- How does discounting relate to product profitability?
- Which states and regions have higher or lower sales and customer counts?
- Which customers contribute the most sales and profit?
- What proportion of customers place more than one order?

## Notes and Limitations

- KPI values depend on the exact dataset file and active report filters; no fixed result values are stated in this README.
- `Average Discount` is the arithmetic average of the row-level discount values. It is not a sales-weighted discount rate.
- `Repeat Customer Rate` is calculated across the available dataset history. It should not be interpreted as a retention rate for a specific period or customer cohort.
- A state's sales performance and its customer count are different measures; use the appropriate measure for each map or ranking.

## Project Files

A suggested repository structure:

```text
Retail-Sales-Analytics/
├── README.md
├── images/
│   ├── business-overview.png
│   ├── product-performance.png
│   └── customer-insights.png
├── data/
│   └── Superstore.csv
└── report/
    └── Retail-Sales-Analytics.pbix
```

Do not commit private, restricted, or oversized source files to a public repository. Follow the dataset provider's terms when redistributing the CSV.

---

**Project:** Retail Sales Analytics Dashboard  
**Platform:** Microsoft Power BI  
**Dataset:** Superstore Retail Sales
