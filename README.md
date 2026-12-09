# Baby Products Retail: Sales Analytics

An end-to-end analysis of three years of sales from a baby-products retailer that sells in store (Point of Sale) and online. The project runs from a messy raw export through **Excel cleaning, a MySQL star schema, hypothesis testing, a Power BI dashboard and Python clustering**, with every number reconciled across tools.

All amounts are in Kenyan shillings (KES). **Data period:** 11 Nov 2020 to 31 Oct 2023. **Size:** 28,755 sale lines, 13,257 orders, 1,889 distinct products. **Total revenue:** KES 82,792,157.40.

![Dashboard overview](powerbi/Dashboard_overview.png)

## Headline findings

| # | Finding | Evidence |
|---|---|---|
| 1 | **Revenue grew about 4x.** Monthly revenue rose from KES 0.90M (Nov 2020, a partial month) to a peak of KES 4.37M (May 2023). | 2021: KES 16.8M, 2022: KES 24.3M (+45%), Jan to Oct 2023: KES 39.3M |
| 2 | **Growth is still positive but slowing.** Year-over-year growth was +133% to +185% in Jan to Jun 2023 and fell to +34% by Oct 2023. Part of this is a base effect from a step-up in Sep 2022 (+45% in one month). | YoY +34.33% in Oct 2023; monthly revenue since Jul 2023 has been KES 3.45M to 3.89M |
| 3 | **Online and in-store orders are the same size.** No statistically significant difference in average order value. | Welch t-test p = 0.82; Mann-Whitney p = 0.23; 95% interval for the gap: -7.4% to +5.9% |
| 4 | **Nov/Dec looks like a real seasonal peak, but the evidence is thin.** Relative to their own year's average, holiday months ran at index 130 against 94 for other months. | p = 0.028, but only 4 holiday months, with most of the lift in 2022 |
| 5 | **The business depends heavily on one category.** Baby Formula is 56.6% of revenue (KES 46.9M); the next category is 10.2%. | SQL, Power BI and Python agree |
| 6 | **14.6% of products generate 81.9% of product revenue** (261 "Cash cow" products, about 70% of that revenue is Baby Formula). | K-Means on product-level RFM |
| 7 | **The "Dormant" segment partly measures renamed products, not lost demand.** Of 48 dormant diaper listings, 18 sold for the last time in March 2021 and 33 first appeared in the first month of data. | Listings were renamed with longer titles; see Phase 5 |
| 8 | **The channels differ in what they sell, not in how much per order.** Baby Formula is 41% of online revenue but 58% of in-store revenue; Safety & Wellness is 2.2% online against 0.75% in store. | SQL window function |
| 9 | **A short list of products explains most of the unclassified revenue.** KES 2.69M (3.3% of revenue) could not be categorised; the top 25 products account for 48% of it. | SQL query on `Uncategorized` |

## Repository structure

```
data/
  raw/         original export, untouched
  processed/   cleaned workbook and the CSV that is loaded into MySQL
excel/         statistics workbook (hypothesis tests, charts)
sql/           Baby_sales.sql: schema, load, reconciliation and queries
powerbi/       dashboard screenshots and DAX measures (powerbi-dax-measures.md)
python/        analysis.ipynb: reconciliation, tests, RFM, K-Means, investigation
images/        charts produced by the notebook
```

## How the project was built

### Phase 1: Excel cleaning

The raw export had problems that would have made any category report wrong, so the cleaning decisions are documented rather than hidden.

| Problem | Finding | Decision |
|---|---|---|
| **910 rows with no product name** | All are shipping lines (893) or unknown (17), not products | Labelled `Shipping & Fees`; kept in revenue totals (KES 349,347), excluded from product analysis |
| **Many products with no category** | Of 1,889 distinct products, 1,458 had a category elsewhere in the file and were recovered with `INDEX/MATCH` | Reused the category already recorded for the same product |
| **Delivery charges logged as products** | 99 product names were rider or delivery entries ("Rider ...", staff first names, "Delivery to ..."). These cover 6,686 rows, KES 1.83M (2.2% of revenue), averaging KES 273 per line, which matches a delivery charge, not a product price | Classified as `Delivery Fee` and excluded from product analysis |
| **Products with no discoverable category** | 332 real products, 1,137 rows, KES 2.69M (3.3% of revenue) | Labelled `Uncategorized` and kept visible, not guessed |
| **Inconsistent category spelling** | 91 spellings ("Car Seat" / "Car seat", a stray leading space, "Feeding and weanings") | Standardised with `PROPER(TRIM())` plus a 10-row correction table, giving 82 categories (83 with `Shipping & Fees`) |
| **Case-sensitive counting** | 1,923 distinct names counted case-sensitively, 1,889 case-insensitively | Built the lookup on the case-insensitive list. An earlier version gave the same product two different categories depending on capitalisation (G4S / G4s, BusCar / Buscar, one clothing item); one row per product makes that error impossible |
| **Conflicting categories** | 32 products carry two different categories in their own rows | Used the first non-blank value; flagged as a limitation |
| **Odd entries** | One product is literally named `250`; 132 orders have a total of exactly 0 | Kept, flagged for review |

