# Excel Sales Data Analysis

Cleaning, lookups, commission rules and a pivot dashboard for one month of sales: **50 transactions, 10 products, 5 salespeople, 4 regions (November 2024)**.

`Excel` `VLOOKUP` `Nested IF` `SUMIF` `Pivot tables` `Slicers` `Conditional formatting`

## Key findings

| | |
|---|---|
| Total sales | **80,825** across 50 transactions; commission paid **4,778** |
| Regions | West **25,754** and North **24,244** lead; South trails at **10,446** (only 8 transactions) |
| Products | Product B sells most (**16,575**); Product H least (**910**) |
| Salespeople | Emily Blunt leads with **21,696** (27% of sales); the top 3 bring in 65% |
| Sale size | High-value sales (over 3,000) are **16%** of transactions but **36%** of revenue; mid-range (1,500–3,000) are 34% of transactions and **47%** of revenue |
| Data issue to raise | In **45 of 50** transactions the recorded unit price differs from the Product List price. Totals use the recorded price, so the price list or the till records need checking. |

## What was done

**Data cleaning** (raw file → processed file)
- Standardised region names (`north`, `North` → `NORTH`) with `UPPER()`
- Removed stray spaces in salesperson names with `TRIM()` (e.g. `"  john smith"`, `"Emily Blunt "`), so each person is counted once
- Filled one missing region and one missing unit price
- Checked for duplicate transactions: none found

**Formulas**
```excel
=VLOOKUP(D2,'Product List'!$A:$B,2,FALSE)                 // product name from ID
=G2*H2                                                     // total sales
=IF(I2>3000,I2*0.1,IF(I2>=1500,I2*0.05,0))                 // commission: 10% / 5% / none
=IF(I2>3000,"High",IF(I2>=1500,"Medium","Low"))            // sales category
=SUMIF('Sales Transactions'!F:F,A2,'Sales Transactions'!G:G)   // units by salesperson
```

**Dashboard:** pivot tables of sales by region and product, average sale by product, slicers for region, product and sale size, and conditional formatting to flag high and low sales.

## Screenshots

![Data cleaning results](Excel-Sales-Data-Analysis/Screenshots/data-cleaning-results.png)
![VLOOKUP example](Excel-Sales-Data-Analysis/Screenshots/vlookup-formula-example.png)
![Pivot table summary](Excel-Sales-Data-Analysis/Screenshots/pivot-table-summary.png)
![Pivot chart](Excel-Sales-Data-Analysis/Screenshots/pivot-chart-visualization1.png)
![Pivot chart 2](Excel-Sales-Data-Analysis/Screenshots/pivot-chart-visualization2.png)
![Conditional formatting](Excel-Sales-Data-Analysis/Screenshots/conditional-formatting-demo.png)

## Files

```
Excel-Sales-Data-Analysis/
├── Data/
│   ├── Raw/Excel-Lab-2--RawDataset.xlsx                 # original data, uncleaned
│   └── Processed/Jones_Kwamehene_Excel_Lab_2(052).xlsx  # cleaned data, formulas, pivots, dashboard
└── Screenshots/
```

Open the processed workbook in Excel and use the slicers on the **Pivot Summary** sheet. Amounts are in the dataset's own currency units (the source does not name a currency).

## Author

**Jones Yaw Kwamehene** · Data Analyst, Accra · [LinkedIn](https://www.linkedin.com/in/jones-kwamehene-885a6a25a) · [jaytech9.com](https://jaytech9.com) · [GitHub](https://github.com/Jaytech9)
