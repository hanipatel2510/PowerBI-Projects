<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,12,20&height=170&section=header&text=Superstore%20Sales%20Dashboard&fontSize=38&fontColor=ffffff&desc=Power%20BI-Based%20Retail%20Analytics%20Project&descSize=16&descAlignY=68" alt="Superstore Sales Dashboard banner" width="100%"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TOOL-POWER%20BI-F2C811?style=for-the-badge&labelColor=555555&logo=powerbi&logoColor=white" alt="Tool"/>
  <img src="https://img.shields.io/badge/DOMAIN-RETAIL%20ANALYTICS-2563EB?style=for-the-badge&labelColor=555555" alt="Domain"/>
  <img src="https://img.shields.io/badge/DATASET-SUPERSTORE%20SALES-F59E0B?style=for-the-badge&labelColor=555555" alt="Dataset"/>
  <img src="https://img.shields.io/badge/PAGES-3-8B5CF6?style=for-the-badge&labelColor=555555" alt="Pages"/>
  <img src="https://img.shields.io/badge/STATUS-COMPLETED-16A34A?style=for-the-badge&labelColor=555555" alt="Status"/>
</p>

---

## 🎥 Project Demo

Watch the project demonstration to explore the report pages, KPI cards, charts, slicers and navigation flow.

<p align="center">
  🔗 <b>Project Demo Video:</b> ▶️ <a href="https://drive.google.com/file/d/1uVF5jLZSK00J3Bn-CgQcXUOl4cX5QPNm/view?usp=sharing">Watch on Google Drive</a>
</p>

---

## 📌 Table of Contents

| No. | Section | Description |
|:---:|---|---|
| 1 | 🎥 Project Demo | Video walkthrough of the project |
| 2 | 📖 Project Overview | Introduction to the project |
| 3 | 🎯 Objectives | Goals of the project |
| 4 | 🗂️ Dataset Description | Details of the dataset and its columns |
| 5 | 🧱 Report Structure | The 3 pages of the report |
| 6 | 📸 Screenshots | Screenshots of the Home, Dashboard and Order Details pages |
| 7 | 📈 Key KPIs | The 4 KPI cards |
| 8 | 📊 Visualizations Used | Charts, cards and table used in the report |
| 9 | 🎛️ Slicers & Interactivity | Region and Category slicers |
| 10 | 🧭 Navigation Design | How users move between pages |
| 11 | 💡 Key Insights | Insights drawn from the dashboard |
| 12 | 🛠️ Skills Demonstrated | Skills applied in this project |
| 13 | ▶️ How to Open This Project | Steps to open the file |
| 14 | 📁 Repository Structure | Folder and file layout |
| 15 | 🚀 Future Improvements | Planned enhancements |

---

## 📖 Project Overview

**Superstore Sales Dashboard** is an interactive business intelligence report built in **Microsoft Power BI Desktop** using the popular **Sample – Superstore** retail dataset.

The report turns raw order-level data into a clean, easy-to-read dashboard that helps a business user quickly answer questions like:

- How much **revenue** and **profit** is the store generating?
- Which **region** is performing best, and which one is lagging?
- Which **product category** contributes the most to sales?
- How much **discount** is being given on average, and what is its effect on profit?
- What does an individual **order** look like (customer, category, sub-category, sales, quantity, profit)?

The project has **3 report pages** connected through navigation buttons, so the report feels like a small application rather than a single static chart sheet.


---

## 🎯 Objectives

- Import and prepare the **Superstore Sales** dataset in Power BI.
- Design a professional **landing (Home) page** with navigation.
- Build a **dashboard page** with KPI cards, charts and slicers.
- Build an **order details page** with a drill-down table for transaction-level analysis.
- Apply consistent **colors, fonts and layout** so the report looks clean and presentable.
- Make the report **interactive** using slicers and cross-filtering.

---

## 🗂️ Dataset Description

