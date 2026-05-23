# Glucose Monitoring Dashboard

## Project Overview
This project analyzes 1-week glucose monitoring data using Excel, Power Query, and Power BI.

The dashboard provides insights into:
- Average glucose values
- Glucose trends during the day
- Post-meal glucose spikes
- Daily glucose comparisons
- Calorie consumption

The goal of this project was to practice:
- Data cleaning
- Data transformation
- Dashboard design
- Data visualization
- Health-related data analysis

---

## Tools Used

- Excel
- Power Query
- Power BI

---

## Data Preparation

The raw dataset was cleaned and transformed using Power Query.

Main cleaning steps:
- Removed missing values
- Renamed columns
- Converted data types
- Formatted dates and times
- Prepared calculated metrics for visualization

---

## Dashboard Features

### KPI Cards
- Calories consumed
- Number of measurements
- Average glucose value
- Maximum post-meal glucose spike

### Visualizations
- Daily glucose values
- Glucose trend throughout the day
- Interactive date filtering

---

## Key Insights

- Glucose values remained relatively stable during most of the week.
- The highest glucose spikes occurred after meals in the evening.
- Average glucose levels stayed within a healthy range.

---

## Dashboard Preview


![Dashboard](img/Glucose_dashboard.png)

---

## Project Structure

```text
glucose-dashboard/
│
├── data/
│ └── jedalnicek_kalorie_glukoza_final.xlsx
│ └── SN1760001785_1778771009191.csv
│
├── dashboard/
│ └── glucosedashboard.pbix
│
├── images/
│ └── glucose_dashboard.png
│
└── README.md