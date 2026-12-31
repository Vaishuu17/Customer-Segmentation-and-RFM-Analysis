# IKEA Gifting: Customer Segmentation and RFM Analysis

Which customers drive revenue, and which are slipping away? This project cleans two years of online retail transactions in SQL Server, scores customers by Recency, Frequency and Monetary value (RFM) in Python, and presents the results in a Power BI dashboard.

> Portfolio project on a public dataset. "IKEA Gifting" is the project's business scenario; it is not affiliated with or endorsed by IKEA.

## Key results

Snapshot date 10 December 2011. 5,881 identified customers, total revenue 17.37M (GBP), cancellations and returns excluded.

| Segment | Customers | % of customers | Revenue (GBP) | % of revenue |
|---|---:|---:|---:|---:|
| Champions | 1,291 | 22.0% | 11.84M | 68.1% |
| Loyal | 1,416 | 24.1% | 2.70M | 15.5% |
| At Risk | 821 | 14.0% | 1.59M | 9.1% |
| Lost | 1,524 | 25.9% | 0.65M | 3.8% |
| New | 442 | 7.5% | 0.39M | 2.3% |
| Needs Attention | 387 | 6.6% | 0.20M | 1.2% |

- **Revenue is concentrated:** Champions are about one in five customers but bring in over two thirds of revenue.
- **Churn:** 2,991 customers (50.9%) have not bought in over 90 days. They account for 19.5% of revenue.
- **Geography:** the United Kingdom contributes 82.8% of revenue from identified customers.

## Suggested actions

| Segment | Action |
|---|---|
| Champions | Protect them: early access, account management, loyalty rewards |
| Loyal | Cross-sell and bundle offers to move them towards Champions |
| At Risk | Highest-priority win-back campaign, since their past value is high |
| New | Onboarding and a second-purchase incentive |
| Needs Attention | Timely reminders before they pass 90 days |
| Lost | Low-cost reactivation only |

## Workflow

1. **Combine** the two yearly files and convert types: [`sql/01_load_and_combine.sql`](sql/01_load_and_combine.sql)
2. **Check** data quality: [`sql/02_data_quality_checks.sql`](sql/02_data_quality_checks.sql)
3. **Deduplicate** (1,067,371 to 1,033,036 rows): [`sql/03_deduplicate.sql`](sql/03_deduplicate.sql)
4. **Score and segment** customers: [`notebooks/rfm_segmentation.ipynb`](notebooks/rfm_segmentation.ipynb)
5. **Visualise** in Power BI: [`dashboard/IKEA_Dashboard.pbix`](dashboard/IKEA_Dashboard.pbix), with Home, Overview and RFM Analysis pages

Business requirements: [`docs/IKEA_Gifting_BRD.docx`](docs/IKEA_Gifting_BRD.docx)

## Method

| Measure | Definition |
|---|---|
| Recency | Days since last purchase |
| Frequency | Number of distinct invoices |
| Monetary | Sum of quantity x price |
| Churned | Recency over 90 days |

Each measure is scored 1 to 5 by quintile. Rules are applied in this order, and the first match wins:

| Segment | Rule |
|---|---|
| Champions | R ≥ 4, F ≥ 4, M ≥ 4 |
| Loyal | R ≥ 3, F ≥ 3 |
| At Risk | R ≤ 2, F ≥ 3 |
| New | R ≥ 4, F ≤ 2 |
| Needs Attention | R = 3, F ≤ 2 |
| Lost | Everything else |

## Run it

**Python only** (uses the already cleaned data):

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook rfm_segmentation.ipynb
```

The notebook writes `data/EcommerceDashboardData.xlsx`, the dashboard's data table.

**From raw data:** unzip the two yearly `.csv.gz` files and import them into SQL Server, then run the SQL scripts in order. The files are Windows-1252 encoded.

## Limitations

- Rows without a customer ID are left out of the RFM analysis.
- Wholesale and retail customers are not separated.
- The 90-day churn threshold is fixed, not modelled. Recency is one of the inputs to the segments, so churn rates by segment partly follow from the rules.
- December 2011 is a partial month.
- In the `SourceSheet` column the two year labels are swapped. It is not used in the analysis. To reproduce the cleaned file exactly, import the 2010-2011 file as table `Year 2009-2010` and the other as `Year 2010-2011`.

## Data source

Chen, D. (2012). *Online Retail II* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The files here are compressed copies, plus a deduplicated version.
