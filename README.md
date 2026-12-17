# 🏦 HDFC Bank Dashboard (Power BI)

> A 3-page Power BI dashboard for a bank. It covers Deposits vs Targets, Loan Portfolio and Branch Performance, using DAX measures, drill-down hierarchies and interactive visuals.

---

## 🎥 Project Experience Video

▶️ **[Click here to watch the project video](https://drive.google.com/file/d/1e9smEC7k-Sf2UJZVcHCsnbrNZQwk2Nnc/view?usp=sharing)**

In this video I explain every page, show the data model and DAX measures, and share what I learned.

---

## 📌 Project Overview

A bank has many numbers: deposits, loans, EMI collection, NPA, branch transactions. Questions like "Are we meeting the deposit target?", "Which loan product has the most exposure?" or "Which branch performs best?" need one connected view.

**HDFC Bank Dashboard** is a Power BI project with three connected report pages. Every KPI, chart and table is driven by DAX measures, so all visuals update together when a filter is changed. Each page uses the same filter bar, a Clear Filters button and a sidebar for page navigation.

The project includes:

- 🧱 Data model with dimension and fact tables
- 🧮 DAX measures (KPIs, achievement %, growth %, NPA %, previous-year comparison)
- 🎛️ Slicers, Clear Filters button and cross-filtering between visuals
- 🗺️ Map, donut, treemap, line, bar and column charts
- 📋 Matrix and scorecard tables with drill-down (Region → Zone → City → Branch)
- 🧭 Sidebar page navigation, custom icons and Key Insights panels
- 🎨 Consistent navy and red banking theme

---

## 🎯 Objectives

1. Track total deposits against the deposit target.
2. Analyse the loan portfolio by product, region and loan status.
3. Measure branch performance by revenue, transactions and target achievement.
4. Compare the current financial year with the previous year in KPI cards.
5. Add slicers, drill-down and cross-filter interactions.
6. Show Key Insights on every page.
7. Apply one consistent theme, icons and navigation.
8. Document the assumptions and limitations of the data.

---

## 📄 Dashboard Pages

### 1️⃣ Deposits vs Targets

**Filters:** Financial Year, Quarter, Month, Region, Zone, Branch, Product Type

| Visual | Fields |
|--------|--------|
| 4 KPI cards | Total Deposits, Deposit Target, Achievement %, YoY Deposit Growth |
| Clustered column chart | Actual deposits vs target (monthly) |
| Line chart | Deposit trend (Year → Quarter → Month drill-down) |
| Donut | Deposits by product type (Savings, Current, Fixed, Salary, Recurring) |
| Map | Geographic deposit distribution |
| Matrix | Deposit performance by branch hierarchy: actual, target, variance, achievement %, YoY growth |
| Key Insights | Target beaten, top product, top regions |

### 2️⃣ Loan Portfolio

**Filters:** Financial Year, Quarter, Region, Zone, Branch, Loan Product

| Visual | Fields |
|--------|--------|
| 4 KPI cards | Total Loan Book, Active Loans, EMI Collection, NPA % |
| Treemap | Loan portfolio by product (₹ Cr and share %) |
| Bar chart | Outstanding loan amount by product |
| Line chart | EMI collection trend (Year → Quarter → Month drill-down) |
| Map | Loan exposure by geography, coloured by NPA % |
| Donut | Loan status: Current, Delayed, NPA, Closed |
| Matrix | Loan portfolio by Region → Zone → Branch: loan book, EMI collection, outstanding, NPA % |
| Key Insights | Loan book growth, top product, top region, NPA improvement |

### 3️⃣ Branch Performance

**Filters:** Financial Year, Quarter, Region, Zone, City, Branch Type

| Visual | Fields |
|--------|--------|
| 4 KPI cards | Total Branches, Total Transactions, Avg Transactions per Branch, Best Performing Branch |
| Map | Branch network performance (total deposits) |
| Bar chart | Revenue by branch hierarchy (Region → Zone → City → Branch drill-down) |
| Line chart | Transactions trend (Year → Quarter → Month → Day drill-down) |
| Donut | Transaction type distribution (UPI, NEFT, IMPS, ATM, Cash, Others) |
| Clustered column chart | Branch type performance: deposits vs loans |
| Scorecard table | Deposits, loans, transactions, target achievement % and rank per branch |
| Key Insights | Deposit growth, UPI share, top branch, top branch type |

---

## 🧮 Key KPIs and Measures

The measures below describe the logic behind each KPI. Please check the names against your own model.

| KPI | Logic |
|-----|-------|
| Total Deposits | Sum of deposit amount (₹ Cr) |
| Deposit Target | Sum of target amount (₹ Cr) |
| Achievement % | `DIVIDE([Total Deposits], [Deposit Target])` |
| Variance | `[Total Deposits] - [Deposit Target]` |
| YoY Deposit Growth | `DIVIDE([Total Deposits] - [Deposits PY], [Deposits PY])` |
| Total Loan Book | Sum of loan amount (₹ Cr) |
| Active Loans | Count of loans that are not closed |
| EMI Collection | Sum of EMI collected (₹ Cr) |
| NPA % | `DIVIDE([NPA Amount], [Total Loan Book])` |
| Total Branches | Distinct count of branches |
| Total Transactions | Count of transactions |
| Avg Transactions per Branch | `DIVIDE([Total Transactions], [Total Branches])` |
| Best Performing Branch | Branch with the highest target achievement % |
| Rank | `RANKX` on target achievement % |

**Previous-year (vs PY) cards** use `VAR` blocks and show the previous value with an up or down arrow, for example `Previous Year: ₹ 2,492 ▲ 14.18%`. A lower NPA % is shown as an improvement.

---

## 💡 Key Observations

**Deposits vs Targets**

- Total deposits are **₹ 2,845 Cr** against a target of **₹ 2,600 Cr**, so the target is beaten by **₹ 245 Cr** (Achievement **109.4%**).
- Deposits grew **14.18%** over the previous year (₹ 2,492 Cr).
- **Savings accounts** have the highest share at **44.2%**, followed by Current (21.6%) and Fixed Deposit (18.3%).
- The **West** and **South** regions are the top performers in deposit mobilisation.

**Loan Portfolio**

- The total loan book is **₹ 4,250 Cr**, up **14.51%** from ₹ 3,712 Cr.
- **Home Loan** is the biggest product at **34.1%** (₹ 1,450 Cr), then Personal Loan at 21.6%.
- **NPA % improved** from 2.56% to **2.10%**.
- About **80.5%** of the loan book is in Current status.
- The **West** region has the highest loan exposure at **₹ 1,250 Cr**.

**Branch Performance**

- The network has **500 branches**, up from 480.
- Total transactions are **1.20 Mn**, up **14.29%**.
- **UPI** is the top transaction type at **35.6%**.
- **Connaught Place Branch** (New Delhi Zone) is the best performing branch at **128.4%** target achievement.
- **Metro** branches lead in both deposits and loans.
- The **North** region earns the highest revenue.

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| 📊 Power BI Desktop | Model, DAX and report design |
| 🧹 Power Query | Loading and shaping the data |
| 🧮 DAX | Measures and calculated columns |
| 🎨 Custom icons (PNG / SVG) | Navigation, KPI and insight icons |
| ☁️ Google Drive | Storing the project video |
| 🐙 GitHub | Hosting the project |

---

## ⚠️ Assumptions & Limitations

- This is a **learning project** built on sample data. The numbers are illustrative and are not real HDFC Bank figures.
- The sample dashboard images were used as the layout reference, so the design and visuals follow them.
- Some totals are different between pages (for example, total deposits on the Branch Performance page are not the same as on the Deposits vs Targets page) because the sample data is not fully reconciled across pages.
- Key Insights text boxes are static and do not change with slicers.
- Map visuals need an internet connection in Power BI.
- Power BI Desktop is needed to open the `.pbix` file.
- The HDFC Bank name and logo belong to HDFC Bank. They are used here only for learning and are not affiliated with or endorsed by the bank.

---

## 📁 Project Structure

```
HDFC-Bank-Dashboard/
│
├── 📄 HDFC_Bank_Dashboard.pbix      → Power BI report (3 pages)
├── 📂 data/                         → Source data files
├── 📂 assets/                       → Icons and logo
├── 📂 screenshots/                  → Page 1 to Page 3 images
└── 📄 README.md                     → Project documentation
```

---

## ▶️ How to Open the Project

1. Download or clone the repository.
2. Install **Power BI Desktop** (free).
3. Open `HDFC_Bank_Dashboard.pbix`.
4. If the data path breaks, go to **Home → Transform data → Data source settings** and point to the `data/` folder.
5. Use the sidebar buttons to move between pages.
6. Click any visual to see cross-filtering, or use drill-down on the line charts, bar charts and matrix tables.

---

## 📚 What I Learned

- How to plan a dashboard with a clear KPI row, charts and insights.
- How `CALCULATE`, `DIVIDE`, `RANKX` and `VAR` make DAX flexible.
- How to compare the current year with the previous year in KPI cards.
- How drill-down hierarchies (Region → Zone → City → Branch) tell a story step by step.
- How slicers, interactions and the Clear Filters button make a dashboard interactive.
- How colour, spacing and icons give a dashboard a professional banking look.

One main lesson: **a good dashboard is not about adding more charts, it is about clear KPIs that answer a real question.**

---

## 📌 Conclusion

This project shows how bank data can become a clear, interactive story. It covers the full flow:

**Load Data → Clean → Model → Write DAX → Visualise → Add Interactions → Summarise**

---

## 👨‍💻 Author

**Shyam Rajgor**

Power BI Learner

Currently learning Power BI, Excel and Google Sheets and building practical skills through hands-on projects.

---

## 🙏 Acknowledgement

This project was created for learning purposes, using sample data and sample dashboard designs.

---

## ⭐ Project Summary

| | |
|---|---|
| **Project** | HDFC Bank Dashboard |
| **Author** | Shyam Rajgor |
| **Tool** | Power BI Desktop |
| **Report Pages** | 3 (Deposits vs Targets, Loan Portfolio, Branch Performance) |
| **Topics** | DAX • KPIs • Slicers • Maps • Matrix • Drill-down • Previous-Year Comparison |
| **Video** | [Watch the project video](https://drive.google.com/file/d/1e9smEC7k-Sf2UJZVcHCsnbrNZQwk2Nnc/view?usp=sharing) |

*Thank you for reviewing my project.*
