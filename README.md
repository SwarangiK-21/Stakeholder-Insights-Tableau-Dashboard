# 📈 Stakeholder Insights and Performance Dashboard — Tableau

**A single-page Tableau dashboard for an insurance business: premiums over time, value created by each insurer channel, shareholding, cost ratio vs profitability, profitability by city and policy tenure, and assets under management.**

![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)
![Dashboard design](https://img.shields.io/badge/Dashboard-KPIs%20%2B%20filters-1F77B4?style=flat-square)

![Stakeholder Insights and Performance Dashboard](TABLEAU/dashboard.jpeg)

---

## 📌 Problem statement

Stakeholders, insurers and internal teams need one view of premium trends, profitability and asset distribution, instead of separate reports, to make data-driven decisions.

## 🎯 Objectives

The dashboard was built against a written requirements brief ([TABLEAU/requirements_brief.jpg](TABLEAU/requirements_brief.jpg)) covering charts, KPIs, filters, interactivity and PDF export.

---

## ✨ What the dashboard contains

**KPI cards** (values as shown in the screenshot)

| KPI | Value |
|---|---|
| Highest value created by a single insurer | 49.2M |
| Equity value created (assets under management = Equity) | 230.8B |
| Average age of stakeholders | 34.45 |
| Total premium | 245.9B |

**Charts**

- **Value created by insurer channel** — bancassurance, partner branches, brokers, corporate agents, employees and others.
- **Premiums over time** — stacked bars for 2014–2024.
- **Shareholding distribution** — promoters, retail, DII and FII.
- **Cost ratio vs profitability** — opex and commission ratios against net worth and profit after tax.
- **Profitability by city and policy tenure** — highlight table across cities (Ahmedabad, Mumbai, Bangalore, Pune, Goa…) and tenure bands.
- **Assets under management by stakeholder group.**

**Filters and interactivity**

- Filters for profitability, premium, date, gender, stakeholder, assets under management and city.
- Charts act as filters for each other; tooltips on hover.
- A **Download PDF** button on the dashboard.

---

## 🛠️ Tools

- **Tableau Desktop** — calculated fields, KPI cards, dashboard actions (filter on click), parameter and range filters, PDF export.

## 📂 Repository contents

```
Stakeholder-Insights-and-Performance-Dashboard-Tableau-/
├── TABLEAU/
│   ├── dashboard.jpeg            # Screenshot of the finished dashboard
│   └── requirements_brief.jpg    # The requirements the dashboard was built against
└── README.md
```

The Tableau workbook (`.twbx`) and the source dataset are not included in this repository.

---

## ⚠️ Limitations

- Only a static screenshot is published, so the interactivity cannot be tried from GitHub.
- The source and nature of the dataset (real or practice data) are not documented here.

## 🔭 Future enhancements

- Publish the workbook to Tableau Public and link it here.
- Add the packaged workbook (`.twbx`) with a practice dataset.
