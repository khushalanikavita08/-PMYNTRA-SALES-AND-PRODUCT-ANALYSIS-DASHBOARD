# MYNTRA-SALES-AND-PRODUCT-ANALYSIS-DASHBOARD
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6A1B9A,50:D6007F,100:FF6F1A&height=260&section=header&text=MYNTRA%20SALES%20%26%20PRODUCT%20ANALYTICS&fontSize=44&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Power%20BI%20Executive%20Dashboard%20%7C%20Project%20PR2&descSize=20&descAlignY=58" alt="Myntra Sales and Product Analytics banner" width="100%"/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=D6007F&center=true&vCenter=true&width=700&lines=Turning+Myntra+orders+into+insights+%F0%9F%9B%8D%EF%B8%8F;Revenue+%E2%80%A2+Orders+%E2%80%A2+Brands+%E2%80%A2+City+Tiers;3+Pages+%E2%80%A2+Interactive+Slicers+%E2%80%A2+Custom+Theme" alt="Typing animation"/></a>

<br/>

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-6A1B9A?style=for-the-badge)
![Data Modeling](https://img.shields.io/badge/Data-Modeling-D6007F?style=for-the-badge)
![Pages](https://img.shields.io/badge/Report%20Pages-3-FF6F1A?style=for-the-badge)
![Slicers](https://img.shields.io/badge/Interactive-Slicers-780AED?style=for-the-badge)
![Data As Of](https://img.shields.io/badge/Data%20as%20of-09--Dec--2026-1A0B3B?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-2E7D32?style=for-the-badge)

**🛍️ A 3-page, fully interactive Power BI report that explores Myntra's orders, revenue, products and inventory.**

[🏠 Overview](#-project-overview) • [🎞️ Sample Output](#️-sample-output) • [📑 Report Pages](#-report-pages) • [🗂️ Data Model](#️-data-model) • [🎨 Theme](#-design-theme) • [⚙️ How to Open](#️-how-to-open)

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6A1B9A,50:D6007F,100:FF6F1A&height=70&section=header&text=PROJECT%20OVERVIEW&fontSize=30&fontColor=ffffff&fontAlignY=52" alt="PROJECT OVERVIEW" width="100%"/>

## 🌟 Project Overview

**Myntra Sales & Product Analysis (PR2)** is a Power BI project that turns raw Myntra order data into a clean, easy-to-read executive dashboard. A decision-maker can open the report and quickly answer questions such as:

- 💰 How much **revenue** are we making and how many **orders** are coming in?
- 🏷️ Which **brands** and **categories** drive the most orders?
- 🏙️ How do **City Tiers** (Tier 1 / 2 / 3) compare in orders and revenue?
- 📦 Which **products** sell the most, and how is **inventory** spread across sizes?
- 🚚 What is the split of orders by **Order Status**?

The report has a custom home page, a left navigation look, a gradient header and a purple-pink-orange colour theme inspired by Myntra's brand identity.

> ✨ **Highlights:** custom home page with navigation buttons • KPI cards • area, bar, column and donut charts • product table • Brand, Category and City Tier slicers • consistent branded theme

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6A1B9A,50:D6007F,100:FF6F1A&height=70&section=header&text=SAMPLE%20OUTPUT&fontSize=30&fontColor=ffffff&fontAlignY=52" alt="SAMPLE OUTPUT" width="100%"/>

## 🎞️ Sample Output

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6A1B9A,50:D6007F,100:FF6F1A&height=56&section=header&text=HOME%20PAGE&fontSize=24&fontColor=ffffff&fontAlignY=52" alt="HOME PAGE" width="100%"/>

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6A1B9A,50:D6007F,100:FF6F1A&height=56&section=header&text=SALES%20OVERVIEW&fontSize=24&fontColor=ffffff&fontAlignY=52" alt="SALES OVERVIEW" width="100%"/>

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6A1B9A,50:D6007F,100:FF6F1A&height=56&section=header&text=PRODUCT%20ANALYSIS&fontSize=24&fontColor=ffffff&fontAlignY=52" alt="PRODUCT ANALYSIS" width="100%"/>

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6A1B9A,50:D6007F,100:FF6F1A&height=70&section=header&text=REPORT%20PAGES&fontSize=30&fontColor=ffffff&fontAlignY=52" alt="REPORT PAGES" width="100%"/>

## 📑 Report Pages

### 🧭 Navigation Map

```mermaid
flowchart LR
    H([🏠 HOME PAGE]):::home --> S([📊 SALES OVERVIEW]):::sales
    H --> P([📦 PRODUCT ANALYSIS]):::prod
    S <--> P
    classDef home fill:#1A0B3B,stroke:#D6007F,stroke-width:2px,color:#ffffff
    classDef sales fill:#6A1B9A,stroke:#D6007F,stroke-width:2px,color:#ffffff
    classDef prod fill:#D6007F,stroke:#FF6F1A,stroke-width:2px,color:#ffffff
```

<br/>

### 🏠 Page 1 — HOME PAGE

The landing page of the report. It works as a menu: a branded header, KPI cards at the top and two big navigation cards.

| Element | Details |
|---|---|
| 🎯 KPI cards | **Total Revenue** and **Total Orders** |
| 🔘 Navigation buttons | **Open Report →** for *Sales Overview* and *Product Analysis* |
| 🕒 Header | Title, *Home | Executive Dashboard* and the **Data as of** date |
| 🎨 Background | Custom designed image with the project's gradient theme |

<br/>

### 📊 Page 2 — SALES OVERVIEW

Focused on **how much is selling** and **where it is selling**.

| Visual | Type | Fields used |
|---|---|---|
| Total Orders | KPI card | `Total Orders` |
| Total Revenue | KPI card | `Revenue Cr` |
| Orders trend by month | Area chart | `Order_Date` (Month) × `Total Orders` |
| Revenue trend by month | Area chart | `Order Date Corrected` (Month) × `Total Revenue` |
| Orders by Category | Clustered column chart | `Category` × `Total Orders` |
| Orders by Brand | Clustered bar chart | `Brand_Name` × `Total Orders` |
| Total Orders by City Tier | Donut chart | `City_Tier` × `Total Orders` |
| Filters | Slicers | `Brand_Name`, `Category`, `City_Tier` |
| Navigation | Button | **PAGE 2** → Product Analysis |

<br/>

### 📦 Page 3 — PRODUCT ANALYSIS

Focused on **what is selling** and **what is in stock**.

| Visual | Type | Fields used |
|---|---|---|
| Total Products | Donut chart | `Category` × `Total Products` |
| Total Inventory | Clustered column chart | `size` × Sum of `inventory` |
| Total Revenue by City Tier | Clustered column chart | `City_Tier` × `Total Revenue` |
| Revenue by Brand | Clustered bar chart | `Brand_Name` × `Total Revenue` |
| Total Orders by Order Status | Donut chart | `Order_Status` × `Total Orders` |
| Product details | Table | `Product_Name`, `Brand_Name`, `Category`, `Total Orders`, `Total Revenue` |
| Navigation | Button | Back to Sales Overview |

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6A1B9A,50:D6007F,100:FF6F1A&height=70&section=header&text=DATA%20MODEL&fontSize=30&fontColor=ffffff&fontAlignY=52" alt="DATA MODEL" width="100%"/>

## 🗂️ Data Model

| Table | What it holds |
|---|---|
| 🧾 `myntra_orders_master` | Main fact table: orders with brand, category, city tier, order date, order status and revenue |
| 🛒 `myntra_product_catalog` | Product details: product name, brand and category |
| 📏 `size_inventory` | Inventory available for each product size |
| 🎉 `myntra_festive_orders` | Festive-season orders |
| ☀️ `myntra_summer_orders` | Summer-season orders |
| ❄️ `myntra_winter_orders` | Winter-season orders |

### 🧮 Key Measures

| Measure | Purpose |
|---|---|
| `Total Orders` | Counts the orders for the current filter selection |
| `Total Revenue` | Total sales value for the current filter selection |
| `Revenue Cr` | Revenue shown in **crores** for the KPI card |
| `Total Products` | Number of products in the catalog |

> 🧹 **Data preparation:** a corrected order-date column (`Order Date Corrected`) is used for the revenue trend and a date hierarchy (Year / Quarter / Month / Day) powers the monthly charts.

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6A1B9A,50:D6007F,100:FF6F1A&height=70&section=header&text=DESIGN%20THEME&fontSize=30&fontColor=ffffff&fontAlignY=52" alt="DESIGN THEME" width="100%"/>

## 🎨 Design Theme

The whole report follows one **purple → magenta → orange** gradient inspired by Myntra's brand look, with a deep navy navigation panel and clean white work area.

| Colour | Hex | Used for |
|---|---|---|
| Royal Purple | ![#6A1B9A](https://img.shields.io/badge/-#6A1B9A-6A1B9A?style=for-the-badge) | Gradient start, Sales Overview accents |
| Electric Violet | ![#780AED](https://img.shields.io/badge/-#780AED-780AED?style=for-the-badge) | Active page button, KPI highlights |
| Myntra Magenta | ![#D6007F](https://img.shields.io/badge/-#D6007F-D6007F?style=for-the-badge) | Main brand colour, headings, buttons |
| Sunset Orange | ![#FF6F1A](https://img.shields.io/badge/-#FF6F1A-FF6F1A?style=for-the-badge) | Gradient end, Product Analysis accents |
| Midnight Navy | ![#1A0B3B](https://img.shields.io/badge/-#1A0B3B-1A0B3B?style=for-the-badge) | Navigation panel and footer |
| Fresh Green | ![#2E7D32](https://img.shields.io/badge/-#2E7D32-2E7D32?style=for-the-badge) | Accent stripe on the home KPI card |

**Design choices**
- 🖼️ Full-page custom backgrounds (1920 × 1080) with a gradient header and left navigation look
- 🔘 Buttons and icons made to match the theme on every page
- 📐 Same layout on both report pages, so users never feel lost
- 🕒 **Data as of** date shown in the header

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6A1B9A,50:D6007F,100:FF6F1A&height=70&section=header&text=HOW%20TO%20OPEN&fontSize=30&fontColor=ffffff&fontAlignY=52" alt="HOW TO OPEN" width="100%"/>

## ⚙️ How to Open

1. 📥 Download **`Myntra_Sales_Product_Analysis_PR2_POWER_BI.pbix`** from this repository.
2. 💻 Open it in **Power BI Desktop** (use the latest version, because the file uses the newer report format).
3. 🔄 If asked, click **Refresh** to load the data.
4. 🏠 Start from the **HOME PAGE** and use the **Open Report →** buttons to move between pages.
5. 🎛️ Use the **Brand, Category and City Tier** slicers to filter the dashboard.

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6A1B9A,50:D6007F,100:FF6F1A&height=70&section=header&text=INSIGHTS%20YOU%20CAN%20EXPLORE&fontSize=30&fontColor=ffffff&fontAlignY=52" alt="INSIGHTS YOU CAN EXPLORE" width="100%"/>

## 🔍 Insights You Can Explore

- 📈 Month-by-month trend of orders and revenue
- 🏆 Top brands by orders and by revenue
- 🗺️ Which city tier contributes the most to revenue
- 👗 Category-wise order share
- 📏 Which sizes hold the most inventory
- 🚚 Share of delivered, cancelled and other order statuses
- 🎉 Festive vs summer vs winter order behaviour

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6A1B9A,50:D6007F,100:FF6F1A&height=70&section=header&text=PROJECT%20STRUCTURE&fontSize=30&fontColor=ffffff&fontAlignY=52" alt="PROJECT STRUCTURE" width="100%"/>

## 📁 Project Structure

```text
📦 Myntra-Sales-Product-Analysis-PR2
 ┣ 📄 Myntra_Sales_Product_Analysis_PR2_POWER_BI.pbix
 ┣ 📁 images
 ┃ ┣ 🖼️ home_page.png
 ┃ ┣ 🖼️ sales_overview.png
 ┃ ┗ 🖼️ product_analysis.png
 ┗ 📄 README.md
```

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6A1B9A,50:D6007F,100:FF6F1A&height=70&section=header&text=TOOLS%20%26%20SKILLS&fontSize=30&fontColor=ffffff&fontAlignY=52" alt="TOOLS & SKILLS" width="100%"/>

## 🧰 Tools & Skills Used

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboards-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-6A1B9A?style=flat-square)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Cleaning-D6007F?style=flat-square)
![Data Modeling](https://img.shields.io/badge/Data%20Modeling-Relationships-FF6F1A?style=flat-square)
![UI/UX](https://img.shields.io/badge/Report%20Design-Custom%20Theme-780AED?style=flat-square)

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6A1B9A,50:D6007F,100:FF6F1A&height=70&section=header&text=FUTURE%20SCOPE&fontSize=30&fontColor=ffffff&fontAlignY=52" alt="FUTURE SCOPE" width="100%"/>

## 🚀 Future Scope

- [ ] Add drill-through from brand to product details
- [ ] Add year-over-year and month-over-month growth cards
- [ ] Add a profit / discount analysis page
- [ ] Publish to Power BI Service with scheduled refresh
- [ ] Add mobile layout for the report

<br/>

<div align="center">

### 👩‍💻 Created by **Kavita Khushalani**

![Made with Power BI](https://img.shields.io/badge/Made%20with-Power%20BI-D6007F?style=for-the-badge&logo=powerbi&logoColor=white)
![Project](https://img.shields.io/badge/Project-PR2-FF6F1A?style=for-the-badge)

⭐ *If you liked this project, don't forget to give it a star!* ⭐

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6A1B9A,50:D6007F,100:FF6F1A&height=120&section=footer" alt="footer" width="100%"/>

</div>
