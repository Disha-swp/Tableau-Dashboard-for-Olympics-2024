# 🥇 Tableau Visualization Project: Paris 2024 Olympics Medal Tracker

This project transforms a large Kaggle dataset of Olympics medal details into an interactive Tableau dashboard, allowing users to analyze medal distribution by country, event, and category.

## 🌟 STAR Method Project Summary

| Section | Description |
| :--- | :--- |
| **S**ituation | The need to quickly analyze and visualize the complex, multi-dimensional dataset of **Paris 2024 Olympics medal tallies**, which involved granular event, player, and country details spread across a large file. |
| **T**ask | To build an **intuitive, interactive Tableau dashboard** that provides high-level country performance tracking while also allowing deep dives into specific medal categories and events, replacing manual data review. |
| **A**ction | 1. **Data Preparation:** The large Excel/CSV file was cleaned and loaded into Tableau, ensuring proper data types for categorical (Country, Event) and quantitative (Medal Counts) fields. <br> 2. **Visualization:** Developed two primary views: **a detailed text table** for precise medal counts by country/category, and a **Bubble Chart** for an immediate, high-impact visual comparison of countries based on total medals. <br> 3. **Interactivity:** Implemented a **National Olympic Committee/Country Filter** to allow users to isolate individual countries' performance, and used the tables as **action filters** for cross-view highlighting. |
| **R**esult | Successfully created a visually engaging dashboard that enables users to **instantly compare medal counts** (Gold, Silver, Bronze) and **identify top-performing nations** (e.g., USA, China, France) through bubble size, drastically simplifying medal analysis for end-users and stakeholders. |

---

## 🚀 Key Features of the Dashboard

* **Medal Matrix Table:** A detailed cross-tabulation showing the count of Gold, Silver, and Bronze medals for every National Olympic Committee.
* **Weighted Bubble Chart:** Visual representation of total medal count per country, where the **size of the bubble** corresponds to the overall number of medals, allowing for immediate performance ranking.
* **Granular Filters:** A primary country filter at the top allows users to focus the entire dashboard on a single nation (as shown in the header: `National Olympic Committee/Country Filter`).
* **Actionable Data:** The visualizations function as filters, allowing users to click on a country in the table or a bubble in the chart to highlight related data across the dashboard.
* **Category Breakdown:** The accompanying detail table displays event and medal specifics based on user selections.

## 🛠️ Technologies Used

* **Visualization:** Tableau Desktop / Tableau Public
* **Data Source:** Large Excel/CSV file (Kaggle Dataset)

<img width="1149" height="743" alt="image" src="https://github.com/user-attachments/assets/81329dd4-72b5-4503-a7d4-32f8577ff505" />

