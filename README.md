# Data Transformation & Data Modeling

## Power BI Assignment 1 – E-Commerce Sales Analysis

### Objective

This project demonstrates data transformation, data cleaning, data aggregation, and data modeling using Microsoft Power BI. The assignment focuses on preparing an e-commerce sales dataset for analysis by applying Power Query transformations and creating relationships between tables.

---

## Dataset

The project uses the following CSV files:

- List of Orders.csv
- Order Details.csv
- Sales Target.csv

---

## Tasks Completed

### Data Import
- Imported all three datasets into Power BI.
- Opened the datasets in Power Query Editor.

### Data Transformation
- Restricted **List of Orders** to the first 500 rows.
- Converted **Order Date** to Date data type.
- Converted **Amount** and **Target** to Fixed Decimal Number.
- Formatted **CustomerName** into Proper Case.
- Merged **City** and **State** into a new **Location** column.
- Created **Profit Margin** using Profit ÷ Amount.
- Created **Profit Status** using Conditional Column.

### Data Merging
- Merged **List of Orders** and **Order Details** using **Order ID**.
- Created the **Orders Data** table.

### Data Cleaning
- Checked for missing values.
- Checked for duplicate records.
- Applied appropriate data validation and cleaning.

### Sorting and Filtering
- Sorted orders by **Order Date** in descending order.
- Filtered records for **Tamil Nadu**.

### Grouping and Aggregation
- Counted records by **Order ID**.
- Calculated Average Profit by **Category**.
- Calculated Total Amount by **Sub-Category**.
- Aggregated Total Target by **Month of Order Date**.

### Data Modeling
- Created a relationship between **List of Orders** and **Order Details** using **Order ID**.
- Created a relationship between **Order Details** and **Sales Target** using **Category**.

---

## Power BI File

```
Data_Transformation_and_Data_Modeling.pbix
```

---

## Software Used

- Microsoft Power BI Desktop
- Power Query Editor

---

## Repository Structure

```
Data-Transformation-and-Data-Modeling/
│
├── Data_Transformation_and_Data_Modeling.pbix
└── README.md

## Conclusion

This project demonstrates the complete workflow of importing, transforming, cleaning, aggregating, and modeling e-commerce sales data using Power BI. The resulting data model is ready for further analysis and reporting.
