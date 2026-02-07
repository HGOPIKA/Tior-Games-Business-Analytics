# Tior Games: Strategic Business Analytics & Data Warehousing

## 🎮 Project Overview
This project focuses on extracting actionable business intelligence from the "League of Fun" (LoF) World Championship data warehouse (hosted on AWS Hive). The goal was to provide data-driven recommendations to the Board of Executives to improve player experience and company profitability.

## 🛠️ Tech Stack
- **Database:** Microsoft SQL Server (T-SQL)
- **Environment:** AWS Hive (Data Warehouse)
- **Concepts:** OLAP, Snowflake Schema, ETL, ROI Analysis, Anomaly Detection

## 📈 Key Analysis Performed
1. **Operational Performance:** Used **Window Functions (LAG, RANK)** to calculate Year-over-Year (YoY) growth and attendance trends.
2. **Engagement Metrics:** Smooth short-term data fluctuations using **Moving Averages** to understand long-term player behavior.
3. **Financial Analytics:** Calculated **Cumulative Totals** for refunds and **ROI Rankings** for marketing promotions to optimize budget allocation.
4. **Statistical Anomaly Detection:** Utilized **CTEs and Standard Deviation** to identify "Unexpected Sales" patterns in the Japanese market.

## 🏗️ Schema Enhancement
Proposed a more granular Snowflake Schema by integrating:
- **WeatherDim:** Correlating environmental factors with physical event attendance.
- **MarketingChannelDim:** Identifying the most effective channels (Social Media vs. Traditional) for ticket sales.

## 🔗 Data Enrichment
Drafted a strategy to integrate the **Twitch.tv API** to correlate live-streaming sentiment and viewership with in-game micro-transactions.
