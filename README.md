# 🍫 Cocoa Analytics — Sales & Profitability Dashboard

> **Period:** January 2023 – October 2024  
> **Scope:** All regions, teams, and product categories  
> **Tool:** Power BI (exported as PDF)

---

## 📋 Table of Contents

1. [Project Overview](#1-project-overview)
2. [Step 1 — Summary Dashboard](#2-step-1--summary-dashboard)
3. [Step 2 — Profitability Analysis](#3-step-2--profitability-analysis)
4. [Step 3 — Products Performance](#4-step-3--products-performance)
5. [Step 4 — Teams Analysis](#5-step-4--teams-analysis)
6. [Step 5 — Growth Trends](#6-step-5--growth-trends)
7. [Key Takeaways](#7-key-takeaways)

---

## 1. Project Overview

The **Cocoa Analytics Dashboard** is a multi-page sales and profitability report built to track business performance across regions, teams, and product categories over a 22-month period. The dashboard is structured into five focused views:

| Page | Focus |
|------|-------|
| Summary | High-level KPIs, revenue trend, shipment status, and regional breakdown |
| Profitability | Per-box economics, monthly profit trend, category margins, and team margins |
| Products | Top-performing products by revenue and profit margin |
| Teams | Team-level revenue, cost, profit, and revenue share |
| Growth % | Month-over-month revenue and profit growth volatility |

---

## 2. Step 1 — Summary Dashboard

![Summary Dashboard](page-1.jpg)

### What this page shows

The **Summary** page is the entry point of the dashboard and provides a bird's-eye view of overall business health.

### 📊 KPI Cards (Top Row)

| Metric | Value | Description |
|--------|-------|-------------|
| **Total Revenue** | $44.69M | All sales across all regions and teams |
| **Total Cost** | $24.5M | Calculated as Boxes × Cost per box |
| **Gross Profit** | $20.2M | Revenue minus total cost |
| **Profit Margin** | 45.29% | Blended margin across all products and teams |

### 📈 Monthly Revenue vs Cost vs Profit (Line Chart)

- Tracks three metrics month by month: **Total Sales**, **Total Cost**, and **Profit**
- Revenue consistently hovers between **$2M–$4M per month**
- The gap between revenue and cost remains relatively stable, indicating **consistent margin control**
- No dramatic cost spikes were observed, suggesting stable procurement

### 🥧 Revenue by Region (Donut Chart)

| Region | Share |
|--------|-------|
| **APAC** | 52.8% |
| Americas | 23.62% |
| Europe | 23.59% |

> **APAC dominates** with more than half of total revenue, while Americas and Europe are nearly equal in contribution.

### 📦 Shipment Status (Bar Chart)

| Status | Count |
|--------|-------|
| Delivered | 6,400 |
| Shipped | 800 |
| Placed | 400 |
| Cancelled | 400 |

> A **fulfillment rate of ~82%** (Delivered out of total) is strong. Cancellations are low at ~5%.

---

## 3. Step 2 — Profitability Analysis

![Profitability Dashboard](page-2.jpg)

### What this page shows

The **Profitability** page drills down into per-unit economics, monthly profit trends, and margin by category and team.

### 📊 Per-Box KPIs

| Metric | Value |
|--------|-------|
| Revenue per Box | $11.81 |
| Cost per Box | $6.46 |
| **Profit per Box** | **$5.35** |
| Total Boxes Sold | ~4 Million |

> The **per-box profit of $5.35** on $11.81 revenue gives a **unit margin of ~45%**, which aligns with the overall blended margin.

### 📈 Monthly Profit Trend (Bar + Line Chart)

- **Profit bars** show monthly absolute profit amounts
- **Revenue line** overlays the trend for context
- Peak profit months align with peak revenue months (notably **July and February**)
- Some months show lower profit despite steady revenue, pointing to **cost fluctuations**

### 🏷️ Margin by Category (Pie Chart)

| Category | Profit Margin |
|----------|--------------|
| **Bites** | **65.33%** ✅ Best |
| Other | 42.57% |
| Bars | 35.64% ⚠️ Lowest |

> **Bites are the most profitable category** by a wide margin. Bars have the lowest margin, suggesting higher production costs or lower pricing power.

### 📊 Cost vs Profit Split by Category (Stacked Bar)

| Category | Total Cost | Profit |
|----------|-----------|--------|
| Bars | $14M | $8M |
| Other | $6M | $4M |
| Bites | $4M | $8M |

> Even though **Bars** generate the most absolute profit ($8M), they also carry the **highest cost** ($14M). **Bites** generate the same profit ($8M) at only $4M in cost — making them far more efficient.

### 👥 Profit Margin % by Team (Treemap)

| Team | Margin |
|------|--------|
| Jucies | 45.75% |
| Yummies | 45.59% |
| Delish | 45.02% |
| Tempo | 44.37% |

> All four teams operate within a **narrow 1.4% margin band**, indicating consistent operational efficiency across teams.

---

## 4. Step 3 — Products Performance

![Products Dashboard](page-3.jpg)

### What this page shows

The **Products** page highlights which individual products drive the most revenue and which deliver the best profit margins.

### 🏆 Top Products by Profit Margin

| Rank | Product | Profit Margin |
|------|---------|--------------|
| 1 | **Peanut Butter Cubes** | **86.65%** |
| 2 | Orange Choco | 82.11% |
| 3 | 70% Dark Bites | 81.21% |
| 4 | Eclairs | 75.53% |
| 5 | Smooth Silky Salty | 71.80% |
| 6 | Fruit & Nut Bars | 68.03% |
| 7 | Choco Coated Almonds | 62.73% |

> **Peanut Butter Cubes** lead with an exceptional 86.65% margin — nearly double the company average of 45.29%.

### 💰 Top Products by Revenue vs Profit (Side-by-Side Bar Chart)

| Product | Revenue | Profit |
|---------|---------|--------|
| **Peanut Butter Cubes** | ~$3.8M | ~$3M |
| 99% Dark & Pure | ~$2.9M | ~$1.8M |
| Fruit & Nut Bars | ~$2.5M | ~$1.7M |
| Raspberry Choco | ~$3.4M | ~$1.5M |
| Drinking Coco | ~$2.1M | ~$1.4M |
| Milk Bars | ~$2.1M | ~$1.3M |
| Smooth Silky Salty | ~$1.8M | ~$1.3M |

> **Peanut Butter Cubes** is the star product: highest revenue AND highest profit in absolute terms.

### 📦 Total Boxes by Category (Treemap)

- **Bars** account for the largest volume of boxes sold (biggest square)
- **Bites** are second, and **Other** is smallest
- Despite Bars leading in volume, **Bites win on margin efficiency** (as seen in the Profitability page)

---

## 5. Step 4 — Teams Analysis

![Teams Dashboard](page-4.jpg)

### What this page shows

The **Teams** page compares the four sales teams — Delish, Yummies, Jucies, and Tempo — on revenue, cost, profit, and market share.

### 🥇 Team KPI Highlights

| Badge | Team |
|-------|------|
| 🏆 Top Revenue | **Delish** |
| 💰 Top Profit | **Delish** |
| 📈 Best Margin | **Jucies** |
| ⚠️ Lowest Revenue | **Tempo** |

### 📊 Team Revenue, Cost & Profit Breakdown

| Team | Revenue | Cost | Profit |
|------|---------|------|--------|
| **Delish** | $13.5M | $7.4M | $6.1M |
| Yummies | $12.4M | $6.7M | $5.7M |
| Jucies | $12.3M | $6.7M | $5.6M |
| Tempo | $6.4M | $3.6M | $2.8M |

> **Delish** leads in all absolute metrics. **Tempo** is significantly smaller — roughly half the revenue of the next team — suggesting it may be a newer or more regional team.

### 🥧 Team Revenue Share (Pie Chart)

| Team | Share |
|------|-------|
| **Delish** | 30.28% |
| Yummies | 27.74% |
| Jucies | 27.61% |
| Tempo | 14.37% |

> Delish, Yummies, and Jucies are nearly equal in share (~27–30%), while **Tempo contributes only 14%** of total revenue.

---

## 6. Step 5 — Growth Trends

![Growth Dashboard](page-5.jpg)

### What this page shows

The **Growth %** page visualizes month-over-month (MoM) volatility in both revenue and profit growth, helping identify seasonal patterns and anomalies.

### 📈 Month-over-Month Revenue Growth %

| Month | MoM Growth |
|-------|-----------|
| Feb 2023 | +2.63% |
| Mar 2023 | **-49.91%** ⚠️ |
| Apr 2023 | +0.76% |
| May 2023 | +29.41% |
| Jun 2023 | **+37.96%** ✅ |
| Jul 2023 | +13.14% |
| Aug 2023 | -24.11% |
| Sep 2023 | +4.63% |
| Oct 2023 | +25.10% |
| Nov 2023 | +20.28% |
| Dec 2023 | +8.02% |
| Jan 2024 | -25.28% |
| Feb 2024 | +22.31% |
| Mar 2024 | **-51.26%** ⚠️ |
| Apr 2024 | -5.47% |
| May 2024 | +36.35% |
| Jun 2024 | +12.35% |
| Jul 2024 | **+37.44%** ✅ |
| Aug 2024 | -29.15% |
| Sep 2024 | +13.07% |
| Oct 2024 | **-99.24%** ⚠️ |

> **Key observations:**
> - **March** is consistently a low/negative month in both years (Mar 2023: -49.91%, Mar 2024: -51.26%) — likely a seasonal pattern
> - **October 2024 shows -99.24%** which is extreme — likely incomplete data for that month since reporting may have cut off mid-month
> - **June and July** are the strongest growth months consistently

### 📊 MoM Profit Growth % (Waterfall Chart)

- Profit growth follows a **cumulative upward staircase** across most of 2023–2024
- The total cumulative growth index reached **+25** by the end of the period
- Only **October 2024** registered a decline (-1), consistent with the revenue drop
- This indicates that **profit growth has been steadily accumulating** throughout the period despite monthly revenue volatility

---

## 7. Key Takeaways

| Theme | Insight |
|-------|---------|
| 🌏 **Region** | APAC drives 52.8% of revenue — critical market to protect and grow |
| 🍬 **Category** | Bites have the best margin (65%) despite lower volume vs Bars |
| ⭐ **Product** | Peanut Butter Cubes is the star: highest revenue, highest margin (86.65%) |
| 👥 **Team** | Delish leads in revenue & profit; Jucies leads in margin efficiency |
| 📅 **Seasonality** | March is consistently weak; June–July are consistently strong |
| 📦 **Operations** | 82% delivery rate is healthy; cancellations are low at ~5% |
| 📈 **Trend** | Profit has grown cumulatively by +25 units over the period despite revenue swings |

---

*Dashboard built with Power BI | Data period: Jan 2023 – Oct 2024*
