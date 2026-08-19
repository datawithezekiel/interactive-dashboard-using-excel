# Sterling E-Commerce Interactive Dashboard (Excel)

An Excel-based interactive dashboard built for Sterling E-Commerce, turning 12 months of raw order data (283,083 rows × 19 columns) into a business-facing view of sales, regional performance, and customer loyalty — no coding required to use it.

## Project Overview

Sterling E-Commerce is a fictional online retailer spanning fashion, electronics, mobile devices, home & living, health & sports, beauty, books, and gifts. Their leadership wanted to use their order data to understand customer behaviour and improve efficiency. This project takes their raw order-level data and turns it into an interactive Excel dashboard non-technical stakeholders can filter and explore themselves.

## What's in the Dashboard

- **Seasonal trends** — order volume by time period
- **Regional trends** — customer population and sales by region
- **Customer segmentation** — segments by loyalty level (loyal, high-potential, occasional, churned)
- **Payment method preferences**
- **Dynamic filtering** across time period, product category, customer segment, and region

## Data Handling

- 12 months of order-level data (283,083 rows, 19 columns)
- 5 missing values found in `Order ID`
- No duplicate records found across ID fields
- Payment method field had inconsistent/unvalidated input, cleaned during preprocessing
- A customer segmentation table was engineered from the raw order data to power the loyalty-level breakdown

## Recommendations Delivered

- Introduce a customer loyalty scheme to convert high-potential customers into loyal customers
- Reward loyal customers with discounts or incentives
- Run targeted promotions aimed at occasional and churned customers

## Tech Stack

Excel (PivotTables, Power Query, slicers/dynamic filtering)

## Repository Structure

```
.
├── Sterling E-Commerce Case Study.pptx     # Problem brief / business context (4 slides)
├── Sterling E-Commerce Project.pptx        # Full analysis & insights deck (12 slides)
├── Sterling E-Commerce Interactive Dashboard.png   # Dashboard screenshot
└── README.md
```

> **Note:** this repo currently contains the presentation deck and a dashboard screenshot, but not the underlying `.xlsx` workbook. If you want visitors to actually interact with the dashboard (not just view a screenshot), add the Excel file itself — that's the whole point of an "interactive" dashboard repo.

## Author

**Ezekiel Ebuetse** — [GitHub](https://github.com/datawithezekiel) · [LinkedIn](https://linkedin.com/in/ezekiel-ebuetse) · [Portfolio](https://ezekielebuetse.com)