Techniques: `IFERROR(INDEX(MATCH))` as an array formula, `SEARCH`, `COUNTIF`, `PROPER/TRIM`, `VLOOKUP`, `SUMIFS`, PivotTables for investigation. Two judgement calls are documented rather than hidden: four fee names (`Fargo`, `Fargo fee addition`, `Custom sale`, `G4s`) were classified by inspection, not by rule.

### Phase 2: MySQL

The cleaned data was loaded into a staging table (`raw_sales`) and split into a **star schema**: `products` (1,890 rows, the 1,889 products plus a placeholder), `orders` (13,257) and `sales` (28,755), joined by primary and foreign keys.

**Reconciliation.** Every load was checked against Excel (row count, revenue, distinct IDs). That caught three real problems:

- **Excel rounded the 13 to 14 digit IDs.** A CSV saved from Excel uses the *displayed* value, so IDs became scientific notation (`2850000000000`), and only about 100 distinct sale IDs survived out of 28,755. Fixed by exporting the IDs as text (`=TEXT(A2,"0")`).
- **The import wizard silently dropped two rows** (KES 30,000 in total). They were found by comparing monthly row counts and revenue (March and April 2022 were each one row short).
- **A manual repair created duplicates** when a later import loaded the same rows. They were removed with `DELETE ... LIMIT 1`, and a primary key was added so it cannot happen again.

Queries cover `GROUP BY` and `HAVING`, inner and left joins, a three-table join, a subquery (average order value), and window functions (running total, `PARTITION BY` share of channel, `LAG` for month-over-month and year-over-year growth).

### Phase 3: Statistics (Excel)

| Question | Test | Result |
|---|---|---|
| **Do Online and Point of Sale orders differ in value?** | Welch t-test, two-tailed | Means KES 6,200.42 (996 orders) vs KES 6,247.20 (12,260 orders). Difference -46.78, **p = 0.82**. 95% interval: -460.80 to +367.24 KES |
| **Is Nov/Dec a stronger season? (naive)** | Welch t-test on raw revenue | Holiday months averaged *lower* (1.92M vs 2.38M), p = 0.29. This is misleading |
| **Is Nov/Dec a stronger season? (adjusted)** | Welch t-test on each month as an index of its own year's average | Index 130.03 vs 93.99, **p = 0.028** |

Order values are strongly right-skewed (skewness 4.2 and 7.9; standard deviation larger than the mean), so the t-test was cross-checked with a rank-based test in Python.

**Why the naive seasonality test fails.** Revenue grew about 4x, and all of 2023 (about KES 3.9M a month) has no holiday months because the data ends in October. The test compared early months with late months more than holiday with non-holiday. Dividing each month by its own year's average removes growth between years.

**Honest weakness.** The adjusted test uses four holiday months. The 2021 indexes are about 110 and 119, the 2022 indexes about 154 and 137, and dividing by the year's average cannot remove growth *within* a year. Revenue stepped up in September 2022, which lifts Nov/Dec 2022 on its own. The result is **suggestive, not conclusive** until Nov/Dec 2023 data exist.

### Phase 4: Power BI

Connected directly to the MySQL database (Import mode) using the same star schema, plus a DAX date table. Measures (see `powerbi/powerbi-dax-measures.md`): Total Revenue, Total Orders, Average Order Value, Revenue Last Year, YoY Growth %, Revenue Previous Month, MoM Growth %.

- **Validated against the other tools.** Revenue, order counts, channel averages and all growth figures matched the SQL and Excel results.
- **Grain matters.** `AVERAGE(total_sales)` gives KES 2,879 per sale *line*; dividing revenue by distinct orders gives about KES 6,245 per *order*. The two answer different questions, and the second is the one a business means by "average order value".
- **Design decisions.** `Delivery Fee` is excluded from the product chart because it is not a product. `Uncategorized` is kept and labelled, because it is real revenue the business should account for. Draft Orders (a single order) is excluded from the channel chart and the title says so. Chart titles state the finding.

| | |
|---|---|
| ![In-store](powerbi/Point_of_sale_sales.png) | ![Online](powerbi/online_store_sales.png) |

### Phase 5: Python

Full code and outputs are in `python/analysis.ipynb`.

**Channel comparison.** The Mann-Whitney U test confirms the t-test (p = 0.227). The probability that a random online order is larger than a random in-store order is 0.489, essentially a coin flip.

**Product segmentation.** The data has no customer ID, so customers cannot be segmented. RFM was applied to **products** (Recency = days since last sale, Frequency = distinct orders, Monetary = revenue), excluding delivery and shipping lines. Features were log-transformed (heavily skewed) and standardised before K-Means.