| Item | Details |
|---|---|
| **Dataset Name** | Sample – Superstore |
| **Type** | Retail / e-commerce order data |
| **Granularity** | One row per order line item |
| **Source** | 🔗 [Kaggle – Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) 

### Columns Used in the Report

| Column | Description |
|---|---|
| `Order ID` | Unique identifier of each order |
| `Order Date` | Date on which the order was placed (used with Year → Quarter → Month → Day hierarchy) |
| `Customer Name` | Name of the customer who placed the order |
| `Region` | Geographic region of the sale |
| `Category` | Top-level product category |
| `Sub Category` | Detailed product sub-category |
| `Sales` | Revenue generated from the order line |
| `Quantity` | Number of units sold |
| `Discount` | Discount applied on the order line |
| `Profit` | Profit (or loss) made on the order line |

---

## 🧱 Report Structure

The report contains **3 pages**:

| # | Page | Purpose |
|---|---|---|
| 1 | 🏠 **Home** | Landing page with a cover image and two navigation buttons |
| 2 | 📊 **Dashboard** | *Retail Sales Performance Overview* – KPIs, charts and slicers |
| 3 | 🧾 **Order Details** | Detailed order-level table for deep analysis |

### 1️⃣ Home Page
- Full-page cover image that also works as a **click-through shortcut** to Order Details.
- **Explore Dashboard** button → opens the Dashboard page.
- **Explore Orders** button → opens the Order Details page.

### 2️⃣ Dashboard Page — *Retail Sales Performance Overview*
- **4 KPI cards** at the top (Sales, Profit, Quantity, Average Discount).
- **2 bar charts** for regional profit and category-wise sales.
- **2 slicers** (Region and Category) to filter the entire page.

### 3️⃣ Order Details Page
- Centered title **"Order Details"**.
- A detailed **table visual** with order, customer, product and measure columns.
- Date hierarchy allows drilling from **Year → Quarter → Month → Day**.

---
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,12,20&height=160&section=header&text=Screenshots&fontSize=50&fontColor=ffffff&fontAlignY=40&desc=Dashboard%20Preview&descSize=20&descAlignY=62" alt="Screenshots" width="100%"/>
</p>

### 🏠 Home Page
<p align="center">
  <img src="Screenshort/01-home-page.png" alt="Home Page" width="90%"/>
</p>

### 📊 Dashboard Page
<p align="center">
  <img src="Screenshort/02-dashboard-page.png" alt="Dashboard Page" width="90%"/>
</p>

### 🧾 Order Details Page
<p align="center">
  <img src="Screenshort/03-order-details-page.png" alt="Order Details Page" width="90%"/>
</p>

### 🎛️ Filter Pane
<p align="center">
  <img src="Screenshort/04-filter-pane.png" alt="Page Level Filter" width="40%"/>
</p>
---

## 📈 Key KPIs

Four KPI cards sit at the top of the dashboard, each with an emoji and a clear title:

| Card | Measure | Aggregation | What it tells you |
|---|---|---|---|
| 💰 **Total Sales** | `Sales` | Sum | Total revenue generated |
| 📈 **Total Profit** | `Profit` | Sum | Total profit earned after costs |
| 📦 **Total Quantity** | `Quantity` | Sum | Total units sold |
| 💸 **Avg Discount** | `Discount` | Average | Average discount given per order line |

All cards respond instantly to the **Region** and **Category** slicers.

---

## 📊 Visualizations Used

| Visualization | Fields | Purpose |
|---|---|---|
| **Clustered Bar Chart** — *Regional Profit Distribution* | Region (axis), Sum of Profit (values) | Compare profit across regions |
| **Clustered Bar Chart** — *Sales Breakdown by Product Category* | Category (axis), Sum of Sales (values) | See which categories drive revenue |
| **Card Visuals (×4)** | Sales, Profit, Quantity, Discount | Show headline numbers at a glance |
| **Table** — *Order Details* | Order ID, Order Date hierarchy, Category, Sub Category, Customer Name, Sales, Quantity, Profit | Transaction-level analysis |
| **Text Boxes & Shapes** | Titles and layout panels | Branding and structure |
| **Image + Action Buttons** | Cover image, navigation buttons | Home page and navigation |

