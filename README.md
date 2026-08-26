# COVID-19_PowER-BI-Dashboard
📊 Project Overview

The COVID-19 Analytics Dashboard is an interactive Power BI project designed to analyze the global impact of the COVID-19 pandemic. It provides a clear view of confirmed cases, deaths, recoveries, death rate, recovery rate, and country-level performance.

The dashboard helps users understand the spread of COVID-19 and compare key pandemic metrics across countries and regions.

🎯 Project Objectives

Analyze the global spread of COVID-19.

Track confirmed cases, deaths, and recovered cases.

Calculate and monitor death rate and recovery rate.

Compare COVID-19 statistics across countries.

Identify countries with the highest number of cases.

Present complex pandemic data through an interactive dashboard.

🛠️ Tools & Technologies

Power BI Desktop

Power Query – data cleaning and transformation

DAX – calculated measures and KPIs

Data Visualization – charts, cards, maps, and tables

📌 Key KPIs

The dashboard includes important indicators such as:

Total Confirmed Cases

Total Deaths

Total Recovered

Death Rate

Recovery Rate

Country-wise COVID-19 Cases

Top 10 Countries by Confirmed Cases

📈 Dashboard Features

1. KPI Cards

Quickly view the major COVID-19 statistics using interactive KPI cards.

2. Country Analysis

Compare confirmed cases, deaths, and recoveries across different countries.

3. Top 10 Countries

Highlights countries with the highest number of confirmed COVID-19 cases.

4. Death Rate Analysis

Shows the percentage of confirmed cases that resulted in deaths.

Formula:

Death Rate = Total Deaths / Total Confirmed Cases × 100

5. Recovery Rate Analysis

Shows the percentage of confirmed cases that resulted in recovery.

Formula:

Recovery Rate = Total Recovered / Total Confirmed Cases × 100

6. Interactive Filtering

Users can interact with the dashboard using filters and slicers to explore specific countries or categories.

🧹 Data Preparation

The dataset was prepared using Power Query. Typical data-cleaning steps included:

Removing unnecessary rows and columns

Handling missing values

Correcting data types

Standardizing date formats

Cleaning country names

Creating continent/region information

Removing duplicate records

Creating calculated fields required for analysis

🧮 DAX Measures

Example measures used in the dashboard:

Total Confirmed = SUM(COVID[Confirmed])

Total Deaths = SUM(COVID[Deaths])

Total Recovered = SUM(COVID[Recovered])

Death Rate =
DIVIDE([Total Deaths], [Total Confirmed], 0) * 100

Recovery Rate =
DIVIDE([Total Recovered], [Total Confirmed], 0) * 100

Update the table/column names in the formulas if your source dataset uses different names.

📂 Project Structure

COVID-19-Analytics/
│
├── COVID-19.pbix
├── README.md
└── Dataset/
    └── COVID-19 dataset

🚀 How to Use

Download or clone this repository.

Open COVID-19.pbix using Power BI Desktop.

Refresh the dataset if required.

Use the available slicers and visualizations to explore the data.

Select different countries or categories to analyze pandemic trends.

💡 Skills Demonstrated

This project demonstrates practical skills in:

Data Analysis

Data Cleaning

Power Query

DAX

KPI Development

Data Visualization

Dashboard Design

Interactive Reporting

Business Intelligence

📸 Dashboard Preview

Add a screenshot of your Power BI dashboard here:

![COVID-19 Dashboard](dashboard.png)

👨‍💻 Author

Karan

Computer Science & Engineering
Specialization: Artificial Intelligence & Data Science

⭐ Project

If you find this project useful, feel free to give the repository a ⭐ and explore the dashboard.
