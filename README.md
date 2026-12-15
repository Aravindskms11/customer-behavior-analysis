# 🛍️ Customer Behavior Analysis

### End-to-end retail analytics with Python, MySQL and Power BI

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Data%20Cleaning-150458?logo=pandas&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

An end-to-end data analytics project that cleans a retail customer dataset in **Python**, stores it in **MySQL**, answers business questions with **10 SQL queries**, and presents the findings in an interactive **Power BI dashboard**.

![Customer Behavior Dashboard](1.png)

---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Business Questions](#-business-questions)
3. [Dataset](#-dataset)
4. [Tech Stack](#-tech-stack)
5. [Project Workflow](#-project-workflow)
   [Step 1: Data Preparation in Python](#-step-1-data-preparation-in-python)
   [Step 2: SQL Analysis](#-step-2-sql-analysis)
   [Step 3: Power BI Dashboard](#-step-3-power-bi-dashboard)
6. [Key Insights](#-key-insights)
7. [Business Recommendations](#-business-recommendations)
8. [Repository Structure](#-repository-structure)
9. [How to Run This Project](#-how-to-run-this-project)
10. [Future Improvements](#-future-improvements)
11. [Author](#-author)

---

## 📌 Project Overview

Understanding how different customers buy is central to improving sales and retention. This project analyses a retail dataset of **3,900 transactions** to find out which customer groups generate the most revenue, which products are best rated or most discounted, and how customers divide into new, returning and loyal segments.

The goal is to support data-driven decisions on **products, discounts, shipping and subscriptions**.

## ❓ Business Questions

- Which gender and age group generate the most revenue?
- Do subscribers spend more than non-subscribers?
- Which products have the best average review rating?
- Which products are discounted most often?
- How does average spend differ between Standard and Express shipping?
- How many customers are new, returning or loyal?
- What are the top 3 most-ordered products in each category?
- Are repeat buyers more likely to be subscribers?

## 📂 Dataset

| Detail | Value |
| --- | --- |
| File | `customer_shopping_behavior.csv` |
| Records | 3,900 transactions |
| Raw columns | 18 |
| Missing values | 37 in `Review Rating` (about 0.9%) |
| Age range | 18 to 70 (mean 44.1) |
| Average purchase | $59.76 |
| Previous purchases | 1 to 50 per customer |

> The raw CSV is **not included** in this repository. Place your own copy in the project folder before running the notebook.

### Key columns

| Column | Description |
| --- | --- |
| `customer_id` | Unique identifier of the customer |
| `age`, `gender` | Customer demographics |
| `item_purchased`, `category` | Product bought and its category (Accessories, Clothing, Footwear, Outerwear) |
| `purchase_amount` | Amount spent on the purchase (USD) |
| `review_rating` | Customer rating of the product |
| `subscription_status` | Whether the customer is subscribed (Yes / No) |
| `discount_applied` | Whether a discount was used (Yes / No) |
| `shipping_type` | 2-Day Shipping, Express, Free Shipping, Next Day Air, Standard or Store Pickup |
| `previous_purchases` | Number of earlier purchases by the customer |
| `frequency_of_purchases` | How often the customer buys (Weekly, Monthly, Quarterly and so on) |
| `age_group` | *Derived:* Young Adult, Adult, Middle-aged or Senior |
| `purchase_frequency_days` | *Derived:* purchase frequency converted to days |

## 🧰 Tech Stack

| Tool | Purpose |
| --- | --- |
| **Python (pandas)** | Data profiling, cleaning, missing-value imputation, feature engineering |
| **SQLAlchemy + PyMySQL** | Loading the cleaned DataFrame into MySQL |
| **MySQL** | Data storage and analytical SQL (GROUP BY, subqueries, CTEs, CASE, window functions) |
| **Power BI** | Interactive dashboard with KPI cards, charts and slicers |
| **Jupyter Notebook** | Development environment for the Python steps |

## 🔄 Project Workflow

```
 CSV file  ──►  Python (pandas)  ──►  MySQL  ──►  SQL queries  ──►  Power BI  ──►  Insights
 (raw data)     clean + engineer      store       analyse           visualise      decisions
```

1. Load the raw CSV into a pandas DataFrame and profile it.
2. Fill missing review ratings and tidy the column names.
3. Create the `age_group` and `purchase_frequency_days` features.
4. Write the cleaned table to the `customer_behavior` MySQL database.
5. Run 10 analytical SQL queries.
6. Connect Power BI to the data and build the dashboard.
7. Interpret the results and write business recommendations.

## 🐍 Step 1: Data Preparation in Python

All cleaning and feature engineering is in [`project.ipynb`](project.ipynb).

| Step | What was done and why |
| --- | --- |
| **Missing values** | 37 missing review ratings were filled with the **median rating of the same category**, so each category keeps its own typical rating. |
| **Column names** | Converted to lower case with underscores (for example `Purchase Amount (USD)` became `purchase_amount`) so they can be queried in SQL without quoting. |
| **Age groups** | Age was split into four equal-sized groups with `pd.qcut`: young adult (18 to 31), adult (32 to 44), middle aged (45 to 57), senior (58 to 70). |
| **Purchase frequency** | Text frequencies were mapped to days: Weekly 7; Fortnightly and Bi-Weekly 14; Monthly 30; Quarterly and Every 3 Months 90; Annually 365. |
| **Load to MySQL** | The final DataFrame was written to the `customer` table with `to_sql()`. |

```python
import pandas as pd

df = pd.read_csv("customer_shopping_behavior.csv")

# Fill missing ratings with the category median
df['Review Rating'] = df.groupby('Category')['Review Rating'] \
    .transform(lambda x: x.fillna(x.median()))

# Tidy column names
df.columns = df.columns.str.lower().str.replace(' ', '_')
df = df.rename(columns={'purchase_amount_(usd)': 'purchase_amount'})

# Feature engineering
labels = ['young adult', 'adult', 'middle aged', 'senior']
df['age_group'] = pd.qcut(df['age'], q=4, labels=labels)

frequency_mapping = {'Fortnightly': 14, 'Weekly': 7, 'Monthly': 30,
    'Quarterly': 90, 'Bi-Weekly': 14, 'Annually': 365, 'Every 3 Months': 90}
df['purchase_frequency_days'] = df['frequency_of_purchases'].map(frequency_mapping)
```

## 🗄️ Step 2: SQL Analysis

All 10 queries are in [`queries.sql`](queries.sql).

| # | Query | Technique | Business question |
| --- | --- | --- | --- |
| 1 | Revenue by gender | `GROUP BY`, `SUM` | Which gender generates more revenue? |
| 2 | High-spending customers who used a discount | Subquery | Do discounts still lead to above-average spend? |
| 3 | Top 5 products by average rating | `AVG`, `ORDER BY`, `LIMIT` | Which products are best rated? |
| 4 | Average spend: Standard vs Express shipping | `WHERE IN`, `AVG` | Which shipping option has higher-spending customers? |
| 5 | Subscribers vs non-subscribers | Multiple aggregates | Do subscribers spend more? |
| 6 | Top 5 products by discount rate | `CASE`, conditional `SUM` | Which products rely most on discounts? |
| 7 | Customer segmentation (new / returning / loyal) | CTE + `CASE` | How loyal is the customer base? |
| 8 | Top 3 products in each category | CTE + `ROW_NUMBER()` | What are the best sellers per category? |
| 9 | Repeat buyers and subscription | `WHERE`, `GROUP BY` | Are repeat buyers subscribed? |
| 10 | Revenue by age group | `GROUP BY`, `ORDER BY` | Which age group contributes most revenue? |

**Example: customer segmentation (CTE + CASE)**

```sql
WITH customer_type AS (
  SELECT customer_id, previous_purchases,
    CASE
      WHEN previous_purchases = 1 THEN 'new'
      WHEN previous_purchases BETWEEN 2 AND 10 THEN 'Returning'
      ELSE 'loyal'
    END AS customer_segment
  FROM customer)
SELECT customer_segment, COUNT(*) AS "Number of Customers"
FROM customer_type
GROUP BY customer_segment;
```

**Example: top 3 products per category (window function)**

```sql
WITH item_counts AS (
  SELECT category, item_purchased,
         COUNT(customer_id) AS total_orders,
         ROW_NUMBER() OVER (PARTITION BY category
                            ORDER BY COUNT(customer_id) DESC) AS item_rank
  FROM customer
  GROUP BY category, item_purchased)
SELECT item_rank, category, item_purchased, total_orders
FROM item_counts
WHERE item_rank <= 3;
```

## 📊 Step 3: Power BI Dashboard

The dashboard connects to the `customer` table and lets users filter the whole report instantly.

**Components**

- **KPI cards:** Number of Customers, Average Purchase Amount, Average Review Rating
- **Donut chart:** percentage of customers by subscription status
- **Column charts:** Revenue by Category and Sales by Category
- **Bar charts:** Revenue by Age Group and Sales by Age Group
- **Slicers:** Subscription Status, Gender, Category and Shipping Type

**Values in the captured screenshot**

The screenshot above has these filters applied: **Subscription Status = Yes**, **Gender = Male**, **Category = Accessories**.

| Metric | Value |
| --- | --- |
| Number of Customers | 334 |
| Average Purchase Amount | $58.82 |
| Average Review Rating | 3.79 |
| Revenue (Accessories) | about $20K |
| Sales (Accessories) | about 330 orders |

## 💡 Key Insights

> The age-group findings below come from the filtered dashboard view (Subscribed, Male, Accessories). Clear the slicers in Power BI to check whether they hold across all customers.

- In the filtered view, **Adults** contribute the highest revenue (about $5.2K) and most sales (about 87), followed by Seniors and Middle-aged customers. **Young Adults** are lowest (about $4.6K, about 79 sales).
- Revenue and sales rank the age groups in the same order, so revenue differences come mainly from **the number of purchases**, not higher spend per order.
- The spread between age groups is small, so marketing does not need to depend on a single age segment.
- The average review rating of **3.79 / 5** shows moderate satisfaction and room to improve product quality and experience.
- Across all 3,900 records the average purchase is **$59.76** and the average rating is **3.75** (before imputation), so the filtered segment is close to the overall averages.

## ✅ Business Recommendations

- Target **loyalty and subscription offers** at Adults and Seniors, the highest-revenue groups.
- Use the discount-rate query to review products that are **discounted very often** and protect margins.
- **Promote the top-rated items** from the rating query in campaigns.
- Convert **returning customers into loyal ones** with reward programmes, using the segmentation query to track progress.
- Compare Standard and Express average spend to decide **which shipping options to promote**.
- Treat **Young Adults** as the clearest growth opportunity.

## 🗂️ Repository Structure

```
customer-behavior-analysis/
├── README.md                              # Project documentation
├── project.ipynb                          # Python: cleaning, features, MySQL load
├── queries.sql                            # The 10 analytical SQL queries
├── Customer_Behavior_Report_Combined.docx # Full project report
├── Customer_Behavior_Dashboard.png        # Dashboard screenshot
└── requirements.txt                       # Python dependencies
```

## 🚀 How to Run This Project

### Prerequisites

- Python 3.9 or later
- MySQL Server running locally
- Power BI Desktop (to open or rebuild the dashboard)
- The raw `customer_shopping_behavior.csv` file

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/customer-behavior-analysis.git
cd customer-behavior-analysis
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

`requirements.txt`:

```
pandas
sqlalchemy
pymysql
jupyter
```

### 3. Create the database

```sql
CREATE DATABASE IF NOT EXISTS customer_behavior;
```

Create a MySQL user with access to this database.

### 4. Set your database credentials

Never hard-code passwords in the notebook. Use environment variables instead.

```bash
# macOS / Linux
export DB_USER="your_user"
export DB_PASSWORD="your_password"

# Windows (PowerShell)
$env:DB_USER="your_user"
$env:DB_PASSWORD="your_password"
```

In the notebook, read them like this:

```python
import os
from urllib.parse import quote_plus
from sqlalchemy import create_engine

user = os.environ["DB_USER"]
password = quote_plus(os.environ["DB_PASSWORD"])
engine = create_engine(
    f"mysql+pymysql://{user}:{password}@localhost:3306/customer_behavior")
```

### 5. Run the notebook

1. Put `customer_shopping_behavior.csv` in the project folder.
2. Update the file path in the first cells of `project.ipynb`.
3. Run `jupyter notebook` and execute all cells. The cleaned data is written to the `customer` table.

### 6. Run the SQL queries

Open `queries.sql` in MySQL Workbench (or the command line) and run the queries against the `customer_behavior` database.

### 7. Build the dashboard

Open Power BI Desktop, choose **Get Data → MySQL database**, connect to `customer_behavior`, load the `customer` table, and recreate the visuals described in [Step 3](#-step-3-power-bi-dashboard).

## 🔮 Future Improvements

- Add **trend analysis over time** (monthly and seasonal sales)
- Build **predictive models** for churn and customer lifetime value
- Add **RFM segmentation** (recency, frequency, monetary value)
- Publish the dashboard online and link it here
- Automate the pipeline so new data loads into MySQL on a schedule

## 👤 Author

**Your Name**

- LinkedIn: [your-linkedin-url]([https://www.linkedin.com/in/your-profile](https://www.linkedin.com/in/aravind-s-633881363/))
- GitHub: [@your-username](https://github.com/your-username)

---

⭐ If you found this project useful, please consider giving it a star.
