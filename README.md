# -FMCG-Sales-Analysis-Dashboard-Power-BI
Power BI FMCG Sales Dashboard (2024-2025) analyzing sales across categories, regions, products &amp; quarters. Tracks Sales 697.67K vs Target 704.42K (99.04% Ach), Profit 280.45K (40.2%), Qty 258K. Shows Home Care &amp; South Region leading, seasonal dips &amp; growth opportunities

## 📌 Problem Statement
An FMCG company is facing challenges in tracking its overall business performance across different Categories, Regions, Products, and Time Periods.

Management does not have a single view to answer key questions like:
- Are we meeting our Sales Target?
- Which Category / Product is driving maximum sales and profit?
- Which Region is underperforming?
- In which Month / Quarter sales are dropping?

To solve this, I built an interactive **FMCG Sales Analysis Dashboard** in Power BI that gives a 360-degree view of Sales, Profit, Quantity, and Target Achievement.

## 🎯 Business Questions Answered
1. What is the Total Sales, Total Profit, Total Quantity, and Target Achievement %?
2. Are we meeting the Sales Target? What is the gap?
3. How is Sales trending Month-wise? In which months did sales drop?
4. Which Quarter contributed the most to Total Sales?
5. Which Category is the top performer and which is the lowest?
6. Which Region is leading in Sales - South, East, North, or West?
7. Which are the Top 10 Products by Sales?
8. What is the Profit % and is the company maintaining profitability?

## 📊 Key Insights from Dashboard (2024-2025)
- **Total Sales:** 697.67K against a **Target of 704.42K**
- **Achievement %:** 99.04% - Company almost met the target, with a small gap of 6.75K
- **Total Profit:** 280.45K with a healthy **Profit Margin of 40.20%**
- **Total Quantity Sold:** 258K units
- **Top Category:** Home Care (0.23M) is the clear leader, followed by Personal Care (0.16M)
- **Lowest Category:** Snacks (0.06M) - Needs attention / promotion strategy
- **Top Region:** South (186K) is the top region, West (162K) is the lowest
- **Top Product:** Laundry Detergent (0.16M) is the best-selling product
- **Quarterly Trend:** Sales are almost equally distributed across all 4 quarters (23% - 25% each), showing stable demand
- **Monthly Trend:** Sales dipped in May (50K) and October (48K), peaked in December (68K) - Indicates seasonality / festive demand

## 🛠️ Tools & Technologies Used
- **Power BI Desktop** - Dashboard Creation & Data Modelling
- **Power Query** - Data Cleaning & Transformation
- **DAX** - Measures & KPIs
- **Excel / CSV** - Source Data

## 🧮 Key DAX Measures Created
Total Sales = SUM(Sales[Sales_Amount])
Total Profit = SUM(Sales[Profit])
Total Qty = SUM(Sales[Quantity])
Total Sales Target = SUM(Target[Target_Amount])
Ach % = DIVIDE([Total Sales], [Total Sales Target])
Profit % = DIVIDE([Total Profit], [Total Sales])
