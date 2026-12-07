# amazon-india-sales-dashboard
Interactive Power BI dashboard analyzing Amazon India sales, profitability, product performance, order losses and geographic trends.

## Data Cleaning & Preprocessing

The original Amazon India sales dataset contains 10,000 records and 13 attributes. Power Query was used to perform data profiling, type conversion, text standardization, duplicate checks and business-rule validation.

The validation process included checking order identifiers, quantities, unit prices, discount percentages, order dates, order statuses, sales calculations and profit consistency. Recorded sales values were reconciled against quantity, unit price and discount using a rounding tolerance of ₹0.01.

Cancelled and returned orders were retained to support operational analysis. Additional fields were created to distinguish active sales, delivered sales, potential revenue loss, delivered quantities and discount amounts.

The original dataset was preserved without modification. Separate validation queries were maintained for data quality auditing and excluded from the final reporting model to avoid unnecessary data duplication.
