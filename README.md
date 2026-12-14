# Olist E-Commerce: Monetization Analysis

Where can a Brazilian e-commerce marketplace grow revenue? This project breaks revenue into its levers and tests each one on ~96K delivered orders (2016–2018), then goes deeper into two decisions: when to run promotions, and which new sellers to invest in.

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

## Deep dive

### 1. Calendar events: when does demand really move?
- Built a table of 17 Brazilian events (holidays, gift days, Black Friday, the 2018 truckers' strike, the World Cup) and measured daily items sold per category around each one.
- **Lift** = average daily items in a window around the event ÷ average in a normal period before it (days −35 to −8).
- Tested the 15 categories with enough daily volume (75.6% of revenue) with Welch t-tests, corrected for multiple comparisons (Benjamini–Hochberg).
- **Black Friday is the clear spike; gift holidays show no meaningful lift.** All 7 significant effects after correction are **drops**. Examples: toys at Christmas 2017 (lift 0.24), bed_bath_table and housewares at Easter 2017 (0.51, 0.46).
- **Decisions:** schedule promotions where demand drops, not where customers buy anyway; A/B test discounts before rolling them out.

### 2. Which new sellers will become top sellers?
Finding 4 shows revenue depends on a few sellers. Can we spot them early?
- **Question:** after a seller's first 90 days, can we tell whether they will be in the top 20% by revenue over the next six months (compared with sellers who started in the same quarter)?
- **Setup:** 1,509 sellers who started in 2017. Features from days 0–89 only; target from days 90–269. Time-based split: train = Q1–Q3 starters (1,176), test = Q4 starters (333).
- **Dropping features was part of the result.** Market share halved between train and test: Olist's Q4 growth came from more sellers, while early revenue per seller rose only 8%. Black Friday and late-delivery features also shifted sharply. Removing 8 unstable or weak features raised the decision tree's recall from 0.36 to 0.55.

| Sellers flagged | Baseline: rank by early revenue | Random forest |
|---|---|---|
| 30 | 23 top sellers (precision 0.77) | 24 (0.80) |
| 67 | 39 (0.58) | 43 (0.64) |
| 100 | 53 (0.53) | 53 (0.53) |

- **A simple rule does most of the work.** Volume features account for 87% of the forest's importance; category for 2%. Flagging the top 30% of new sellers captures 79% of future top sellers.
- **Expected value.** Assumptions: commission 10%, support raises sales by an assumed uplift, cost R$50 per seller. The best budget is 3% of sellers at 5% uplift, ~18% at 10%, and 24–30% at 20%. Supporting everyone always loses money.

**Decisions**
1. Rank new sellers by first-90-day revenue. A model adds little over this rule.
2. Start by supporting the top ~3% of each quarter's new sellers; they pay off under every uplift tested.
3. Run an A/B test within top-ranked sellers to measure the real uplift, then set the budget.
4. Be cautious with sellers whose high early revenue comes from 5 orders or fewer: only 26% become top sellers.
5. Don't design seller programs by category.

## Approach

| Notebook | What it does |
|---|---|
| [01_data_overview](notebooks/01_data_overview.ipynb) | Explores the 9 tables: missing values, order status, time range, customers, table relationships |
| [02_cleaning](notebooks/02_cleaning.ipynb) | Builds two analysis tables (one row per order, one row per item) with validated revenue |
| [03_analysis](notebooks/03_analysis.ipynb) | Answers 5 questions: CLV, retention, return drivers, AOV drivers, revenue concentration |
| [04_calendar_events](notebooks/04_calendar_events.ipynb) | Measures how 17 Brazilian events change daily demand per category, with significance tests |
| [05_top_seller_model](notebooks/05_top_seller_model.ipynb) | Predicts top sellers from their first 90 days (decision tree, random forest) and finds the most profitable support budget |

**Methods:** cohort-based CLV, retention curve with a fixed follow-up window, two-proportion z-test, Pareto analysis, event windows with Welch t-tests and Benjamini–Hochberg correction, time-based train/test split, decision tree and random forest (scikit-learn), precision at a fixed budget, expected-value analysis with sensitivity checks.

**Limitations:** findings are correlations, not causes. Revenue is what customers paid, not Olist's commission. No browsing or cart data. Seller start = first sale (no sign-up date). The seller model is tested on one quarter (333 sellers), and its commission, uplift and cost are assumptions.

## How to run

1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) and put the CSV files in `data/raw/`.
2. Install the requirements: `pip install -r requirements.txt`
3. Run the notebooks in order (01 → 05). Notebook 04 saves the events table that notebook 05 uses.

**Tools:** Python, pandas, matplotlib, SciPy, scikit-learn
