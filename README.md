📊 Excel Sales Data Analysis Project

Excel Dashboard for Sales Insights
Data cleaning, formulas, pivot tables, and interactive charts

🎯 Project Overview

Analyzed 50+ sales transactions across regions to track sales, calculate commissions, and highlight growth opportunities.

🏆 Key Skills
Category	Skills
🧹 Data Cleaning	Removed 15+ duplicates, fixed formats, filled missing prices
🔍 Data Lookup	VLOOKUP, INDEX-MATCH
⚡ Formulas	Nested IF, error handling, commission rules
📊 Analytics	Pivot tables, KPIs, dashboards
🎨 Visualization	Charts, slicers, conditional formatting
🛠️ Implementation
Data Cleaning

Removed 15 duplicate records

Standardized region names with UPPER()

Trimmed spaces in names with TRIM()

Replaced missing values with average price

Formula Examples
=VLOOKUP(B2,ProductList!A:C,2,FALSE)   // Product lookup
=IF(E2>3000,E2*0.1,IF(E2>=1500,E2*0.05,0))   // Commission
=IF(E2>3000,"High",IF(E2>=1500,"Medium","Low"))   // Performance tag

Dashboard Features

Pivot tables (Region × Product)

Slicers for filtering

Charts with KPIs

Executive summary view
Purpose: Summarize TOTAL sales by Region and Product Name
Shows: How much each product sold in each region (sum of all transactions)
Use: For analyzing which products perform best in which regions

🎯 High-value sales (>£3,000): 25% of transactions → 55% of revenue

🌱 Mid-range sales (£1,500–£3,000): 40% → growth potential

👥 Sales team: Top 3 performers delivered 60% of sales

🔧 Excel Tools Used

Core Functions: VLOOKUP, INDEX-MATCH, SUMIF, TRIM, IF

Advanced: Pivot Tables, Slicers, Conditional Formatting

BI Skills: Dashboards, KPIs, Reporting

📁 Project Structure
📁 Excel-Sales-Data-Analysis/
├── README.md  
├── data/ (raw + processed)  
├── screenshots/ (charts & dashboards)  
└── documentation/  

💼 Value

✅ Data quality checks (clean & reliable data)
✅ Business analysis (sales, commission, growth)
✅ Professional dashboards (executive-ready)
✅ Clear communication (reports + visuals)

🚀 Getting Started

Open processed data in data/processed/

Explore dashboards in Excel workbook

Review screenshots in screenshots forlder
