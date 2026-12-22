
# 🎓 Student Performance & Attendance Dashboard

An interactive **Power BI** dashboard to track students' academic performance, attendance and behavior in one place.

## 📌 Project Overview

This report helps teachers and school management monitor overall class performance and view the details of individual students.

## 🎯 Objectives

- Track average score and score percentage
- Monitor attendance percentage
- Compare performance by subject, class and term
- Review student behavior records
- Identify students who need extra support

## 📊 Dashboard Pages

### 1. Home Page
Landing page of the report with navigation to the other pages.

![Home Page](screenshots/01-home.png)

### 2. Academic Overview
Overall performance with KPI cards, average score by subject and class, performance trend by term, and a student-wise performance summary table.

![Academic Overview](screenshots/02-academic-overview.png)

### 3. Student Profile
Detailed view of an individual student's scores, attendance and behavior.

![Student Profile](screenshots/03-student-profile.png)

### 4. Tooltip Page
Shows extra details when the user hovers over a visual.

![Tooltip Page](screenshots/04-tooltip.png)

## 🗂️ Data Model

| Table | Description |
|---|---|
| Students | Student details such as name, class and gender |
| Scores | Subject, term, exam type, score and maximum score |
| Attendance | Student attendance records |
| Behavior | Student behavior records |

## 🧮 Key Measures (DAX)

- Total Students
- Avg Score
- % Score
- Attendance %
- Behavior Count
- Performance measure

## ✨ Features

- KPI cards for quick insights
- Interactive charts and slicers
- Bookmarks and buttons to switch views
- Custom tooltip page

## 🛠️ Tools Used

- Power BI Desktop
- Power Query
- DAX

## 🚀 How to Use

1. Download or clone this repository.
2. Open the `.pbix` file in Power BI Desktop.
3. Use the buttons to move between views (in Desktop, hold **Ctrl** and click).
4. Use slicers to filter the data.

## 📁 Folder Structure

```
project-folder/
├── README.md
├── Student Performance Dashboard _ Academic & Behavioral Insights.pbix
└── screenshots/
    ├── 01-home.png
    ├── 02-academic-overview.png
    ├── 03-student-profile.png
    └── 04-tooltip.png
```
