# Sales, Order-to-Cash & Marketing Analytics

A four-page Power BI report built on a star schema of 6 fact tables and 6 dimension tables. It tracks net sales against target, the order-to-payment cycle, unpaid invoices and campaign efficiency, with region-based row-level security.

**Tools:** Power BI | DAX | Power Query | Star Schema | Row-Level Security
**Data:** Arka Sales Operations Dataset (sample company data, Excel workbook)

![Executive Summary](04_IMAGES/01_executive_summary.png)

---

## Business questions

1. Are we hitting the sales target, and where are we losing sales?
2. How long does an order take from order to cash, and where does it get stuck?
3. How much money is waiting in unpaid invoices?
4. Which marketing campaigns spend efficiently, and which do not?

---

## Key findings

**Sales and profit**
- Net sales were **501.8K** after **24.9K** of discounts (4.7% of gross sales of 526.6K). Profit was **169.6K**, a **33.8%** margin.
- Net sales reached **90.9%** of the 552K target. **19 of the 20 months with a target missed it**, and only Jun 2026 beat it.
- **Europe** is the largest region at **31.6%** of net sales (158.7K). **Latin America** is the smallest at **7.8%**.
- The **top 10 customers** bring **44.8%** of net sales, so the business depends on a few accounts.
- **Electronics** is the biggest category at 124.9K net sales.

**Order-to-cash**
- An order takes **30.6 days on average from order to payment**. Most of that time is the wait for the customer to pay (**19.3 days** from invoice to payment).
- Orders drop at each stage: 80 ordered, 75 shipped, 68 delivered, 68 invoiced, 60 paid.
- **22 of the 60 paid orders (36.7%) were paid late.** Net 15 customers paid late 38.9% of the time and Net 30 customers 13.3%. Net 60 had none. A prepaid order paid after the invoice date counts as late.
- **8 invoiced orders are unpaid, worth 50.5K.** Three prepaid Middle East orders make up 33.6K of that, about two thirds.

**Marketing**
- Spend was **78.8K against an 81K budget (97.3%)**, with 7.02M impressions, 223.7K clicks, a 3.2% click rate and a cost per click of 0.35.
- **Black Friday (Paid Search)** had a cost per click of 1.84. It took **35.6% of spend but only 6.8% of clicks**.
- 3 of the 6 campaigns went over budget, by 1% to 3%.

---

## Data model

![Data model](04_IMAGES/05_data_model.png)

| Type | Tables |
|---|---|
| Fact (6) | fact_sales, fact_order_process, fact_inventory, fact_campaign_spend, fact_promotion_coverage, fact_sales_targets |
| Dimension (6) | dim_customer, dim_products, dim_geo, dim_campaign, dim_date, dim_order_flags |
| Helper (4) | security (row-level security), _measures (all DAX measures), Order Stages, Funnel Stages (chart labels, not related to other tables) |

- All relationships are **one-to-many from a dimension to a fact, filtering in one direction**.
- `dim_geo` is a **role-playing dimension**. `fact_sales` has a bill-to city and a ship-to city. The bill-to link is active and the ship-to link is inactive.
- `dim_date` is marked as the date table, and Auto date/time is turned off.

---

## Report pages

| Page | What it shows |
|---|---|
| Executive Summary | Net sales, profit, margin, target achievement, orders, sales and target by month, region, category and top 10 customers |
| Order-to-Cash | Order funnel, days at each stage, late payments by payment terms, unpaid invoices |
| Marketing | Spend against budget, cost per click, share of spend against share of clicks, campaign scorecard |
| Insights | Findings and recommendations, with notes on the data |

![Order-to-Cash](04_IMAGES/02_order_to_cash.png)
![Marketing](04_IMAGES/03_marketing.png)
![Insights](04_IMAGES/04_insights.png)

---

## Data cleaning log

| # | Problem found | What I did | Why it matters |
|---|---|---|---|
| 1 | `line_total` is the amount **before discount**, so "Total Sales" was gross, not net | Renamed it **Gross Sales**. Added `Discount Amount` and `Net Sales = Gross Sales - Discount Amount`, and rebuilt profit and margin on net sales | Profit was overstated by the discount (24.9K) |
| 2 | Shipment and payment tables had **duplicate rows per order** and extra partial payments | Grouped to **one row per order** in Power Query (Group By order and customer), taking the **earliest date** for order, ship, delivery, invoice and payment | Without this, orders were counted twice and day counts were wrong |
| 3 | Some sales rows had a **null product key** | Replaced null with -1 in the sales table and added an **"Unknown product"** row (product key -1) to dim_products | Sales with no product are kept in the totals instead of dropping out |
| 4 | `order_date` had a **time part**, so it did not match the date table | Changed the column type to Date | The date join was missing rows |
| 5 | Targets were **missing for Aug 2025** | Left as blank. `Target Achievement %` returns blank when there is no target | A missing target is not shown as zero |
| 6 | Inventory covers only **24 products for 2025** | Used inventory only for stock questions, not for sales analysis | Avoids wrong conclusions from incomplete data |
| 7 | Campaigns are **not linked to orders** | No return-on-spend is claimed. Marketing is shown as spend, clicks and cost per click only | The data cannot show which campaign caused which sale |
| 8 | Date links from spend and targets to the date table were **one-to-one with filtering in both directions** | Changed to **many-to-one, single direction** | A star schema filters facts from dimensions, never the reverse |
| 9 | Row-level security reaches only tables **linked to customers** | Documented below in the limitations | Marketing, inventory and targets are not filtered by region |

---

## Key DAX measures

```
Net Sales            = [Gross Sales] - [Discount Amount]
Profit Margin %      = DIVIDE([Total Profit], [Net Sales])
Target Achievement % = IF([Total Target] = 0, BLANK(), DIVIDE([Net Sales], [Total Target]))
Days Late            = DATEDIFF(invoice_date, payment_date, DAY) - [Terms Days]
Late Payment %       = DIVIDE([Orders Paid Late], [Paid Orders])
Spend Share          = share of spend by campaign (ALLSELECTED)
Click Share          = share of clicks by campaign (ALLSELECTED)
```

---

## Row-level security

- Role: **Regional Access**. The `security` table maps each user email to a region, and the role filters on the signed-in user (`USERPRINCIPALNAME`).
- Tested with **View as**: `omar.farouk@arka.com` sees only his region, and Net Sales shows **112.6K**.

---

## Limitations

- The data is **sample company data**, so findings describe patterns in this data, not a real business.
- The data shows associations. It cannot show cause and effect.
- Marketing campaigns are not linked to orders, so there is no return-on-spend analysis.
- Row-level security filters only tables linked to customers.
- Inventory covers only 24 products for 2025.

---

## Files

```
sales-order-to-cash-powerbi/
├── Sales_OrderToCash_Dashboard.pbix
├── Sales_OrderToCash_Dashboard.pdf
├── arka_sales_operations_dataset.xlsx
├── README.md
└── 04_IMAGES/
    ├── 01_executive_summary.png
    ├── 02_order_to_cash.png
    ├── 03_marketing.png
    ├── 04_insights.png
    └── 05_data_model.png
```

## How to open it

Download the `.pbix` file and open it in **Power BI Desktop** (free). The PDF shows all four pages without installing anything.

---

*Built by S.Zohara | [LinkedIn](https://www.linkedin.com/in/shaik-zohara-25995231b/)*
