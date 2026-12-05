# 📈 Analysis of Sales Performance and Profit Trends
A Power BI report built to explore sales and profit by sales rep, shift, price and weekday.

## 📝 Short Description / Purpose
This dashboard analyzes 88 sales records from July–August 2022 to compare performance and spot profit trends. It is intended for sales managers, business owners and data analysts.

## 🛠️ Tech Stack
- 📊 **Power BI Desktop**: report and visuals
- 📗 **Excel**: dataset
- 📁 **Files**: `.pbix` (report), `.xlsx` (data), `.png` (preview)

## 🗂️ Data Source
Sales data in Excel: 88 records, 9 columns (date, sales rep, shift, cost price, selling price, quantity sold, sales value, per-unit profit, weekday).

## ✨ Features / Highlights

### • Business Problem
Managers need to know which reps, shifts and days perform best to plan targets and staffing.

### • Goal of the Dashboard
Compare sales and profit in one view.

### • Walkthrough of Key Visuals
| Visual | Finding |
|---|---|
| Card: total sales value | 5.65M |
| Column: sales by rep | Jacob 2.86M, Ben 2.79M |
| Column: sales by shift | Day 2.90M, Night 2.75M |
| Scatter: profit vs selling price | Wide spread of profit across prices |
| Donut and bar: per-unit profit summed by rep | Jacob 5.67K (51.6%), Ben 5.31K (48.4%) |
| Gauge: per-unit profit | Average 124.83, maximum 198.99 |
| Column: sales by weekday (1 = Monday) | Monday and Tuesday highest (about 1.26M and 1.25M), Wednesday lowest (0.98M) |

### • Business Impact & Insights
- Both reps perform closely, with Jacob slightly ahead
- Review Wednesday and Thursday sales to find ways to lift them
- Day shift sells slightly more, while night shift has a higher summed per-unit profit (5.64K vs 5.35K)
- Total profit (per-unit profit × quantity) is 542,125: Jacob 286,668, Ben 255,457

## 📸 Screenshots / Demo
<img width="1600" height="900" alt="Analysis of Sales Performance and Profit Trends dashboard" src="https://github.com/user-attachments/assets/f9a8da94-929f-48fd-8d56-3a505993ad41" />


## 🖥️ How to View
1. Download the `.pbix` file
2. Open it in Power BI Desktop