---

## 🎛️ Slicers & Interactivity

| Slicer | Field | Effect |
|---|---|---|
| 🌍 **Region** | `Region` | Filters KPI cards and both charts by region |
| 🗃️ **Category** | `Category` | Filters KPI cards and both charts by product category |

- Selecting any region or category **cross-filters** every visual on the page.
- Clicking a bar in one chart **highlights** the related data in the other visuals.
- The Order Details table supports **sorting** and **date drill-down**.

---

## 🧭 Navigation Design

The report uses **Page Navigation** actions, so users never need to use the page tabs at the bottom:

```
            ┌──────────────┐
            │   🏠 Home    │
            └──────┬───────┘
         ┌─────────┴─────────┐
         ▼                   ▼
 ┌───────────────┐   ┌────────────────┐
 │ 📊 Dashboard  │   │ 🧾 Order Detail │
 └───────────────┘   └────────────────┘
```

| Element | Action |
|---|---|
| **Explore Dashboard** button | Navigates to the Dashboard page |
| **Explore Orders** button | Navigates to the Order Details page |
| Cover image | Navigates to the Order Details page |

---

## 💡 Key Insights

> Fill in the exact numbers from your own dashboard after applying filters. Sample statements are given below — edit them to match what your report actually shows.

- 💰 The report gives an instant view of **overall sales and profit performance**.
- 🌍 The **Regional Profit Distribution** chart makes it easy to spot the **best-performing** and **weakest** regions.
- 🗃️ The **Category-wise sales** chart shows which product category contributes the largest share of revenue.
- 💸 The **Average Discount** KPI helps judge whether discounting is too aggressive compared with profit.
- 🧾 The **Order Details** page lets a manager trace any number back to the **exact orders and customers** behind it.

---

## 🛠️ Skills Demonstrated

- ✅ Data loading and basic data modelling in **Power BI Desktop**
- ✅ Creating **KPI cards** with custom titles and emojis
- ✅ Building and formatting **bar charts**
- ✅ Using **slicers** and cross-filtering
- ✅ Working with a **date hierarchy** (Year, Quarter, Month, Day)
- ✅ Designing **multi-page reports** with navigation buttons
- ✅ Consistent **dashboard layout, theme and typography**
- ✅ Presenting insights in a clear, business-friendly way

---

## ▶️ How to Open This Project

1. **Download** `PR1_Superstore_Sales_Dashboard.pbix` from this repository.
2. Install **Power BI Desktop** (free) from the Microsoft Store or the official Microsoft website.
3. Double-click the `.pbix` file to open it.
4. Use the **Explore Dashboard** and **Explore Orders** buttons on the Home page to move between pages.
5. Use the **Region** and **Category** slicers to filter the data.

> 💡 Tip: Hold **Ctrl + Click** on a button inside Power BI Desktop to follow the navigation link.

---

## 📁 Repository Structure

```
PR1-Superstore-Sales-Dashboard/
│
├── PR1_Superstore_Sales_Dashboard.pbix   # Power BI report file
├── README.md                             # Project documentation
└── screenshots/
    ├── 01-home-page.png
    ├── 02-dashboard-page.png
    └── 03-order-details-page.png
```

---

## 🚀 Future Improvements

- Add a **line chart** for monthly / yearly sales trend.
- Add a **Top 10 Customers** and **Top 10 Products** visual.
- Create DAX measures such as **Profit Margin %** and **YoY Growth**.
- Add a **map visual** to show sales by state or city.
- Add a **Year / Segment** slicer for deeper filtering.
- Publish the report to **Power BI Service** and share a live link.

---

## 👤 Author

**Hanee Patel**
Power BI Practical Report — PR 1
Red & White Skill Education



