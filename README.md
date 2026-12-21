# Retail Sales Performance Dashboard (Power BI)

A two-page Power BI practice project that analyses sales performance and customer behaviour. All amounts are in AUD.

## 1. Business requirements

| # | Requirement | Solution |
|---|---|---|
| 1 | Track overall sales and profitability | KPI cards: Sales, Profit, Margin %, Orders, Average Order Value, YTD Sales |
| 2 | Understand the sales and profit trend | Monthly line chart |
| 3 | Compare categories, cities and products | Category chart, Top 5 cities, Top 10 product matrix |
| 4 | Measure customer retention | Total Customers, Repeat Customers, Repeat %, Sales per Customer |
| 5 | Identify who buys and how | Segment, age group, payment method and channel charts |
| 6 | Monitor returns | Returns by reason |

## 2. Data model and features

- Star schema: `Fact_Sales` with customer, product, category, date, order and return dimensions.
- DAX measures, Top N filters, slicers and a Clear Filters button.

## 3. KPI summary

| KPI | Value |
|---|---|
| Total Sales | $14.58M |
| Total Profit | $3.78M |
| Profit Margin | 25.91% |
| Total Orders | about 15K |
| Average Order Value | $972.06 |
| YTD Sales | $6.03M |
| Total Customers | about 7K |
| Repeat Customers | about 4K (65.90%) |
| Sales per Customer | about $2.16K |

## 4. Findings and insights

### Sales and profit
- The business keeps about 26 cents of profit from every dollar of sales, after product cost and discount.
- Sales by year are about $1.2M (2024), $7.3M (2025) and $6.0M (2026). Check how many months each year covers before comparing them.
- With all years combined, December is highest ($1.29M) and February lowest ($1.09M), a gap of $0.20M. Other months stay between $1.14M and $1.26M.
- February has fewer days, which may explain part of its lower total.

### Category
| Category | Sales |
|---|---|
| Sports | $3.0M |
| Fashion | $3.0M |
| Beauty | $2.9M |
| Electronics | $2.9M |
| Home | $2.7M |

Sales are well balanced, so the business does not depend on one category.

### City
| City | Sales |
|---|---|
| Wollongong | $1.67M |
| Newcastle | $1.54M |
| Sydney | $1.52M |
| Melbourne | $1.20M |
| Geelong | $1.17M |

These five cities contribute about 49% of total sales.

### Products
- The top product is Sports & Outdoors Product 040 ($85.21K sales, 32.35% margin).
- Home & Kitchen Product 278 is second by sales ($73.58K) but earns more profit ($29.20K, 39.68% margin).
- The top 10 products give $656.64K, only 4.5% of sales, so revenue is spread across many products.
- Their combined margin is 32.73%, well above the overall 25.91%.

### Customers
- About two in three customers bought more than once.
- Standard customers give $10.3M (about 71%), Premium $3.3M and VIP $0.9M. This shows total sales by segment, not spend per customer.
- Ages 25-34 ($4.0M) and 35-44 ($3.4M) together give about 51% of sales. Ages 65+ give the least ($1.1M).
- The top 5 customers spend $11.7K to $16.2K each, far above the $2.16K average.

### Channel and payment
- Website brings $9.96M (68%) and Mobile App $4.62M (32%).
- PayPal ($3.70M), Card ($3.51M), Bank Transfer ($3.45M) and Buy Now Pay Later ($3.38M) are used almost equally.
- About $0.54M of sales had a blank payment method in the source data.

### Returns
- Reasons: Wrong Item 373, Size/Fit 366, Not as Described 363, Damaged 359, Changed Mind 358.
- The reasons are nearly equal, so improvement is needed across several areas.
- Wrong Item, Not as Described and Damaged relate to operations or product information, and together make up about 60% of these returns.

## 5. Recommendations

| Area | Action | Measure of success |
|---|---|---|
| Retention | Loyalty rewards and follow-up offers for repeat and one-time buyers | Repeat Customer % |
| Segments | Offer benefits that move Standard customers to Premium | Premium sales share |
| Products | Promote high-margin products such as Product 278 | Profit Margin % |
| Mobile App | App-only offers and an easier checkout | Mobile sales share |
| Returns | Check order picking, packaging, size guides and product descriptions | Return rate |
| Seasonality | Compare February year by year, then test a promotion | February sales |
| City | Study what works in Wollongong and test it elsewhere | Sales by city |
| Data quality | Make payment method mandatory at order entry | Blank records |

## 6. Limitations

- This is a practice project; the recommendations have not been implemented or tested.
- Total Sales is before discount. Profit does not deduct shipping costs or refunds.
- The findings describe patterns and do not prove their causes.
