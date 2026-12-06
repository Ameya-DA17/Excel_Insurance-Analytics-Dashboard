# 🛡️ Insurance Sales Performance Analytics — Power BI

An interactive Power BI dashboard tracking the **sales performance of an insurance brokerage**: how account executives are doing against targets for **new business, cross-sell and renewals**, how much of that has been **invoiced**, and what sits in the **sales pipeline**. Built from 7,000+ records across 6 source tables (brokerage, fees, invoices, meetings, opportunities, individual budgets).

**Tools:** Power BI (Power Query, data modelling, DAX measures, bookmarks & page navigation) · Excel (source data)

---

## 📊 Dashboard

![Insurance dashboard demo](PowerBI-Dashboard/Insurance_Dashboard_Demo.gif)

📥 [Power BI file (.pbix)](PowerBI-Dashboard/Insurance_Analytics_Dashboard.pbix) · 🎥 [Full walkthrough video](PowerBI-Dashboard/Insurance_Dashboard_Walkthrough.mp4)

**Report pages:** Home · Dashboard · KPI 1–6 (one deep-dive page per KPI) · Cards (all headline numbers), with year (2019/2020) and income-class (Cross Sell / New / Renewal) filters on every page.

---

## 🎯 Business questions & KPIs

| KPI | Question | Visual |
|---|---|---|
| 1 | How many invoices has each account executive raised, by income class? | Stacked bar |
| 2 | How has meeting activity changed year on year? | Table |
| 3 | How do placed and invoiced amounts compare with targets for Cross Sell, New and Renewal? | KPI cards + clustered column |
| 4 | How is pipeline revenue spread across opportunity stages? | Funnel |
| 5 | Which account executives hold the most client meetings? | Column |
| 6 | Which are the top 4 open opportunities by revenue? | Donut |

**DAX measures** calculate placed and invoice achievement % for each income class against targets from the individual budgets table.

---

## 📌 Headline numbers

| | Cross Sell | New | Renewal |
|---|---|---|---|
| **Placed achievement** (vs target) | 64.94% | 17.95% | **150.23%** |
| **Invoice achievement** (vs target) | 14.21% | 2.90% | 66.92% |

**Sales pipeline:** ~6.9M across 3 stages · **Meetings:** 34 (3 in 2019 → 31 in 2020) · **Policies:** 730 active, 217 inactive

---

## 💡 Key insights

- **Renewals are the strength:** placed renewals reached **150% of target**, while **new business reached only 18%** — the team retains clients well but struggles to win new ones.
- **Invoicing lags far behind placement:** cross-sell is 65% placed but only 14% invoiced, and new business is 18% placed vs 3% invoiced — revenue is being won but not billed.
- **Heavy dependence on one executive:** **Divya Dhingra raised 63 invoices** (58 renewal, 5 cross-sell) — as many as the next two executives combined (Ankita Shah 36, Vidit Shah 27).
- **Pipeline is stuck at the first stage:** **5.92M of ~6.9M (86%) is still in "Qualify Opportunity"**, with only 0.90M in Negotiate and 0.06M in Propose Solution.
- **Top 4 open opportunities total ~1.65M** — Fire (500K) is the largest, followed by EL-Group Mediclaim and DB-Mega Policy (400K each) and CVP GMC (350K).
- **Meeting activity jumped 10×** from 3 meetings in 2019 to 31 in 2020; Abhinav Shivam held the most (7).

---

## ✅ Recommendations

1. **Fix the invoicing gap first** — set up invoice follow-ups for placed cross-sell and new business; it's the fastest way to turn achieved sales into revenue.
2. **Focus new-business effort** using the renewal team's approach, and set separate new-business targets per executive.
3. **Spread the renewal workload** so revenue doesn't depend on a single executive.
4. **Push qualified opportunities forward** with stage deadlines — 86% of pipeline value hasn't reached negotiation.
5. **Keep up the 2020 meeting cadence** and track meetings against invoices to see which activity converts.

---

## 📁 Project structure

```
├── PowerBI-Dashboard/
│   ├── Insurance_Analytics_Dashboard.pbix
│   ├── Insurance_Dashboard_Demo.gif
│   └── Insurance_Dashboard_Walkthrough.mp4
└── README.md
```

---

👤 **Ameya Vaidya** — Data Analyst · [LinkedIn](https://www.linkedin.com/in/vaidya-ameya) · [GitHub](https://github.com/Ameya-DA17)
