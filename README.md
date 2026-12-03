# Olist E-Commerce: Monetization Analysis

Where can a Brazilian e-commerce marketplace grow revenue? This project breaks revenue into its levers and tests each one on ~96K delivered orders (2016–2018).

**Revenue = customers × orders per customer × average order value (AOV)**

## Key findings

**1. Customers buy once.** 3.23% return within 6 months, and repeat purchases add only 1.8% to customer value.

![Retention curve](images/retention_curve.png)

**2. The first experience doesn't drive returns.** Late delivery has no significant effect (two-proportion z-test, p = 0.090), and repeat rates show no trend by review score.

**3. Order value is the lever.** Larger orders go with more installments, and almost every order has a single item.

![Median order value by installments](images/aov_by_installments.png)

**4. Revenue depends on sellers.** 18.6% of sellers bring 80% of revenue.

![Seller revenue concentration](images/seller_pareto.png)

## Recommendations

1. A/B test more interest-free installments, and measure AOV.
2. A/B test a free-shipping threshold, to encourage a second item per order.
3. Offer related items at and right after the first purchase.
4. Set acquisition spend by the commission on the first order, not by expected returns.
5. Manage top sellers as key accounts, and help long-tail sellers grow.

## Approach

| Notebook | What it does |
|---|---|
| [01_data_overview](notebooks/01_data_overview.ipynb) | Explores the 9 tables: missing values, order status, time range, customers, table relationships |
| [02_cleaning](notebooks/02_cleaning.ipynb) | Builds two analysis tables (one row per order, one row per item) with validated revenue |
| [03_analysis](notebooks/03_analysis.ipynb) | Answers 5 questions: CLV, retention, return drivers, AOV drivers, revenue concentration |

**Methods:** cohort-based CLV, retention curve with a fixed follow-up window, two-proportion z-test, Pareto analysis.

**Limitations:** findings are correlations, not causes. Revenue is what customers paid, not Olist's commission. No browsing or cart data.

## How to run

1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) and put the CSV files in `data/raw/`.
2. Install the requirements: `pip install -r requirements.txt`
3. Run the notebooks in order (01 → 02 → 03).

**Tools:** Python, pandas, matplotlib