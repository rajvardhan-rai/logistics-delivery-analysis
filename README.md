# logistics-delivery-analysis

Analysis of delivery delays and freight costs in Brazilian e-commerce using the [Olist dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) loaded into MySQL and queried with SQL, Pandas, Matplotlib, and Seaborn.

## Key Findings

- 91.9% of delivered orders (88,644 out of 96,470) arrived on time, leaving 7,826 late orders (8.1%).
- Alagoas (`AL`) had the highest late-delivery rate at 23.93% (nearly 3x the national average), followed by Maranhão (`MA`) at 19.67%.
- Northern and northeastern states such as `RR`, `MA`, and `RO` face both higher late-delivery rates and higher freight costs relative to order price (up to 28%).
- Shipping costs vary widely by region, with customers in remote/northern states paying proportionally more than those in southern states.

## Charts

### Overall Delivery Performance
![Overall Delivery Performance](Visuals/overall_performance_pie.png)

### Late Delivery Percentage by State (Top 15)
![Late Delivery Percentage by State (Top 15)](Visuals/late_delivery_by_state.png)

### Late Delivery Rate vs Freight Cost Burden by State
![Late Delivery Rate vs Freight Cost Burden by State](Visuals/late_vs_freight_combined.png)

## Data Source

- [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## How to Run

1. Download the Olist CSV files and put them in a local `data/` folder (or set `DATA_DIR` to the folder path).
2. Start MySQL and create the `olist_logistics` database.
3. Set your database password as an environment variable:
   ```powershell
   $env:DB_PASSWORD = "your_mysql_password"
   # Optional: DB_USER, DB_HOST, DB_PORT, DB_NAME, DATA_DIR
   ```
   ```bash
   export DB_PASSWORD="your_mysql_password"
   ```
4. Open and run `Logistic_analysis.ipynb`.
