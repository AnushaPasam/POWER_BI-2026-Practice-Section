# 🏥 MediCare Health Network | Power BI Analytics Project

## 📌 Project Overview

Welcome to my **MediCare Health Network – Power BI Practical Project!**

This repository showcases my 8-day hands-on Power BI learning journey, where I explored data visualization, data analysis, dashboard development, and interactive reporting.

Using healthcare data from January 2023 to December 2025, I practiced transforming raw data into meaningful insights to understand hospital performance, patient encounters, revenue, satisfaction, and waiting time.

**Project Goal:** Build interactive and informative dashboards that support healthcare performance analysis and data-driven decision-making.

## 📑 Table of Contents

* [Project Overview](#-project-overview)
* [Dataset Information](#-dataset-information)
* [Day-wise Learning Journey](#-day-wise-learning-journey)
* [Dashboard Features](#-dashboard-features)
* [Key DAX Measures](#-key-dax-measures)
* [Tools and Technologies](#-tools--technologies)
* [Key Learnings](#-key-learnings)
* [Project Structure](#-project-structure)
* [Conclusion](#-conclusion)

## 📂 Dataset Information

|Attribute|Details|
|-|-|
|Project Name|MediCare Health Network|
|Domain|Healthcare Analytics|
|Dataset Period|Jan 2023 – Dec 2025|
|Data Format|Excel|
|Visualization Tool|Power BI Desktop|
|Query Tool|Power Query|
|Calculation Language|DAX|
|Practical Duration|8 Days|

## 🚀 Day-wise Learning Journey

### 📊 Day 01 – Introduction to Power BI

**Focus:** Understanding the Power BI environment.

* Introduction to Power BI and its components.
* Power BI Desktop interface.
* Connecting and importing datasets.
* Import, DirectQuery, and Live Connection.
* Exploring Power Query Editor.

### 📈 Day 02 – Basic Data Visualizations

**Focus:** Creating fundamental charts.

* Bar Chart
* Column Chart
* Pie Chart
* Treemap

**Learning Outcome:** Understanding how to represent categorical data visually.

### 📉 Day 03 – Advanced Chart Visualizations

**Focus:** Exploring different chart types.

* Clustered Column Chart
* 100% Stacked Column Chart
* Area Chart
* Ribbon Chart
* Donut Chart
* Line Chart

**Learning Outcome:** Comparing categories, proportions, and trends.

### 📊 Day 04 – Analytical Visualizations

**Focus:** Exploring advanced analytical charts.

* Combo Chart
* Waterfall Chart
* Funnel Chart
* Scatter Chart

**Learning Outcome:** Understanding relationships, performance changes, and analytical patterns.

### 🌍 Day 05 – Maps, KPI Cards \& Analytical Visuals

**Focus:** Geographic and performance analysis.

* Map Visual
* Filled Map
* Shape Map
* Gauge Chart
* Card Visual
* Decomposition Tree

**Learning Outcome:** Presenting geographic information and important business metrics.

### 📋 Day 06 – Tables, Matrix \& Formatting

**Focus:** Organizing and presenting data.

* Table Visual
* Matrix Visual
* Conditional Formatting
* Visual Formatting
* Alignment and Layout

**Learning Outcome:** Creating structured and easy-to-understand reports.

### 🎛️ Day 07 – Filters, Slicers \& Drill-through

**Focus:** Interactive data exploration.

* Visual-level Filters
* Page-level Filters
* Report-level Filters
* Slicers
* Drill-through
* Filter Interactions

**Learning Outcome:** Allowing users to explore data based on selected conditions.

### ✨ Day 08 – Advanced Dashboard Design \& Storytelling

**Focus:** Building a professional and interactive healthcare dashboard.

|Task|Implementation|
|-|-|
|8.1 – Branded Header|Added logo, title, subtitle, icons, and professional theme.|
|8.2 – Navigation Buttons|Created page navigation, hover effects, tooltips, and reset filters.|
|8.3 – Edit Interactions|Customized Filter, Highlight, and None interactions.|
|8.4 – Custom Tooltips|Designed tooltip pages with hospital-level KPIs.|
|8.5 – Executive Dashboard|Developed an interactive healthcare performance dashboard.|

**Learning Outcome:** Combining visual design, navigation, interactivity, and storytelling into a complete report.

## 🎯 Dashboard Features

The MediCare Health Network dashboard focuses on the following features:

|Feature|Purpose|
|-|-|
|KPI Cards|Monitor important healthcare metrics.|
|Revenue Trend|Analyze revenue over time.|
|Hospital-wise Revenue|Compare hospital performance.|
|Encounter Type Analysis|Understand patient visit categories.|
|Hospital Map|Explore geographical hospital information.|
|Year \& Department Slicers|Filter report data dynamically.|
|Drill-through|Explore individual hospital performance.|
|Custom Tooltips|Display additional information on hover.|
|Navigation Buttons|Move between report pages.|
|Reset Filters|Restore default report selections.|

## 🧮 Key DAX Measures

Some of the important measures used for healthcare analysis:

**1. Total Encounters**

```dax
Total Encounters =
COUNT(MediCare\_Healthcare\_Data\[EncounterID])
```

**2. Total Revenue**

```dax
Total Revenue =
SUM(MediCare\_Healthcare\_Data\[TotalBill])
```

**3. Average Satisfaction**

```dax
Avg Satisfaction =
AVERAGE(MediCare\_Healthcare\_Data\[SatisfactionScore])
```

**4. Average Waiting Time**

```dax
Avg Wait Time =
AVERAGE(MediCare\_Healthcare\_Data\[WaitTimeMinutes])
```

*Note: Update the table and column names if they differ in your Power BI model.*

## 🛠️ Tools \& Technologies

|Tool|Usage|
|-|-|
|Microsoft Power BI|Dashboard development and visualization|
|Power Query|Data transformation and cleaning|
|DAX|Calculations and analytical measures|
|Microsoft Excel|Dataset preparation|
|Git \& GitHub|Version control and project documentation|

## 💡 Key Learnings

Through these practical exercises, I gained hands-on experience in:

* Data importing and transformation.
* Creating basic and advanced visualizations.
* Developing KPI-based dashboards.
* Writing DAX measures.
* Applying filters and slicers.
* Creating drill-through reports.
* Designing custom tooltip pages.
* Managing visual interactions.
* Building professional dashboard layouts.
* Presenting insights through data storytelling.

## 📁 Project Structure

```text
POWER\_BI-2026-Practice-Section/
│
├── Day-01/
├── Day-02/
├── Day-03/
├── Day-04/
├── Day-05/
├── Day-06/
├── Day-07/
├── Day-08/
│
├── Images/
│   ├── MediCare\_Logo.png
│   └── Dashboard\_Screenshots/
│
└── README.md
```

*Adjust the folder names to match your actual GitHub repository.*

## 🌟 Conclusion

This 8-day practical journey helped me strengthen my Power BI fundamentals and gain practical experience in healthcare data analysis.

From creating basic charts to developing an interactive Executive Dashboard, each task helped me improve my data visualization, analytical thinking, and dashboard development skills.

I believe that consistent practice and real-world projects are important steps toward becoming a skilled Data Analyst.





