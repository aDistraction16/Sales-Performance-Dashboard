# Sales Performance Dashboard - Data Analysis Project

![Project Status](https://img.shields.io/badge/Status-Dashboard%20Complete-success)
![Python](https://img.shields.io/badge/Python-3.8+-blue)
![Data Analysis](https://img.shields.io/badge/Data%20Analysis-Pandas-orange)
![Visualization](https://img.shields.io/badge/Visualization-Matplotlib%2FSeaborn-red)
![Dashboard](https://img.shields.io/badge/Dashboard-Power%20BI-yellow)

## 📊 Project Overview

This project demonstrates a complete data analysis workflow for sales performance analysis, from initial data cleaning to actionable business insights. The analysis follows a structured approach simulating real-world business intelligence projects.

> **Note:** The business scenario and stakeholder details are hypothetical and created to demonstrate professional data analysis methodology. The dataset used is real sales data from Kaggle's "Superstore Sales" dataset.

## 🎯 Business Objective

**Problem:** Sales team missed Q3 revenue targets, leadership needs data-driven insights for strategic decisions.

**Goal:** Create a comprehensive sales performance analysis to guide Q4 resource allocation strategy.

## 📊 Dashboard Preview

![Superstore Sales Dashboard](outputs/dashboards/power_bi_dashboard_screenshot.png)

*Interactive Power BI dashboard featuring executive KPIs, category breakdowns, regional analysis, and monthly trends with dynamic filtering capabilities.*

## 📈 Key Findings

- **Total Sales:** $2.3M across 4-year period (2015-2017)
- **Best Performing Region:** West (leading in total sales)
- **Top Revenue Category:** Technology products
- **Key Insight:** East region shows strength in high-value Technology sales
- **Customer Strategy:** "Whale" customers (high-value, infrequent buyers) identified as key segment

## 🗂️ Project Structure

```
├── data/
│   ├── 00_raw/                 # Original dataset
│   ├── 01_cleaned/             # Processed data after cleaning
│   └── 02_final/               # Dashboard-ready data
├── notebooks/
│   ├── 01_initial_inspection_and_data_cleaning.ipynb    # Data exploration & cleaning
│   └── 02_analysis_visualization.ipynb                  # Analysis & insights
├── outputs/
│   ├── dashboards/             # Completed dashboard files
│   │   ├── Sales Dashboard.pbix           # Interactive Power BI dashboard
│   │   └── Sales_Performance_Dashboard.xlsx  # Excel dashboard for offline access
│   └── visualizations/         # Generated charts & graphs (7 PNG files)
├── WORKFLOW.md                 # Detailed project workflow
└── README.md                   # Project documentation
```

## 🔧 Technologies Used

- **Python 3.8+**
- **Pandas** - Data manipulation and analysis
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical data visualization
- **Jupyter Notebooks** - Interactive development environment
- **Power BI** - Interactive dashboard development
- **Excel** - Alternative dashboard format for stakeholder access

## 📋 Analysis Workflow

### Stage 1: Requirements Gathering ✅
- Defined business problem and objectives
- Identified key stakeholders and success metrics
- Established analytical questions to answer

### Stage 2: Data Retrieval ✅
- Source: Kaggle "Superstore Sales" dataset
- 9,800 sales transaction records
- 18 columns including sales, geographic, and product data

### Stage 3: Data Cleaning & Preparation ✅
- **Major Challenge:** Mixed date formats (MM/DD/YYYY and DD/MM/YYYY)
- **Solution:** Custom date conversion function
- **Result:** 100% successful date conversion, 0 null values
- Missing values handled appropriately
- Data types standardized

### Stage 4: Analysis & Insights ✅
- Descriptive analysis revealing key performance metrics
- Diagnostic analysis uncovering regional and product patterns
- Customer behavior analysis identifying high-value segments
- Generated 6 publication-ready visualizations

### Stage 5: Dashboard Development ✅
- Interactive Power BI dashboard with executive and operational views
- Excel dashboard for offline stakeholder access
- All visualizations integrated into dashboard interfaces

## 🖼️ Visualizations Generated

1. **Quarterly Sales Performance** - Trend analysis across quarters
2. **Sales by Product Category** - Revenue comparison by product type
3. **Regional Sales Analysis** - Geographic performance breakdown
4. **Monthly Sales Trends** - Month-over-month growth patterns
5. **Regional Product Preferences** - Category performance by region
6. **Customer Behavior Analysis** - Sales volume vs. order frequency
7. **Sub-Category Performance** - Average sales value ranking

All visualizations saved as high-quality PNG files (300 DPI) in `outputs/visualizations/`

## 📊 Dashboard Deliverables

### Power BI Interactive Dashboard (`Sales Dashboard.pbix`)
- **Executive Summary View:** High-level KPIs and trends for leadership
- **Operational Deep Dive:** Detailed filters for region, product, and time analysis
- **Interactive Features:** Dynamic filtering, drill-down capabilities, real-time data refresh
- **Target Users:** Sales leadership, regional managers, executive team

### Excel Dashboard (`Sales_Performance_Dashboard.xlsx`)
- **Static Summary:** Key metrics and charts for offline analysis
- **Stakeholder Access:** Available for team members without Power BI licenses
- **Printable Format:** Ready for meeting handouts and presentations
- **Compatibility:** Works across all Microsoft Office versions

## 💡 Key Business Insights

### 🎯 Strategic Recommendations

1. **Focus on High-Value Products**
   - Prioritize copiers and high-ticket items over high-volume, low-value products
   - Single copier sale > dozens of smaller transactions

2. **Regional Strategy Optimization**
   - Leverage East region's strength in Technology sales
   - Tailor marketing campaigns by regional preferences

3. **Customer Segmentation**
   - Implement VIP program for "whale" customers
   - Assign dedicated account managers to high-value, infrequent buyers

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas matplotlib seaborn jupyter
```

### Running the Analysis
1. Clone this repository
2. Ensure data files are in the correct directories
3. Run notebooks in sequence:
   - `01_initial_inspection_and_data_cleaning.ipynb`
   - `02_analysis_visualization.ipynb`

### Data Requirements
- Raw sales data should be placed in `data/00_raw/raw_sales_data.csv`
- Ensure data contains required columns: Order Date, Ship Date, Sales, Region, Category, etc.

## 📊 Sample Results

- **Data Quality:** 9,800 clean records ready for analysis
- **Coverage:** 4 years of sales data across 4 regions
- **Categories:** 3 main product categories with multiple sub-categories
- **Output:** 7 professional visualizations + 2 complete dashboards (Power BI & Excel)
- **Business Impact:** 3 strategic recommendations with quantified insights

## 📝 Documentation

Detailed workflow documentation available in [`WORKFLOW.md`](WORKFLOW.md)

## 🤝 Contributing

This project demonstrates data analysis methodology. Feel free to:
- Fork the repository
- Suggest improvements to analysis techniques
- Share insights on visualization best practices

## 📄 License

This project is for educational and portfolio demonstration purposes.

---

**Author:** Maverick Adrian Barroso
**Date:** October 2025  
**Status:** Dashboard Complete