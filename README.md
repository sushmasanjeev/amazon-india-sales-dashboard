# Amazon India Sales Analysis Dashboard | Power BI

## 📌 Project Overview

This project presents an interactive Power BI dashboard designed to analyze Amazon India sales, profitability, product performance, customer payment preferences and order fulfilment operations.

The objective is to transform raw transactional data into meaningful business insights that support data-driven decision-making, identify revenue opportunities and improve operational efficiency.

## 🎯 Project Objectives

- Analyze overall sales, profit, order volume and profitability.
- Identify top-performing products and product categories.
- Evaluate state-wise sales and profit performance.
- Analyze order status, returns and cancellations.
- Identify potential revenue loss associated with unsuccessful orders.
- Compare payment methods and fulfilment channels.
- Provide actionable business recommendations.

## 🛠️ Tools and Technologies

| Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Interactive dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | KPI calculations and business measures |
| Microsoft Excel | Source dataset |
| Data Modelling | Star schema and table relationships |
| Git & GitHub | Version control and project documentation |

## 📂 Dataset Description

The dataset contains 10,000 order records with information about products, sales, profitability, payment methods, order status and shipping locations.

### Dataset Attributes

| Column | Description |
|---|---|
| Order_ID | Unique order identifier |
| Order_Date | Date of the order |
| Category | Product category |
| Product | Product name |
| Quantity | Ordered quantity |
| Unit_Price_INR | Unit price in Indian Rupees |
| Discount_Pct | Discount percentage |
| Total_Sales_INR | Recorded order sales value |
| Profit_INR | Recorded profit |
| Payment_Method | Payment method used |
| Fulfillment | Order fulfilment channel |
| Order_Status | Current order status |
| Ship_State | Shipping destination |

## ⚙️ Project Methodology

### 1. Data Cleaning and Transformation

- Imported the original Excel dataset into Power BI.
- Validated column data types and formatting.
- Checked for missing values, errors and duplicate order identifiers.
- Standardized categorical and textual fields.
- Validated quantity, price, discount and order status values.
- Created derived columns for delivered sales, active sales, unsuccessful order value and delivered quantity.
- Performed sales reconciliation and business rule validation.

### 2. Data Modelling

- Designed a dimensional data model using a central sales fact table.
- Created product, geography and calendar dimensions.
- Established one-to-many relationships.
- Configured chronological month sorting.
- Organized DAX calculations for analytical reporting.

### 3. DAX Calculations

Developed measures for:

- Total Sales
- Total Profit
- Total Orders
- Total Units Sold
- Average Order Value
- Profit Margin
- Delivered Orders
- Shipped Orders
- Returned Orders
- Cancelled Orders
- Delivery Rate
- Return Rate
- Cancellation Rate
- Potential Revenue Loss
- Time-based sales performance

### 4. Dashboard Development

Developed three interactive report pages with consistent formatting, KPI cards, analytical charts, conditional formatting, dropdown slicers and page navigation.

## 📊 Dashboard Preview

### Page 1 — Executive Overview

Provides a high-level summary of overall sales performance, profitability, monthly trends, category sales and order status distribution.

![Executive Overview](screenshots/dashboard.png)

### Page 2 — Sales & Profit Analysis

Provides detailed product, category and regional performance analysis, including top-selling products, profit margins and state-wise business performance.

![Sales and Profit Analysis](screenshots/sales_profit.png)

### Page 3 — Order & Operational Analysis

Analyzes returns, cancellations, potential revenue loss, payment methods and fulfilment performance.

![Order and Operational Analysis](screenshots/order_operations.png)

## 📈 Key Performance Indicators

| Metric | Result |
|---|---:|
| Gross Order Sales | ₹155,789,893.89 |
| Total Recorded Profit | ₹33,167,008.49 |
| Total Orders | 10,000 |
| Units Sold | 20,257 |
| Average Order Value | ₹15,578.99 |
| Profit Margin | 21.29% |
| Delivered Orders | 8,147 |
| Shipped Orders | 868 |
| Returned Orders | 485 |
| Cancelled Orders | 500 |
| Delivery Rate | 81.47% |
| Return Rate | 4.85% |
| Cancellation Rate | 5.00% |
| Potential Revenue Loss | Approximately ₹15.65 million |

## 💡 Key Business Insights

### 1. Revenue Concentration