| Segment | Products | Avg days since last sale | Avg orders | % of products | % of product revenue |
|---|---|---|---|---|---|
| Cash cows | 261 | 198 | 57.8 | 14.6% | 81.9% |
| Steady | 636 | 197 | 5.7 | 35.5% | 11.3% |
| Dormant | 436 | 839 | 3.2 | 24.4% | 5.4% |
| Slow movers | 457 | 388 | 1.5 | 25.5% | 1.4% |

![Product segments](images/product_segments.png)

- **Choosing k.** Silhouette is highest at k = 2, but two groups only separate popular from unpopular. k = 4 gives profiles that can be acted on. A silhouette of about 0.33 means the segments overlap, so they are a practical grouping, not naturally separated clusters. Segment sizes were identical across three random seeds.
- **Cash cows are essentially the formula business.** Baby Formula makes up 70% of this segment's revenue, and 99.2% of all formula revenue sits in it.
- **Unclassified revenue.** About 54% of `Uncategorized` revenue sits in the Dormant and Slow-mover segments. The remaining 46% is in the Cash-cow and Steady segments, which is where categorising products by hand matters most.

**Investigating the Dormant segment.** Baby Diapers are a repeat-purchase product, so a dormant diaper group looked suspicious. Of 48 dormant diaper listings, 18 sold for the last time in March 2021 and 33 first sold in November 2020. Customers losing interest would spread the last-sale dates out; a spike in one month points to a single event. In the Little Angels Size 6 range, each listing starts within days of the previous one ending (26 Mar to 5 Apr 2021, then 27 May to 1 Jun 2021): the same product relisted under a longer name.

The export has no SKU, so a product is identified only by its name and a renamed product looks like one dead listing plus one new one. **The Dormant segment should therefore not be used as a clearance list until product names are matched.** This was tested for diapers only.

### Phase 6: Git and GitHub

The work was committed phase by phase, with real dates and descriptive messages, so the history shows the order the work was done. Data files are included with the business's permission; temporary and system files are excluded with `.gitignore`.

## Cross-tool reconciliation

The same facts were verified in several tools. Disagreements were investigated, not ignored.

| Check | Result | Verified in |
|---|---|---|
| Total revenue | KES 82,792,157.40 | Excel, MySQL, Power BI, Python |
| Sale lines / orders | 28,755 / 13,257 | Excel, MySQL, Power BI, Python |
| Average order value (Online / In store) | 6,200.42 / 6,247.20 | MySQL, Power BI, Excel, Python |
| Monthly revenue and MoM / YoY growth | identical for all 36 months | MySQL, Power BI |
| Welch t-test p-value | 0.8248 | Excel, Python |

## Limitations

- **No customer ID.** Customer-level segmentation (the classic use of RFM) is not possible, which is why products were segmented instead.
- **No SKU.** Products are identified only by name, so renamed products split a product's history and inflate the Dormant segment.
- **No cost, margin or stock data.** All segment recommendations are hypotheses.
- **Categories.** 332 products are `Uncategorized`; 32 products have conflicting categories in the source (the first value was used); four fee names were classified by judgement.
- **Time.** November 2020 is a partial month (first sale on 11 Nov), which inflates early growth rates. The seasonality test rests on four holiday months.
- **Returns** (317 return lines) were not analysed separately.
- **Segments overlap** (silhouette about 0.33), and the t-test comparison relies on order totals that are strongly skewed.

## Next steps

1. Match renamed products (fuzzy matching on names, or a SKU from the source system) and re-run the segmentation.
2. Categorise the highest-revenue `Uncategorized` products by hand (the top 25 cover 48%).
3. Audit the 32 products with conflicting categories.
4. Investigate what changed in September 2022 (+45% in one month): which categories or channels drove it?
5. Repeat the seasonality test once Nov/Dec 2023 data are available.
6. Analyse returns, and capture a customer identifier at checkout so real customer segmentation becomes possible.

## How to reproduce

1. Create the database and staging table, import `data/processed/sales_data_cleaned_excel_native.csv`, then run the rest of `sql/Baby_sales.sql`. **Import the CSV directly. Do not open it in Excel and save it**, because Excel rounds the 13 to 14 digit IDs.
2. Check the load: 28,755 rows, 28,755 distinct sale IDs, 13,257 distinct order IDs, revenue 82,792,157.40.
3. Open the Power BI model against the same MySQL database (see `powerbi/powerbi-dax-measures.md`).
4. For Python, run from the `python/` folder: `pip install pandas numpy scipy scikit-learn matplotlib jupyter`, then open `analysis.ipynb`.

## Skills demonstrated

Data cleaning and documentation; Excel (lookup and array formulas, text functions, SUMIFS, PivotTables, charts); SQL (schema design, keys, joins, subqueries, window functions); reconciliation and debugging; hypothesis testing (Welch t-test, Mann-Whitney, confidence intervals, confounding); Power BI (data model, DAX, dashboard design); Python (pandas, SciPy, scikit-learn, matplotlib); Git and GitHub.
