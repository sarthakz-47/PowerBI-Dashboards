# Level 1 - Data Jobs Dashboard (Power BI)

An enhanced, interactive Power BI dashboard analyzing global data job market trends across **479K+ job postings**—upgrading **Level 0** with median compensation metrics, time-series trends, a detailed job stats matrix with sparklines, cross-filtering, and a dedicated **Job Title Drill Through** page[cite: 4, 5, 6].

---

## 🚀 What's New in Level 1 (vs. Level 0)

| Feature | Level 0 | Level 1 |
| :--- | :--- | :--- |
| **Salary Metrics** | Average Yearly & Hourly | **Median Yearly & Hourly** (more resistant to outliers) |
| **Job Coverage** | 407.21K postings (Top 6 roles) | **479K postings** (Top 10 roles) |
| **Trends Over Time** | — | **Jobs Over Time** line chart with interactive date slider |
| **Salary Comparison** | — | **Hourly vs Median Salary** scatter plot |
| **Detailed Breakdown** | Basic bar chart | **Job Stats** matrix with data bars & trend sparklines |
| **Interactivity** | Static overview | **Job Title slicer**, **cross-filtering**, & **Drill Through** page |
| **Role Deep-Dive** | — | Dedicated **Job Title Drill Through** view with gauges, donuts, map, platforms & schedule types[cite: 3, 4, 5, 6] |

---

## 📊 Page 1: Dashboard Overview

### Top KPIs (Unfiltered — All Job Titles)
* **Job Count:** 479K
* **Avg. Job Rating:** 2 out of 5 stars
* **Median Yearly Salary:** $113K
* **Median Hourly Salary:** $47.62[cite: 4]

### Visuals Included
1. **Jobs Over Time (Line Chart with Date Slider):** Tracks monthly job posting volume from **Jan 2024 to Nov 2024**, with a zoom/range slider to inspect specific timeframes.
2. **Hourly vs Median Salary (Scatter Plot):** Plots each role's median yearly salary against median hourly pay, making it easy to spot high-paying roles like *Machine Learning Engineer*, *Senior Data Engineer*, and *Senior Data Scientist*.
3. **Job Counts (Horizontal Bar Chart):** Compares total postings across the top 10 roles, led by **Data Engineer (129K)**, **Data Analyst (113K)**, and **Data Scientist (98K)**.
4. **Job Stats (Matrix with Sparklines & Data Bars):** Combines exact job counts, median yearly salary, median hourly rate, and inline **Job Trends** sparklines for every role.
5. **Interactive Controls:** Includes a **Job Title** dropdown slicer and a **"Drill Through to Job Title"** action button that activates whenever a specific role is selected[cite: 4, 5].

### Top Roles Snapshot (`Job Stats` Table)
| Job Title | Job Count | Salary Median | Hourly Median |
| :--- | :---: | :---: | :---: |
| Data Engineer | 128,994 | $1,26,268 | $59.16 |
| Data Analyst | 112,866 | $90,000 | $32.50 |
| Data Scientist | 97,664 | $1,25,000 | $43.03 |
| Senior Data Engineer | 30,608 | $1,46,500 | $58.68 |
| Business Analyst | 28,584 | $95,350 | $43.00 |
| Software Engineer | 23,402 | $1,45,000 | $60.00 |
| Senior Data Scientist | 21,731 | $1,55,500 | $49.90 |
| Senior Data Analyst | 15,347 | $1,07,310 | $39.45 |
| Machine Learning Engineer | 12,860 | $1,55,000 | $60.75 |
| Cloud Engineer | 6,839 | $1,13,838 | $50.00 |[cite: 4]

---

## 🔍 Page 2: Job Title Drill Through (Example: Data Analyst)

Selecting a role (e.g., **Data Analyst** with **113K** postings, **$90K** median yearly, and **$32.50** median hourly) enables the **"Drill Through to Job Title"** button, opening a focused deep-dive page with a **Back** navigation button[cite: 5, 6]:

* **Yearly Salary ($USD) Gauge:** Range from **$18K** to **$445K** (Median: **$90K**, Target/Avg marker: **$92K**)
* **Hourly Salary ($USD) Gauge:** Range from **$8** to **$140** (Median: **$33**, Target/Avg marker: **$39**)
* **Work From Home %:** 10% Remote (`True`) | 90% On-site/Hybrid (`False`)
* **No Degree Mention %:** 39% (`True`) | 61% (`False`)
* **Health Insurance %:** 15% (`True`) | 85% (`False`)
* **Jobs Globally (Bubble Map):** Shows worldwide demand concentration across North America, Europe, Asia, South America, Africa, and Australia.
* **Job Platform (Bar Chart):** Top sources posting Data Analyst jobs—led by **LinkedIn**, **BeBee**, **Indeed**, **ZipRecruiter**, and **Jooble**.
* **Job Schedule Type (Treemap):** Dominated by **Full-time (88%)**, followed by *Contractor*, *Internship*, and *Part-time* roles[cite: 6].

---

## 📸 Screenshots

*(Replace the filenames below with the exact names inside your `Screenshots/` folder)*

### 1. Overview Dashboard (All Jobs)
![Dashboard Overview](Screenshots/level1_overview.png)

### 2. Interactive Cross-Filtering (Data Analyst Selected)
![Cross-Filtering Example](Screenshots/level1_cross_filter.png)

### 3. Job Title Drill Through Page
![Job Title Drill Through](Screenshots/level1_drill_through.png)[cite: 4, 5, 6]

---

## 🛠️ Tools & Technologies

* **Microsoft Power BI Desktop** (Data Modeling, DAX, Sparklines, Drill Through Navigation, Bookmarks/Buttons, Custom Visual Formatting)
* **Git & GitHub** (Version Control & Portfolio Hosting)

---

## 🚀 How to View

1. Download **`Data_Jobs_Dashboard.pbix`** from the **`Level 1 - Data Jobs Dashboard`** folder.
2. Open it in **Microsoft Power BI Desktop**.
3. Click any role in the **Job Counts** bar chart or **Job Stats** table, then click **"Drill Through to Job Title"** to explore the detailed breakdown[cite: 4, 5, 6].