Electronics & Mobiles contributes approximately 79.6% of total gross order sales and generates approximately ₹26.31 million in recorded profit, making it the dominant product category.

### 2. Product and Category Performance

Laptop Backpack is the highest-selling product, generating approximately ₹27 million in gross order sales. Pantry & Groceries achieves the highest category profit margin of 21.59%, despite having a relatively small sales contribution.

### 3. Regional Performance

Maharashtra leads regional performance with ₹29.55 million in gross order sales, ₹6.30 million in recorded profit and 1,840 orders. Maharashtra, Karnataka and Delhi collectively contribute approximately 49% of total gross order sales.

### 4. Returns and Cancellations

A total of 985 orders were returned or cancelled, representing 9.85% of all orders. These unsuccessful orders account for approximately ₹15.65 million in potential revenue loss. Electronics & Mobiles contributes approximately ₹12.4 million of this amount.

### 5. Payment and Fulfilment Performance

UPI is the leading payment method by gross order sales. Amazon FBA handles 7,054 orders and contributes approximately 69% of total gross order sales. It also records the lowest observed return rate of 4.76%, compared with Seller Flex at 4.93% and Merchant FBM at 5.31%.

## 🚀 Business Recommendations

### 1. Diversify Revenue Sources

Explore targeted promotions, cross-selling and product bundles in categories such as Home & Kitchen and Pantry & Groceries to reduce dependency on Electronics & Mobiles.

### 2. Reduce Unsuccessful Orders

Prioritize investigation into returns and cancellations within Electronics & Mobiles and Apparel & Fashion. Review product descriptions, inventory availability, customer expectations and fulfilment processes to identify potential improvement opportunities.

### 3. Optimize Fulfilment Performance

Investigate the differences in return and cancellation rates across fulfilment channels. Consider product mix, order volume and operational costs before making fulfilment allocation decisions.

## 💰 Potential Business Impact

A hypothetical 20% reduction in returned and cancelled order value could potentially recover approximately ₹3.13 million (₹31.3 lakh) in gross order value, assuming those orders convert fully into successful sales.

This is an illustrative business scenario rather than a revenue forecast or guaranteed financial outcome.

## 🔍 Interactive Dashboard Features

- Three interconnected analytical report pages
- Year, month, category and state slicers
- Dynamic KPI calculations
- Top 10 product analysis
- Interactive visual filtering
- Page navigation
- Conditional formatting
- Contextual chart tooltips
- Regional and operational performance comparisons

## 📁 Repository Structure

```text
Amazon-India-Sales-Analysis/
│
├── data/
│   └── Amazon Sales Data India.xlsx
│
├── dashboard/
│   ├── Amazon_India_Dashboard.pbix
│   └── Amazon_India_Sales_Report.pdf
│
├── screenshots/
│   ├── dashboard.png
│   ├── sales_profit.png
│   └── order_operations.png
│
└── README.md
```

## ▶️ How to Use

1. Clone or download this repository.
2. Open `dashboard/Amazon_India_Dashboard.pbix` using Microsoft Power BI Desktop.
3. If required, update the Excel data source path through Data Source Settings.
4. Refresh the dataset.
5. Use the slicers and navigation buttons to explore the dashboard.

Alternatively, view the exported PDF report:

[View Dashboard PDF](dashboard/Amazon_India_Sales_Report.pdf)

## ⚠️ Project Limitations

- The analysis is limited to the provided dataset.
- Gross order sales include returned and cancelled orders and should not be interpreted as realized revenue.
- Potential revenue loss represents unsuccessful order value rather than verified accounting losses.
- Return and cancellation reasons are not available in the dataset.
- The final year contains partial-year data, which limits direct comparisons with complete previous years.
- Observed relationships do not establish causation.
- The project is intended for educational and portfolio purposes and is not an official Amazon business report.

## 📝 Conclusion

This project demonstrates an end-to-end business intelligence workflow, including data preparation, validation, dimensional modelling, DAX calculations, interactive dashboard development and business insight generation.

The analysis identifies major sales drivers, regional opportunities, profitability patterns and operational improvement areas, demonstrating how Power BI can transform transactional data into actionable business intelligence.

## 👩‍💻 Author

**Sushma S K**

Master of Computer Applications (MCA)

Data Analytics | Business Intelligence | Power BI | SQL | Python
