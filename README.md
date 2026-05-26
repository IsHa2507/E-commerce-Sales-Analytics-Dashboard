# E-commerce Sales Analytics Dashboard

An interactive browser-based dashboard for analyzing e-commerce sales data. Load the default **Online Retail II** dataset instantly, or upload any compatible CSV to explore your own store's performance.

---

## Features

- **Revenue over time** — monthly line chart showing sales trends
- **Revenue by country** — doughnut chart with top 8 markets
- **Top products** — horizontal bar chart of highest-grossing items
- **Orders by day of week** — spot your busiest trading days
- **Country performance table** — ranked by revenue with share percentage
- **Drag-and-drop CSV upload** — analyze any compatible dataset in seconds

---

## Default Dataset

The dashboard loads the **Online Retail II** dataset by default — a real transactional dataset from a UK-based online gift retailer, covering December 2009 to December 2010.

| Field | Detail |
|---|---|
| Source | UCI Machine Learning Repository |
| Records | ~1,067,000 rows |
| Period | Dec 2009 – Dec 2010 |
| Geography | Primarily UK, with 37 countries |

---

## Sample Datasets

Two ready-to-use sample CSVs are included so you can test the upload feature immediately.

### 1. `sample_fashion_store.csv`
A simulated fashion & apparel store with 2024 sales data.

- **1,236 rows** across 500 invoices
- **10 products** — jeans, dresses, coats, boots, sneakers, and more
- **10 countries** — US, UK, Canada, Australia, Germany, France, India, Japan, Brazil, Mexico
- **Date range** — January – December 2024

**Preview:**

| Invoice | StockCode | Description | Quantity | InvoiceDate | Price | Customer ID | Country |
|---|---|---|---|---|---|---|---|
| 100001 | FW003 | Cotton Crew T-Shirt | 1 | 2024-11-23 09:01:00 | 19.99 | 5250 | Germany |
| 100001 | FW009 | Puffer Jacket | 1 | 2024-11-23 09:01:00 | 99.99 | 5250 | Germany |
| 100002 | FW004 | Leather Ankle Boots | 5 | 2024-10-29 14:02:00 | 89.99 | 5095 | United States |

---

### 2. `sample_electronics_store.csv`
A simulated electronics & accessories store with 2024 sales data.

- **782 rows** across 400 invoices
- **10 products** — earbuds, monitors, keyboards, SSDs, headphones, and more
- **10 countries** — US, Germany, UK, Netherlands, Canada, Australia, Sweden, Japan, Singapore, France
- **Date range** — January – December 2024

**Preview:**

| Invoice | StockCode | Description | Quantity | InvoiceDate | Price | Customer ID | Country |
|---|---|---|---|---|---|---|---|
| 200001 | EL004 | 27" 4K Monitor | 1 | 2024-07-25 14:12:00 | 349.99 | 7366 | France |
| 200002 | EL009 | Phone Stand Adjustable | 1 | 2024-02-14 12:46:00 | 14.99 | 8087 | Sweden |
| 200002 | EL010 | Laptop Cooling Pad | 2 | 2024-02-14 12:46:00 | 24.99 | 8087 | Sweden |

---

## Bringing Your Own Data

Click **Upload CSV** in the top-right of the dashboard and select any CSV file. The dashboard auto-detects column names — it accepts the exact names below and common variations.

### Required columns

| Column | Accepted names | Description |
|---|---|---|
| Invoice | `Invoice`, `InvoiceNo`, `invoice_no` | Unique order identifier |
| Quantity | `Quantity`, `quantity`, `QUANTITY` | Units sold (positive integers only) |
| Price | `Price`, `price`, `UnitPrice`, `Unit Price` | Price per unit |
| Date | `InvoiceDate`, `invoice_date`, `Date`, `date` | Transaction timestamp |
| Country | `Country`, `country`, `COUNTRY` | Customer country |
| Description | `Description`, `description`, `DESCRIPTION` | Product name |

### Optional columns

| Column | Accepted names | Description |
|---|---|---|
| Customer ID | `Customer ID`, `CustomerID`, `CustomerNo` | Used for unique customer count |
| Stock Code | `StockCode`, `stockcode` | Product identifier |

### Notes

- Rows with `Quantity ≤ 0` or `Price ≤ 0` are filtered out automatically (returns/credits are excluded)
- Date parsing is flexible — most standard formats work (`YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY HH:MM:SS`, etc.)
- There is no file size limit enforced by the dashboard, but very large files (500K+ rows) may take a few seconds to parse in-browser
- All processing happens client-side — your data never leaves your browser

---

## CSV Format Reference

```
Invoice,StockCode,Description,Quantity,InvoiceDate,Price,Customer ID,Country
489434,85048,15CM CHRISTMAS GLASS BALL 20 LIGHTS,12,2009-12-01 07:45:00,6.95,13085,United Kingdom
489434,79323P,PINK CHERRY LIGHTS,12,2009-12-01 07:45:00,6.75,13085,United Kingdom
```

---

## Files in This Project

```
├── README.md                        ← this file
├── sample_fashion_store.csv         ← sample dataset 1 (fashion, 1,236 rows)
├── sample_electronics_store.csv     ← sample dataset 2 (electronics, 782 rows)
└── online_retail_II.csv             ← default dataset (1,067K rows, real data)
```

---

## Built With

- [Chart.js 4.4](https://www.chartjs.org/) — charts and visualizations
- [PapaParse 5.4](https://www.papaparse.com/) — fast in-browser CSV parsing
- [Tabler Icons](https://tabler.io/icons) — icon set
- Vanilla HTML / CSS / JavaScript — no build step required
