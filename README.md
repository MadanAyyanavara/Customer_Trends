# Customer Shopping Behavior Analysis

## Project Overview
This repository contains a comprehensive, end-to-end data analytics project focused on analyzing customer shopping behavior. The project demonstrates an industry-standard workflow, including data preparation, exploratory data analysis (EDA), relational database modeling, and interactive business intelligence reporting.

The analysis is designed to translate raw transactional data into actionable strategic insights, covering critical stages of the data lifecycle to support data-driven decision-making in a retail context.

## Core Objectives
*   **Data Preparation & EDA (Python)**: Cleaning, transforming, and exploring raw datasets to identify patterns and anomalies.
*   **Relational Data Analysis (SQL)**: Migrating processed data to a relational database and executing complex queries to extract insights on customer segmentation, loyalty, and purchasing drivers.
*   **Data Visualization (Power BI)**: Developing an interactive dashboard to communicate key performance indicators (KPIs) and trends to stakeholders.
*   **Strategic Reporting**: Documenting findings and providing actionable business recommendations in professional report and presentation formats.

## Technologies Used
*   **Python**: Pandas, NumPy, Matplotlib, Seaborn
*   **SQL**: MySQL / PostgreSQL / SQL Server (for complex querying and data management)
*   **Power BI**: Data modeling and interactive dashboard creation
*   **Jupyter Notebook**: For documented data exploration and cleaning

## Repository Structure
*   `Customer_Shopping_Behavior_Analysis.ipynb`: Python notebook for data cleaning and initial exploratory analysis.
*   `customer_behavior_sql_queries.sql`: SQL scripts for business-critical data extraction and analysis.
*   `customer_behavior_dashboard.pbix`: Power BI project file containing the interactive visualization dashboard.
*   `Customer Shopping Behavior Analysis.pdf`: Detailed final project report.
*   `Customer-Shopping-Behavior-Analysis.pptx`: Presentation deck for stakeholders.
*   `customer_shopping_behavior.csv`: The raw dataset used for this project.
*   `Business Problem Document.pdf`: Documentation outlining the initial scope and business requirements.

## Implementation Guide

### 1. Environment Setup
Clone the repository to your local machine:
```bash
git clone https://github.com/MadanAyyanavara/Customer_Trends.git
cd Customer_Trends
```

### 2. Data Processing
Open `Customer_Shopping_Behavior_Analysis.ipynb` in a Jupyter environment. This notebook handles:
*   Initial data exploration.
*   Data cleaning and type conversion.
*   Preparation of the data for SQL ingestion.

### 3. SQL Analysis
1. Load the cleaned data from the Python environment into your preferred SQL database.
2. Execute the queries found in `customer_behavior_sql_queries.sql` to generate specific business metrics and insights.

### 4. Visualization
Open `customer_behavior_dashboard.pbix` in Power BI Desktop. Connect it to your SQL data source or the local CSV to view the interactive visualizations and performance metrics.

## License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

