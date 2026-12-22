# 🎓 Student Performance Dashboard – Academic & Behavioral Insights

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black) ![DAX](https://img.shields.io/badge/DAX-Data_Analysis-blue?style=for-the-badge) ![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

## 📌 Project Overview

The **Student Performance Dashboard** is an interactive Power BI report designed to provide educators, administrators, and stakeholders with actionable insights into student academics, attendance patterns, and behavioral records. Built with a clean, modern purple-themed UI, this dashboard transforms raw educational data into dynamic visualizations that help track progress, identify at-risk students, and drive data-informed academic success.

---

## 🎯 Key Objectives

* **Academic Tracking:** Monitor student scores, subject-wise performance, and term-by-term score trends.
* **Attendance Monitoring:** Analyze overall attendance rates, monthly trends, and reasons for student absences.
* **Behavioral Insights:** Track behavioral incidents by category to support proactive student counseling.
* **Interactive Navigation:** Deliver a seamless app-like experience using custom page navigation buttons, bookmarks, tooltips, and drill-through capabilities.

---

## 🗂️ Data Model & Tables

The dashboard is powered by a structured relational data model containing the following tables:

1. **`Students`**: Student demographics (`StudentID`, `Name`, `Class`, etc.)
2. **`Scores`**: Exam results (`Subject`, `Term`, `Score`, `MaxScore`, etc.)
3. **`Attendance`**: Daily attendance logs (`Date`, `Month Name`, `Year`, `Status`, `Reason`, `StudentID`)
4. **`Behavior`**: Behavioral incident records and categories
5. **`_Measure`**: Dedicated measure table holding all core DAX calculations

---

## 🧮 Key DAX Measures

Some of the core DAX formulas used across the report include:

```dax
// Attendance Percentage
Attendance % = 
DIVIDE(
    CALCULATE(COUNTROWS(Attendance), Attendance[Status] = "Present"),
    COUNTROWS(Attendance),
    0
)

// Total Present Days
Total Present Days = 
COUNTROWS(
    FILTER(
        Attendance,
        Attendance[Status] = "Present"
    )
)

// Total Absent Days
Total Absent Days = 
COUNTROWS(
    FILTER(
        Attendance,
        Attendance[Status] = "Absent"
    )
)
```

Other key metrics included in the `_Measure` table:

* `% Score`
* `Avg Score`
* `Behavior Count`
* `Performance Category` (High / Medium / Low)
* `Total Students`

---

## ✨ Key Features & Interactivity

* **Conditional Formatting:**
  * Icon-based indicators (`↑ High`, `→ Medium`, `↓ Low`) inside the *Performance Category* column.
  * Red background highlights for low-performing scores (`< 40%`) to immediately flag at-risk students.
* **Dynamic Slicers:** Filter across the entire report by `Year`, `Class`, `Status`, and `Month Name`.
* **Custom Report Page Tooltips:** Hover over visuals to reveal granular student attendance and score breakdowns.
* **Drill-Through Functionality:** Right-click any student row or visual to jump directly to detailed views.
* **Bookmarks & Navigation:** Smooth transitions between *Academic View*, *Attendance Page*, and *Student Page* using configured Power BI bookmarks and styled navigation buttons.

---

## 📸 Dashboard Screenshots

### 1. Home Page

An interactive landing page with quick navigation cards (**Performance Analysis**, **Attendance Insights**, **Behavior Analysis**, and **Student Profile**).

![Home Page](screenshots/01-home.png)

---

### 2. Academic Overview

Displays KPI cards (`Avg Score`, `Attendance %`, `% Score`, `Behavior Count`), monthly score trends, term-wise performance, behavior breakdown, and the *Student-wise Performance Summary* table with conditional formatting.

![Academic Overview](screenshots/02-academic-overview.png)

---

### 3. Attendance Page

Dedicated attendance insights dashboard featuring `Year`, `Class`, and `Status` slicers, `Total Present Days` / `Total Absent Days` KPIs, monthly attendance columns, trend lines, absence reasons donut chart, and a detailed student attendance table.

![Attendance Page](screenshots/03-attendence-page.png)

---

### 4. Custom Tooltip

Interactive hover tooltip showing detailed `% Score`, `Attendance %`, and visual breakdowns without cluttering the main canvas.

![Tooltip View](screenshots/04-tooltip.png)

---

### 5. Drill-Through Feature

Allows users to right-click any data point or student entry to drill through into detailed individual records.

![Drill-Through Feature](screenshots/05-drill-through.png)

---

### 6. Bookmarks Configuration

Configured Power BI Report Bookmarks (`Academic View`, `Attendance page`, `Student page`) enabling smooth, app-like navigation across all report pages.

![Bookmarks](screenshots/06-bookmark.png)


### 7. Model View

![Model View](screenshots/07-model-view.png)

---

## 🛠️ Tools & Technologies Used

* **Power BI Desktop** – Data modeling, visualization, UI/UX design, tooltips, drill-through, and bookmarks
* **DAX (Data Analysis Expressions)** – Custom measures and calculated KPIs
* **Power Query** – Data cleaning and transformation

---

## 🚀 How to Use This Project

1. Download or clone this repository:

   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. Open the `.pbix` file in **Power BI Desktop**.
3. Use the navigation buttons on the **Home** page (`View Details →`) to explore each section.
4. Interact with slicers, hover for custom tooltips, and right-click rows to use drill-through.

---


## 📁 Repository Structure

```text
Student-Performance-Dashboard/
├── screenshots/
│   ├── 01-home.png
│   ├── 02-academic-overview.png
│   ├── 03-attendence-page.png
│   ├── 04-tooltip.png
│   ├── 05-drill-through.png
│   ├── 06-bookmark.png
│   └── 07-model-view.png
├── Student Performance Dashboard - Academic & Behavioral Insights.pbix
└── README.md
```


---

## 💡 Future Enhancements

* Add predictive analytics for forecasting student final exam scores.
* Integrate row-level security (RLS) so teachers only see data for their assigned classes.
* Publish to Power BI Service with automated scheduled refreshes.

---

## 👩‍💻 Author

Developed as part of the **Power BI Practical Exam** project. Feel free to ⭐ this repository if you found it helpful!
