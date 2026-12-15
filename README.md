# Customer Shopping Behavior: EDA and Feature Engineering

Exploratory analysis and data preparation of a 3,900-row retail customer dataset with pandas, followed by loading the cleaned table into PostgreSQL and MySQL with SQLAlchemy so it can be queried with SQL.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

## Problem

Retailers want to understand who buys what, how often, and how discounts, subscriptions and shipping relate to spend. Before any of that analysis, the raw data has to be checked, cleaned and reshaped into analysis-ready features.

## What this project does

1. **Profiles the data.** `info()`, `describe()` and null counts on 3,900 customers and 18 columns (age, gender, item, category, purchase amount, location, size, colour, season, review rating, subscription, shipping, discount, previous purchases, payment method and purchase frequency).
2. **Handles missing values.** `Review Rating` is missing for 37 rows. They are filled with the **median rating of the same product category**, instead of one global median, so categories with different rating levels are not blended.
3. **Standardises column names.** Lower-case, underscores, and `purchase_amount_(usd)` renamed to `purchase_amount`.
4. **Engineers features.**
   - `age_group`: four quartile-based groups (Young Adult, Adult, Middle-aged, Senior) with `pd.qcut`.
   - `purchase_frequency_days`: a numeric version of the text purchase frequency (for example Weekly = 7, Fortnightly = 14, Monthly = 30, Quarterly = 90, Annually = 365).
5. **Removes redundancy.** `promo_code_used` is identical to `discount_applied` on every row (verified in the notebook), so it is dropped.
6. **Loads to SQL databases.** The cleaned table (`customer`) is written to PostgreSQL and to MySQL through SQLAlchemy, ready for SQL analysis.

## Dataset

`dataset/customer_shopping_behavior.csv`: 3,900 rows by 18 columns. Categories: Clothing (1,737 rows), Accessories (1,240), Footwear (599) and Outerwear (324). The notebook does not record where the dataset came from, so no source is claimed here.

## Repository layout

```text
dataset/
  customer_shopping_behavior.csv                 raw data
  customershppinganalysisbehavior.ipynb          analysis notebook
.github/agents/                                  code-review and API-doc agent prompts
```

## Getting started

```bash
git clone https://github.com/KodandaraoChellapilli/customer-shopping-behavior-analytics.git
cd customer-shopping-behavior-analytics
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install pandas jupyter sqlalchemy psycopg2-binary pymysql
jupyter notebook dataset/customershppinganalysisbehavior.ipynb
```

The analysis and cleaning cells run without a database. The last cells write to local PostgreSQL and MySQL servers. Create a `customer_behavior` database on each, then set credentials as environment variables before starting Jupyter:

```bash
export PG_USER=...  PG_PASSWORD=...        # optional: PG_HOST, PG_PORT, PG_DATABASE
export MYSQL_USER=... MYSQL_PASSWORD=...   # optional: MYSQL_HOST, MYSQL_PORT, MYSQL_DATABASE
```

On Windows PowerShell use `$env:PG_USER = "..."`. Never commit real credentials.

## Limitations

- The repository contains data preparation only. There are no SQL analysis queries, statistical tests, models or dashboards yet, so no business findings are claimed.
- The notebook was run on macOS, and its outputs reflect that environment.

## Security note

Earlier commits of this repository contained hardcoded local database passwords in the notebook. They have been removed from the current version, but they remain in git history. Do not reuse them anywhere.

## Next steps

- Add SQL queries for revenue by category, season and age group, and subscriber versus non-subscriber spend.
- Add a Power BI or Python dashboard on top of the cleaned table.
