# Customer Shopping Behavior Analysis

**An end-to-end retail customer analytics project using Python, SQL, PostgreSQL, and Power BI to explore purchasing patterns, customer segments, product preferences, discounts, subscriptions, and revenue trends.**

This project analyzes a retail shopping-behavior dataset containing **3,900 purchase records and 18 original columns**. It combines Python-based data preparation, PostgreSQL business analysis, and an interactive Power BI dashboard to turn transaction-level data into business insights.

> **Project focus:** Retail Analytics · Customer Behavior Analysis · Exploratory Data Analysis · SQL Business Analysis · Customer Segmentation · Power BI Dashboard

---

## Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Tools and Technologies](#tools-and-technologies)
- [Dataset Overview](#dataset-overview)
- [Project Workflow](#project-workflow)
- [Data Cleaning and Feature Engineering](#data-cleaning-and-feature-engineering)
- [SQL Business Analysis](#sql-business-analysis)
- [Key Findings](#key-findings)
- [Power BI Dashboard](#power-bi-dashboard)
- [Business Recommendations](#business-recommendations)
- [Repository Structure](#repository-structure)
- [How to Run the Project](#how-to-run-the-project)
- [Limitations and Notes](#limitations-and-notes)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## Project Overview

Understanding customer shopping behavior is essential for retail businesses that want to improve revenue, customer satisfaction, marketing effectiveness, and long-term loyalty.

This project explores customer purchase records to understand how demographics, product categories, discounts, shipping preferences, customer reviews, and subscription status relate to shopping patterns.

The analysis follows an end-to-end data analytics workflow:

1. **Python:** Load, inspect, clean, and transform the dataset using pandas.
2. **PostgreSQL:** Store the prepared data and answer business questions with SQL queries.
3. **Power BI:** Present key metrics and trends through an interactive dashboard.
4. **Business Reporting:** Summarize findings and translate them into practical recommendations.

The objective is to demonstrate how data analytics tools can support evidence-based decisions in the retail and e-commerce domain.

## Business Problem

A retail company wants to better understand its customers' shopping behavior to improve sales, customer satisfaction, and long-term loyalty.

Management has observed changes in purchasing patterns across customer demographics, product categories, and shopping preferences. The business is particularly interested in understanding the role of:

- Customer age and gender
- Product categories and item preferences
- Discounts and promotional activity
- Customer reviews and ratings
- Subscription status
- Purchase history and repeat buying
- Shipping preferences
- Seasonal shopping behavior and payment preferences

**Core business question:**

> How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?

## Project Objectives

- Prepare a reliable dataset for analysis by identifying and handling missing values.
- Explore customer demographics and purchasing patterns.
- Compare revenue across gender and age groups.
- Identify highly rated and frequently purchased products.
- Examine discount usage and high-spending discount users.
- Compare average purchase amounts across shipping types.
- Compare subscribers and non-subscribers.
- Segment purchase records based on previous purchase history.
- Build a Power BI dashboard to communicate key metrics and trends.
- Recommend data-driven actions for customer engagement and retail strategy.

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Python | Data preparation, transformation, and exploratory analysis |
| pandas | Data loading, cleaning, aggregation, and feature engineering |
| Jupyter Notebook | Interactive analysis and documentation |
| PostgreSQL | Relational database for structured analysis |
| SQL | Business queries, aggregations, CTEs, CASE statements, and window functions |
| SQLAlchemy | Python-to-PostgreSQL database connection |
| psycopg2 | PostgreSQL database driver |
| Power BI | Interactive dashboard and data visualization |
| Git and GitHub | Version control and project sharing |

## Dataset Overview

The project report describes a dataset with **3,900 rows and 18 columns**. Each record represents a purchase transaction.

### Main data fields

| Data area | Example fields |
|---|---|
| Customer demographics | `customer_id`, `age`, `gender`, `location` |
| Product details | `item_purchased`, `category`, `size`, `color` |
| Purchase information | `purchase_amount`, `season` |
| Customer relationship | `subscription_status`, `previous_purchases` |
| Shopping preferences | `shipping_type`, `payment_method`, `frequency_of_purchases` |
| Promotions | `discount_applied`, `promo_code_used` |
| Customer feedback | `review_rating` |

### Dataset quality

- Total records: **3,900**
- Original columns: **18**
- Missing values identified in `review_rating`: **37**
- The missing review ratings were imputed using the median rating within each product category.

**Data availability note:** The analysis notebook expects the source CSV file named `customer_shopping_behavior (2).csv`. That CSV was not among the files supplied with this project review. Add the dataset to the repository only if you have permission to share it.

## Project Workflow

```text
Raw Shopping Dataset
        |
        v
Python - pandas
  Data inspection
  Missing-value treatment
  Column standardization
  Feature engineering
        |
        v
PostgreSQL
  Load prepared data
  Execute SQL queries
  Extract business insights
        |
        v
Power BI
  KPI cards
  Category analysis
  Subscription analysis
  Age-group revenue
  Item purchase distribution
        |
        v
Business Findings
  Customer engagement
  Loyalty strategy
  Discount optimization
  Product positioning
  Targeted marketing
```

## Data Cleaning and Feature Engineering

The Python notebook (`Customer_Shoping_Behaviour_Analysis.ipynb`) documents the following preparation steps.

### 1. Data loading and inspection

- Loaded the CSV file using pandas.
- Reviewed the first records with `head()`.
- Used `describe(include='all')` for descriptive statistics.
- Checked data types and missing values.

### 2. Missing-value treatment

The notebook identifies missing values in the `Review Rating` field and fills them using the median rating of the corresponding product category.

```python
df['Review Rating'] = (
    df.groupby('Category')['Review Rating']
      .transform(lambda x: x.fillna(x.median()))
)
```

### 3. Column standardization

Column names were converted to lowercase, spaces were replaced with underscores, and `purchase_amount_(usd)` was renamed to `purchase_amount`.

This makes the fields easier to reference in Python and SQL.

### 4. Age-group feature

An `age_group` column was created using pandas `qcut()` with four quantile-based groups:

- Young Adults
- Adult
- Middle-agged
- senior

The labels above follow the supplied notebook and report.

### 5. Purchase-frequency feature

A numeric `purchase_frequency_days` field was created by mapping the purchase-frequency labels to approximate day intervals.

| Purchase frequency | Mapped days |
|---|---:|
| Weekly | 7 |
| Fortnightly | 14 |
| Monthly | 30 |
| Quarterly | 90 |
| Every 3 Months | 90 |
| Annually | 365 |

### 6. Promotion-field consistency check

The notebook compares `discount_applied` and `promo_code_used` and then drops `promo_code_used`.

The notebook's approach treats these fields as redundant after the equality check. This assumption should be revalidated against the complete dataset before using the transformed data in a production workflow.

### 7. PostgreSQL integration

The prepared DataFrame is loaded into a PostgreSQL table named `customer` using pandas and SQLAlchemy.

## SQL Business Analysis

The SQL script (`customer_behavior_sql_queries.sql`) contains **10 business-focused queries**.

| Query | Business question | SQL concepts |
|---:|---|---|
| 1 | What is the total revenue generated by male vs. female customers? | `SUM()`, `GROUP BY` |
| 2 | Which discount users spent at least the average purchase amount? | Subquery, filtering |
| 3 | Which five products have the highest average review ratings? | `AVG()`, `ORDER BY`, `LIMIT` |
| 4 | How do average purchase amounts compare between Standard and Express shipping? | `AVG()`, `WHERE`, `GROUP BY` |
| 5 | How do subscriber and non-subscriber average spend and total revenue compare? | `COUNT()`, `AVG()`, `SUM()` |
| 6 | Which five products have the highest percentage of discounted purchases? | `CASE`, conditional aggregation |
| 7 | How many records fall into New, Returning, and Loyal purchase-history segments? | CTE, `CASE`, `GROUP BY` |
| 8 | What are the top three purchased products in each category? | CTE, `ROW_NUMBER()`, window function |
| 9 | How many records with more than five previous purchases belong to each subscription status? | Filtering, `GROUP BY` |
| 10 | What is the revenue contribution of each age group? | `SUM()`, `GROUP BY`, sorting |

These queries demonstrate practical SQL techniques used in business intelligence and data analyst workflows, including aggregations, subqueries, common table expressions (CTEs), conditional logic, and window functions.

## Key Findings

The following findings are taken from the supplied project report and its SQL result screenshots.

### Revenue by gender

| Gender | Revenue |
|---|---:|
| Female | $75,191 |
| Male | $157,890 |
| **Total** | **$233,081** |

The male group contributes the larger share of the reported revenue in this dataset.

### Subscriber vs. non-subscriber comparison

| Subscription status | Purchase records | Average spend | Total revenue |
|---|---:|---:|---:|
| Yes | 1,053 | $59.49 | $62,645 |
| No | 2,847 | $59.87 | $170,436 |

The reported average spend is similar across the two subscription groups. Non-subscribers account for more purchase records and higher total revenue in this dataset.

### Average purchase amount by shipping type

| Shipping type | Average purchase amount |
|---|---:|
| Standard | $58.46 |
| Express | $60.48 |

Express shipping records have a higher average purchase amount than Standard shipping records in the reported query output.

### Top five products by average review rating

| Product | Average rating |
|---|---:|
| Gloves | 3.86 |
| Sandals | 3.84 |
| Boots | 3.82 |
| Hat | 3.80 |
| Skirt | 3.78 |

### Products with the highest discount rates

| Product | Discount rate |
|---|---:|
| Hat | 50.00% |
| Sneakers | 49.66% |
| Coat | 49.07% |
| Sweater | 48.17% |
| Pants | 47.37% |

### Purchase-history segmentation

| Segment | Records reported |
|---|---:|
| Loyal | 3,116 |
| Returning | 701 |
| New | 83 |

The SQL uses `previous_purchases` to classify each row: `1` as New, `2–10` as Returning, and all other values as Loyal.

### Revenue by age group

| Age group | Total revenue |
|---|---:|
| Young Adult | $62,143 |
| Middle-aged | $59,197 |
| Adult | $55,978 |
| Senior | $55,763 |

Young Adults contribute the highest revenue among the four age groups in the report.

### Top products within categories

The report's SQL output highlights the following leading items:

| Category | Leading products shown |
|---|---|
| Accessories | Jewelry, Sunglasses, Belt |
| Clothing | Blouse, Pants, Shirt |
| Footwear | Sandals, Shoes, Sneakers |
| Outerwear | Jacket, Coat |

The report includes the first two Outerwear results in the displayed table.

## Power BI Dashboard

The supplied dashboard screenshot presents a **Customer Behavior Dashboard** with KPI cards, slicers, and charts.

### Dashboard elements

- **KPI cards:** Number of Customers, Average Purchase Amount, and Average Review Rating.
- **Shipping Type slicer:** Allows filtering by shipping option.
- **Category slicer:** Allows category-based filtering.
- **Subscription status:** Donut chart showing the proportion of Yes and No subscription records.
- **Revenue by Category:** Column chart.
- **Sales by Category:** Column chart.
- **Revenue by Age Group:** Horizontal bar chart.
- **Item Purchased:** Pie chart showing the item distribution.

### Values visible in the supplied screenshot

| Dashboard metric | Displayed value |
|---|---:|
| Number of Customers | 211 |
| Average Purchase Amount | $58.46 |
| Average Review Rating | 3.79 |
| Subscription — Yes | 20.85% |
| Subscription — No | 79.15% |

**Dashboard filter context:** The screenshot visibly has `Accessories` selected in the Category slicer and `Next Day Air` selected in the Shipping Type slicer. Therefore, the displayed KPI and chart values should be interpreted as a filtered dashboard view, not as overall dataset totals.

> Add the dashboard screenshot to your repository, for example at `assets/customer-behavior-dashboard.png`, and update the image path below if you use a different filename.

![Customer Behavior Dashboard](assets/customer-behavior-dashboard.png)

## Business Recommendations

Based on the findings in the supplied report, the following actions can be considered.

### 1. Improve subscription engagement

Promote clear subscriber benefits and test targeted campaigns to understand which offers encourage non-subscribers to join.

### 2. Strengthen customer loyalty

Create reward initiatives for repeat buyers and develop engagement campaigns that encourage customers to make additional purchases.

### 3. Review discount strategy

Review products with high discount rates and assess whether discounts are improving sales enough to justify their cost. Where possible, include profit margin in future analysis.

### 4. Improve product positioning

Feature highly rated and frequently purchased products in relevant product recommendations and marketing campaigns.

### 5. Use targeted marketing

Use age-group revenue patterns to guide campaign planning. Test shipping-related messaging while validating whether the higher Express average is statistically and commercially meaningful.

## Repository Structure

The following is a suggested GitHub structure for organizing the supplied project files. Keep only files that are actually available in your repository and add the remaining project assets when ready.

```text
customer-shopping-behavior-analysis/
│
├── README.md
│
├── notebooks/
│   └── Customer_Shoping_Behaviour_Analysis.ipynb
│
├── sql/
│   └── customer_behavior_sql_queries.sql
│
├── reports/
│   ├── Business Problem Document.pdf
│   └── Customer Shopping Behavior Analysis By Krish.pdf
│
├── assets/
│   └── customer-behavior-dashboard.png
│
├── data/
│   └── customer_shopping_behavior.csv
│
└── powerbi/
    └── customer_behavior_dashboard.pbix
```

The `data/` and `powerbi/` entries are suggested locations; the source CSV and editable Power BI `.pbix` file were not included in the files supplied for this README.

## How to Run the Project

### Prerequisites

Install or prepare:

- Python 3.x
- Jupyter Notebook
- PostgreSQL
- pgAdmin (optional, for database management)
- Power BI Desktop
- Required Python packages

### 1. Clone the repository

```bash
git clone https://github.com/<code-with-krish>/<Customer-Shopping-Behaviour-Analysis>.git
cd <Customer-Shopping-Behaviour-Analysis>
```

Replace the placeholders with your actual GitHub username and repository name.

### 2. Install Python dependencies

```bash
pip install pandas sqlalchemy psycopg2-binary jupyter
```

### 3. Add the source dataset

Place the authorized CSV dataset in the project directory and confirm that its filename matches the path used in the notebook:

```python
df = pd.read_csv("customer_shopping_behavior (2).csv")
```

Update the path if you store the CSV in a `data/` directory.

### 4. Configure PostgreSQL

Create a PostgreSQL database and configure the connection securely. Update the notebook to read credentials from environment variables or another secure configuration method rather than committing passwords to GitHub.

Example connection pattern:

```python
import os
from sqlalchemy import create_engine

username = os.environ["DB_USER"]
password = os.environ["DB_PASSWORD"]
host = os.getenv("DB_HOST", "localhost")
port = os.getenv("DB_PORT", "5432")
database = os.environ["DB_NAME"]

engine = create_engine(
    f"postgresql+psycopg2://{username}:{password}@{host}:{port}/{database}"
)
```

### 5. Run the Python notebook

```bash
jupyter notebook
```

Open `notebooks/Customer_Shoping_Behaviour_Analysis.ipynb` and run the cells in sequence after configuring the dataset path and database connection.

### 6. Execute the SQL queries

After the notebook loads the cleaned data into the PostgreSQL `customer` table, open the SQL script in pgAdmin or another PostgreSQL client:

```text
sql/customer_behavior_sql_queries.sql
```

Run the queries to reproduce the business analysis.

### 7. Open the Power BI dashboard

Open the `.pbix` file in Power BI Desktop once it has been added to the repository. Configure its data source if required and refresh the report.

## Limitations and Notes

- The supplied report describes 3,900 purchase records. The SQL uses `COUNT(customer_id)` or `COUNT(*)` in several analyses; these outputs should be interpreted as record counts unless customer-level uniqueness is independently verified.
- The New, Returning, and Loyal segmentation is based on `previous_purchases` at the row level in the supplied SQL. It is not a verified distinct-customer segmentation.
- The repeat-buyer query counts qualifying records grouped by subscription status; it does not explicitly count distinct customers.
- The notebook maps purchase-frequency categories to approximate day values. These are mapping assumptions, not measured intervals between dated transactions.
- The notebook drops `promo_code_used` after comparing it with `discount_applied`. Validate that the two fields are truly equivalent before reusing this transformation.
- The dashboard screenshot shows active slicer selections. Its KPI values should not be compared directly with unfiltered SQL totals without matching filter context.
- The source CSV and editable Power BI `.pbix` file were not included in the supplied files, so the full workflow cannot be independently rerun from those files alone.
- The report and notebook use slightly different capitalization/spelling for some age-group labels. The README retains the report's result labels where presenting reported findings.

## Future Improvements

- Add distinct-customer metrics alongside transaction-level metrics.
- Include profit, cost, and margin analysis to evaluate discount effectiveness.
- Compare seasonal, payment-method, and location-based purchasing patterns.
- Validate whether subscription status is associated with repeat purchasing using customer-level analysis.
- Add time-based trends if transaction dates become available.
- Add automated data-quality checks and reproducible environment configuration.
- Publish the Power BI `.pbix` file and a dashboard preview in the repository.
- Add a requirements file, data dictionary, and documented database schema.

## Author

**Krish**

Customer Shopping Behavior Analysis — Data Analytics Project

If you found this project useful, consider giving the repository a ⭐ on GitHub.

---

## Search Keywords

Customer Shopping Behavior Analysis, Customer Behavior Analytics, Retail Data Analytics, Shopping Behavior Dataset, Python Data Analysis Project, Pandas EDA, PostgreSQL SQL Project, SQL Business Analysis, Customer Segmentation, Customer Loyalty Analysis, Discount Analysis, Revenue Analysis, Subscription Analysis, Power BI Dashboard, Retail Business Intelligence, Data Analyst Portfolio Project, End-to-End Data Analytics Project.
