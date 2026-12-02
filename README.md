<div align="center">

# 🛒 Superstore Sales Analysis Dashboard

### An interactive Power BI dashboard turning retail transaction data into clear, actionable business insights

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Data%20Analysis-4CAF50?style=for-the-badge)
![CSV](https://img.shields.io/badge/Data-CSV-lightgrey?style=for-the-badge)

</div>

---

## 📑 Table of Contents

- [📌 Project Overview](#-project-overview)
- [🎯 Business Objectives](#-business-objectives)
- [🖼️ Dashboard Preview](#️-dashboard-preview)
- [🔄 Project Workflow](#-project-workflow)
- [📊 Key Metrics (KPIs)](#-key-metrics-kpis)
- [🧩 Dashboard Components](#-dashboard-components)
- [🔍 Key Insights](#-key-insights)
- [🛠️ Tools & Technologies](#️-tools--technologies)
- [📂 Repository Structure](#-repository-structure)
- [🚀 How to Run This Project](#-how-to-run-this-project)
- [💡 Recommendations](#-recommendations)
- [📬 Contact](#-contact)

---

## 📌 Project Overview

This project analyzes the popular **Superstore** retail dataset to uncover sales, profit, and discount patterns across **regions, categories, and sub-categories**. The interactive **Power BI** dashboard lets stakeholders slice performance by **Region** and **Category** and quickly identify what drives revenue and where profit is being lost.

---

## 🎯 Business Objectives

- 💰 Track overall **sales, profit, quantity sold, and average discount**
- 🌍 Compare **regional profitability** to spot strong and weak markets
- 📦 Identify **top-performing product sub-categories**
- 🏷️ Understand how **discounting** impacts profit
- 🎛️ Provide **interactive filters** so decision-makers can explore the data themselves

---

## 🖼️ Dashboard Preview

### 📈 Main Dashboard

![Superstore Sales Analysis Dashboard](images/dashboard-overview.png)

### 🗂️ Detailed Data View (Transaction-Level Table)

![Detailed Data Table](images/data-table-view.png)

---

## 🔄 Project Workflow

```mermaid
flowchart LR
    A[📁 Raw Data<br/>Superstore CSV] --> B[🧹 Data Cleaning<br/>& Transformation<br/>Power Query]
    B --> C[🧮 Data Modeling<br/>& DAX Measures]
    C --> D[📊 Visualization<br/>Power BI Report]
    D --> E[🎛️ Interactive Filters<br/>Region & Category]
    E --> F[💡 Insights &<br/>Recommendations]

    style A fill:#FFF3CD,stroke:#F2C811,color:#000
    style B fill:#D1ECF1,stroke:#0C5460,color:#000
    style C fill:#D4EDDA,stroke:#155724,color:#000
    style D fill:#CCE5FF,stroke:#004085,color:#000
    style E fill:#E2D9F3,stroke:#6f42c1,color:#000
    style F fill:#F8D7DA,stroke:#721C24,color:#000
```

---

## 📊 Key Metrics (KPIs)

| 📌 Metric | 💵 Value |
|-----------|---------|
| 💰 **Total Sales** | 368.13K |
| 📈 **Total Profit** | 45.80K |
| 📦 **Total Quantity Sold** | ~6K units |
| 🏷️ **Average Discount** | 16.47% |

---

## 🧩 Dashboard Components

| 🧱 Visual | 📝 What It Shows |
|-----------|------------------|
| 🔢 **KPI Cards** | Total Profit, Total Quantity, Total Sales, Average Discount |
| 🎛️ **Slicers** | Filter the whole dashboard by **Region** and **Category** |
| 📊 **Total Sales by Category** | Sales comparison across Technology, Furniture, Office Supplies |
| 🌍 **Total Profit by Region** | Profit performance across East, West, South, Central |
| 🏆 **Top 5 Sub-Categories by Sales** | Best-selling sub-categories ranked by revenue |
| 📉 **Sum of Sales** | Overall sales total for quick reference |
| 🗂️ **Detail Table** | Order-level drill-down with Sales, Quantity, Discount, and Profit |

---

## 🔍 Key Insights

### 🏷️ Sales by Category
- 💻 **Technology** leads in sales (~0.14M), followed by 🪑 **Furniture** (~0.12M) and 📎 **Office Supplies** (~0.10M).

### 🌍 Profit by Region
- 🥇 **East** and **West** are the top profit contributors (~15K each).
- 🥉 **South** follows (~10K), while **Central** is the weakest (~6K).

### 🏆 Top 5 Sub-Categories by Sales

| Rank | Sub-Category | Sales |
|:----:|--------------|------:|
| 🥇 1 | Chairs | 51K |
| 🥈 2 | Phones | 41K |
| 🥉 3 | Machines | 40K |
| 4 | Tables | 35K |
| 5 | Copiers | 30K |

### ⚠️ Discount Impact
- The transaction-level view shows that **higher discounts frequently coincide with negative profit** (for example, orders with 20%–80% discounts on Tables and other items show losses).
- A **16.47% average discount** suggests there is room to tighten discount policy.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| 📊 **Microsoft Power BI Desktop** | Dashboard design & visualization |
| 🧮 **DAX** | Calculated measures (Total Sales, Profit, Avg Discount, etc.) |
| 🔧 **Power Query** | Data cleaning & transformation |
| 📄 **CSV** | Source dataset (Sample Superstore) |

---

## 📂 Repository Structure

```text
📦 Superstore-Sales-Analysis
 ┣ 📁 images
 ┃ ┣ 🖼️ dashboard-overview.png
 ┃ ┗ 🖼️ data-table-view.png
 ┣ 📄 Sample - Superstore.csv
 ┣ 📊 Superstore_sales_analysis_dashboard.pbix
 ┗ 📝 README.md
```

---

## 🚀 How to Run This Project

1. 📥 **Clone** or download this repository
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. 💻 Install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (free)
3. 📂 Open `Superstore_sales_analysis_dashboard.pbix`
4. 🔄 If prompted, update the data source path to point to `Sample - Superstore.csv`
5. 🎛️ Use the **Region** and **Category** slicers to explore the data

---

## 💡 Recommendations

- 🎯 **Review discount strategy** – deep discounts are linked to negative-profit orders; consider caps on discounting for low-margin products.
- 🌍 **Investigate the Central region** – it has the lowest profit; examine pricing, shipping, and product mix.
- 🚀 **Double down on top sub-categories** – Chairs, Phones, and Machines drive the most revenue.
- 📈 **Grow Technology sales** – the top category by revenue offers the strongest upside.

---

## 📬 Contact

**👤 Your Name**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/your-profile)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/your-username)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:your.email@example.com)

---

<div align="center">

⭐ **If you found this project helpful, please consider giving it a star!** ⭐

</div>
