# 📊 IT Service Management (ITSM) – IT Incident Analysis and Resolution Performance

## 📌 Project Overview

This project focuses on analyzing IT Service Management (ITSM) incident records to understand incident distribution, reassignment patterns, resolution performance, and time-based trends.

Using Python and its data analytics libraries, this project involves data cleaning, preprocessing, exploratory data analysis (EDA), and data visualization to identify meaningful patterns and generate actionable business insights.

The objective is to understand incident management performance and provide data-driven recommendations to improve IT service operations.

## 🎯 Project Objectives

- Analyze incident distribution across different priority levels and categories.
- Identify assignment groups handling the highest number of incidents.
- Understand incident reassignment patterns.
- Examine the relationship between reassignment count and resolution time.
- Identify correlations among numerical incident variables.
- Analyze incident trends over time.
- Generate meaningful business insights and recommendations.

## 📂 Dataset Description

The project uses an IT incident event log dataset containing incident-related information such as priority, urgency, impact, assignment groups, reassignment counts, timestamps, and other incident attributes.

### 📁 Dataset Files

| Dataset | Description |
|---|---|
| Original Dataset | Raw IT incident event log data |
| Cleaned Dataset | Processed dataset with 117,535 rows and 37 columns |

### 🔗 Dataset Download Links

- 📥 **Original Dataset:** [incident_event_log.csv](https://drive.google.com/file/d/1nia6jlRBnlGWHibFo6X-USivLG6qdDoT/view?usp=drive_link)
- 📥 **Cleaned Dataset:** [cleaned_incident_data.csv](https://drive.google.com/file/d/1P0CjDjAjob3wVDpohjIalkx1yPWC58w_/view?usp=drive_link)

## 🛠️ Tools and Technologies

The following tools and Python libraries were used in this project:

- **Python** – Data analysis and preprocessing
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Plotly** – Interactive visualizations
- **Jupyter Notebook** – Development environment

## 🔄 Project Workflow

### 🔹 Phase 1: Data Loading and Exploration

- Loaded the original IT incident dataset.
- Examined dataset dimensions, column names, and data types.
- Performed initial data exploration.
- Identified missing values, duplicate records, and data quality issues.

### 🔹 Phase 2: Data Cleaning and Preprocessing

- Identified and removed duplicate records.
- Handled missing values and replaced selected missing categorical values with 'Unknown'.
- Standardized categorical values.
- Converted date columns into appropriate datetime formats.
- Identified and handled outliers using the IQR method.
- Created a new `resolution_time` column by calculating the time difference between `opened_at` and `resolved_at`.
- Performed final dataset verification.

**Final Cleaned Dataset Summary:**

| Metric | Result |
|---|---:|
| Total Rows | 117,535 |
| Total Columns | 37 |
| Missing Values | 0 |
| Duplicate Records | 0 |

### 🔹 Phase 3: Exploratory Data Analysis (EDA)

A total of 22 analytical questions were explored across six sections using different Python visualization and analysis techniques.

#### 📊 3.1 Univariate Analysis

1. What is the distribution of incidents across different priority levels?
2. Which incident category has the highest number of records?
3. How are incident records distributed across different contact types?
4. How are incident records distributed based on reassignment count?

**Visualization Techniques:** Count Plot, Bar Plot, Histogram.

#### 📈 3.2 Bivariate Analysis

1. How does reassignment count vary across different priority levels?
2. How are incident records distributed across different impact and urgency levels?
3. What is the relationship between reassignment count and resolution time?
4. How does resolution time vary across different priority levels?

**Visualization Techniques:** Box Plot, Stacked Bar Chart, Scatter Plot, Violin Plot.

#### 🔍 3.3 Multivariate Analysis

1. How are numerical variables related to each other in the incident dataset?
2. What is the correlation between numerical variables in the incident dataset?
3. How do reassignment count, resolution time, and system modification count relate to each other?

**Visualization Techniques:** Pair Plot, Correlation Heatmap, Bubble Chart.

#### 📋 3.4 GroupBy Analysis

1. Which assignment groups handle the highest number of incident records?
2. Which assignment groups have the highest average incident resolution time?
3. Which assignment groups have the highest average reassignment count?
4. Which assignment groups have the highest average system modification count?
5. How does the average resolution time vary across different priority levels?
6. How many incident records are there in each priority level, and what is the total resolution time?

**Analysis Techniques:** GroupBy, Aggregation, Sorting, Treemap.

#### 📑 3.5 Pivot Table Analysis

1. How are incident records distributed across different priority levels and assignment groups?
2. How does the average resolution time vary across different assignment groups and priority levels?

**Analysis Techniques:** Pandas Pivot Tables and Heatmap.

#### 📅 3.6 Time-Based Analysis

1. How do incident records trend over time based on their opening dates?
2. How does the monthly distribution of incident records vary across different priority levels?
3. How are incident records distributed across different days?

**Visualization Techniques:** Line Chart, Stacked Area Chart, Calendar Heatmap.

## 💡 Phase 4: Insights, Recommendations and Conclusion

### 🔎 Key Findings

- Moderate priority incidents account for the highest number of records.
- Group70 handles the highest number of incidents, with 38,919 records.
- March, April, and May 2016 recorded the highest incident volumes.
- Reassignment count and system modification count show a moderate positive correlation of 0.495.
- Resolution time has weak correlations with reassignment count (0.063), reopen count (0.016), and system modification count (0.121).
- No clear linear relationship was observed between reassignment count and resolution time.

### 📌 Business Insights

- Moderate priority incidents contribute significantly to the overall IT support workload.
- The high incident volume handled by Group70 highlights the importance of monitoring assignment group workload.
- Missing assignment group information indicates a need for improved incident classification and data recording.
- Higher incident volumes during certain months may require additional resource planning.
- Incident resolution time may depend on multiple factors rather than a single numerical variable.

### 🚀 Recommendations

- Regularly monitor moderate priority incidents to ensure timely resolution.
- Review workload distribution across assignment groups.
- Improve assignment group classification and data recording.
- Plan sufficient resources during periods of high incident volume.
- Improve initial incident classification to minimize unnecessary reassignments.
- Monitor multiple factors affecting incident resolution performance.

### ⚠️ Limitations

- The analysis is based on a single IT incident dataset and may not represent all IT service management environments.
- Some original fields contained a high number of missing values, which were replaced with 'Unknown'.
- The dataset covers a limited period from February 2016 to February 2017.
- Some records contained negative resolution time values, indicating possible timestamp data quality issues.
- External factors affecting incident resolution were not included in the analysis.

### 📝 Conclusion

This project focused on analyzing IT incident records to understand incident distribution, reassignment patterns, resolution performance, and trends over time.

The analysis identified moderate priority incidents as the most common category and Group70 as the assignment group handling the highest number of incidents. It also revealed a moderate positive correlation between reassignment count and system modification count, while resolution time showed weak correlations with the other numerical variables.

The findings provide useful insights into incident workload distribution and resolution performance. The recommendations can help IT support teams improve incident assignment, workload management, data quality, and overall service efficiency.

Overall, this project demonstrates how data cleaning, exploratory data analysis, and visualization can support better decision-making in IT Service Management.

---

## 📌 Project Information

| Category | Details |
|---|---|
| Project Title | IT Service Management (ITSM) – IT Incident Analysis and Resolution Performance |
| Project Category | Data Analytics |
| Domain | IT Service Management |
| Programming Language | Python |
| Environment | Jupyter Notebook |
| Analysis Type | Exploratory Data Analysis (EDA) |

**Thank you for visiting this project!**
