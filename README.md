# 🎓 Power BI Final Project – Student Performance Dashboard (Academic & Behavioral Insights)

### Star-Schema Data Modeling, Power Query Cleaning, DAX Measures, Drillthrough, Custom Tooltip & Interactive 3-Page Report

> An end-to-end Microsoft Power BI Desktop analytics solution built on a 4-table Star Schema (`137,500` total records across `1,000` students) to evaluate academic performance across subjects and terms, monitor attendance rates, track behavioral incidents, and deliver individual student drillthrough insights.

---

## 👨‍💻 Author

**Jash Dolar**  
GitHub: [@JashDolar09](https://github.com/JashDolar09)

---

## 🎥 Project Explanation Video

A walkthrough video covering the 4-table Star Schema data model, Power Query transformations, DAX calculations, interactive slicers, bookmarks, drillthrough profile, custom tooltip, and dashboard insights can be linked below.

- **Video Walkthrough:** *Add Google Drive / YouTube Link Here*

---

## 📌 Project Overview

This project was developed as the **50-Mark Practical Exam Final Project** for **Red & White Skill Education – Power BI (Data Analysis & Data Science)**. Working with **137,500 total records** across **4 relational Excel/CSV tables**, the dashboard provides educators and administrators with interactive visibility into student scores, subject-wise averages, term-over-term trends, attendance rates, and behavioral patterns across **1,000 students**, **12 classes (`1–12`)**, **3 sections (`A, B, C`)**, **5 subjects**, and **3 terms (`Term 1–Term 3`)** from **June 16, 2024 to June 16, 2025**.

### Core Power BI Capabilities Implemented

- **🌟 Star-Schema Data Modeling:** Designed a clean `1-to-many` (`1:*`) single-direction relational model connecting the `Students` dimension table to the `Scores`, `Attendance`, and `Behavior` fact tables via `StudentID`.
- **🔄 Power Query (M Language) Cleaning:** Standardized query names, enforced strict numeric/date/text data types, and replaced blank (`""`) strings in `Attendance[Reason]` (`90,048` `Present` records) with `"Not Applicable"`.
- **🧮 Academic & Behavioral DAX Measures:** Built custom DAX calculations for `Total Students`, `% Score`, `Avg Score`, `Attendance %`, `Behavior Count`, and a `SWITCH`-based `Performance Category` (`High`, `Medium`, `Low`).
- **📑 Interactive Multi-Page Navigation & Bookmarks:** Structured a cohesive **3-page report** featuring a Deep Navy Slate navigation sidebar (`#0F172A`), synchronized slicers, bookmark navigation buttons (`Student Performance` / `Behavioral View`), and a direct drillthrough profile page (`Student_Profile`).
- **🔍 Drillthrough & Custom Report Tooltip:** Configured a dedicated `Student_Profile` drillthrough page keyed on `Students[Name]` and a hidden compact `Student_Tooltip` hover page displaying mini attendance and behavior visuals.

---

## 📋 Project Information

| Attribute | Details |
| :--- | :--- |
| **Project Name** | Student Performance Dashboard – Academic & Behavioral Insights |
| **BI Tool** | Microsoft Power BI Desktop |
| **Report File** | `Student_Performance_Dashboard.pbix` |
| **Data Model Architecture** | Star Schema (4 Tables) |
| **Total Records Processed** | 137,500 rows across 4 Excel/CSV datasets |
| **Data Preparation** | Power Query Editor (M Language) |
| **Calculations** | DAX (Data Analysis Expressions) |
| **Domain** | Education, Academic & Behavioral Analytics |
| **Evaluation Scope** | 50-Mark Practical Exam (`Data Modeling`, `DAX`, `Visuals`, `Interactivity`, `Optional`) |
| **Repository** | `JashDolar09/Student_Performance_Dashboard` |

---

## 🗂️ Data Model & Dataset Architecture (4 Tables)

### Dimension Table (1)

| Table Name | Records | Key Columns | Description |
| :--- | :---: | :--- | :--- |
| **`Students`** | 1,000 | `StudentID`, `Name`, `Gender`, `Class`, `Section` | Student master table covering Classes `1–12` and Sections `A`, `B`, `C` (`1` side of Star Schema) |

### Fact Tables (3)

| Table Name | Records | Key Columns | Description |
| :--- | :---: | :--- | :--- |
| **`Scores`** | 30,000 | `StudentID`, `Subject`, `ExamType`, `Score`, `MaxScore`, `Term` | Academic exam scores across `Math`, `Science`, `English`, `History`, and `Geography` (`Term 1–Term 3`; `Mid Term`, `Final Exam`, `Unit Test`) |
| **`Attendance`** | 100,000 | `StudentID`, `Date`, `Status`, `Reason` | Daily student attendance records (`Present`: `90,048`, `Absent`: `9,952`) from `2024-06-16` to `2025-06-16` |
| **`Behavior`** | 6,500 | `StudentID`, `Date`, `BehaviorType`, `Notes` | Behavioral incident and participation logs (`Disruptive`, `Late`, `Helpful`, `Participative`, `Absent without notice`) |

### Relationships (Model View)
* `Students[StudentID]` **`1 ──▶ *`** `Scores[StudentID]` (Single direction)
* `Students[StudentID]` **`1 ──▶ *`** `Attendance[StudentID]` (Single direction)
* `Students[StudentID]` **`1 ──▶ *`** `Behavior[StudentID]` (Single direction)

---

## 🔄 Power Query – Data Preparation & Transformation

Before loading into the Power BI data model, the following transformations were performed in **Power Query Editor**:

1. **Multi-File Import & Query Renaming:** Imported all 4 datasets (`137,500` total rows) and renamed queries to clean names (`Students`, `Scores`, `Attendance`, `Behavior`).
2. **Data Type Enforcement:** Set `Students[Class]`, `Scores[Score]`, and `Scores[MaxScore]` to `Whole Number`; `Attendance[Date]` and `Behavior[Date]` to `Date`; and IDs/categories to `Text`.
3. **Handled Empty Values in `Attendance[Reason]`:** Replaced empty string values (`""`) for `Present` records with `"Not Applicable"` so column profiling shows `0%` empty:
   ```powerquery
   = Table.ReplaceValue(#"Changed Type","","Not Applicable",Replacer.ReplaceValue,{"Reason"})