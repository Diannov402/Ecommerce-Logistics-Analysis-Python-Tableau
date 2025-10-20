# E-commerce Logistics Performance Analysis

## Project Overview

This project is an end-to-end data analysis of an e-commerce company's shipping data. The primary goal was to identify the key factors contributing to delivery delays and to create an executive dashboard in Tableau to communicate these findings to stakeholders.

---

## 📊 Interactive Tableau Dashboard

The final deliverable is an interactive dashboard that summarizes the key performance indicators and analytical insights.

**[Click here to view the interactive dashboard on Tableau Public](https://public.tableau.com/views/Proyecto1_17609667420180/Dashboard1?:language=es-ES&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link))**

![Dashboard Screenshot](dashboard_screenshot.png)

---

## Tools Used

* **Python:** For data cleaning and exploratory data analysis (EDA) using the following libraries:
    * **Pandas:** For data manipulation.
    * **Matplotlib & Seaborn:** For initial data visualization.
* **Tableau:** For creating the final interactive dashboard.
* **Jupyter Notebook (Google Colab):** As the main environment for the analysis.

---

## Key Findings & Insights 💡

My analysis uncovered several critical factors associated with delivery delays:

1.  **Product Weight is a Major Factor:** Delayed shipments are, on average, significantly heavier (median weight of 4674g) than on-time shipments (3231g).
2.  **High Customer Interaction Signals Trouble:** There is a clear negative correlation between the number of customer care calls and on-time delivery. Shipments with 5 or more calls have a delay rate of nearly 50%.
3.  **Prioritization System is Partially Effective:** The system successfully prioritizes "high" importance products, but there is no difference in performance between "low" and "medium" importance items.

---

## The Analysis Process

The project followed a structured data analysis process:

1.  **Data Cleaning & Pre-processing:** Standardized column names and handled data inconsistencies.
2.  **Exploratory Data Analysis (EDA):** Performed a deep dive into the data to understand relationships between variables and the final delivery outcome.
3.  **Dashboard Creation:** Developed a user-friendly dashboard in Tableau to present the key findings in a clear and actionable way.

The complete analysis can be found in the Jupyter Notebook included in this repository.
