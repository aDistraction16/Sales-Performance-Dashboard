## Stage 1: Requirement Gathering (Ask)

> **Note:** The business problem and stakeholder details below are hypothetical and were created to simulate a professional data analysis workflow. This project uses real sales data from Kaggle's "Superstore Sales" dataset.

# Project: Sales Performance Dashboard
# Business Problem & Objective
    - Problem: The sales team missed its Q3 revenue target, and leadership currently lacks the data to quickly diagnose underperformance and make strategic decisions.

    - Objective: To create a performance dashboard that provides a clear, data-driven view of sales performance to guide the resource allocation strategy for Q4 and beyond.

# Key Questions to Answer
    1. How are we tracking against our quarterly revenue targets?
    2. Which products or product categories are the biggest drivers of revenue?
    3. Which sales regions are top-performing, and which are lagging?
    4. What is our month-over-month sales growth trend?

# Stakeholders & Audience
    - Primary: Sarah, Head of Sales.
    - Secondary: Regional Sales Managers and the Executive Leadership team (CEO).

# Key Metrics & KPIs
    - Overall Performance: Total Revenue, Revenue vs. Target.
    - Product Performance: Revenue broken down by Product Category.
    - Regional Performance: Revenue broken down by Sales Region.
    - Team Performance: Revenue by individual Sales Representative.
    - Trend Analysis: Month-over-Month Revenue Growth (%).

# Data Sources
    - Source: The company's internal SQL sales database.
    - Scope: The analysis will use sales transaction data from the last 24 months.

# Deliverable & Success Criteria
    - Deliverable: An interactive dashboard (Power BI) with two views:
        1. An "Executive Summary" view for high-level tracking.
        2. An "Operational Deep Dive" view with filters for region, product, and time.

    - Success Criteria: The dashboard will be considered successful if it is used by the sales leadership team to set and justify their Q4 sales strategy.

## Stage 2: Data Retrieval (Query)

# Connect to the Data Source ✅
    - Dataset used was a CSV file downloaded from a "Superstore Sales" Dataset on Kaggle
    - Raw data location: `data/00_raw/raw_sales_data.csv`
    - Dataset contains 9,800 sales transaction records with 18 columns
    - No SQL queries were written (direct CSV import)

## Stage 3: Data Cleaning & Preparation (Wrangle) ✅

**Notebook:** `01_initial_inspection_and_data_cleaning.ipynb`

# 1. Initial Inspection & Structural Validation ✅
    - Dataset shape: 9,800 rows × 18 columns
    - Key columns: Order ID, Order Date, Ship Date, Customer Name, Region, Category, Sub-Category, Sales
    - Data types validated and corrected

# 2. Handling Missing Values (NaN) ✅
    - Only "Postal Code" column had missing values (11 missing values)
    - Decision: Left postal code missing values as-is (not critical for analysis)

# 3. Correcting Data Types ✅
    - **Major Issue Resolved:** Mixed date formats in Order Date and Ship Date
    - Some dates in MM/DD/YYYY format, others in DD/MM/YYYY format
    - Created custom function `convert_mixed_date_format()` to handle both formats
    - Successfully converted all 9,800 records to proper datetime objects
    - Final result: 0 null values in date columns

# 4. Standardizing and Normalizing Data ✅
    - Categorical variables reviewed - no inconsistencies found
    - Date columns standardized to datetime64[ns] format

# 5. Removing Duplicates ✅
    - No duplicate rows found in the dataset
    - Cleaned data saved to: `data/01_cleaned/cleaned_sales_data.csv`

## Stage 4: Analysis & Insight Generation (Analyze) ✅

**Notebook:** `02_analysis_visualization.ipynb`

# 1. Descriptive Analysis (Getting the Lay of the Land) ✅

## Key Findings:
- **Total Sales:** $2,297,200.86 across all periods
- **Data Coverage:** 4 years of sales data (2015-2017)
- **Geographic Coverage:** 4 regions (West, East, Central, South)
- **Product Portfolio:** 3 main categories (Technology, Furniture, Office Supplies)

## Quarterly Sales Performance:
- Quarterly sales range from ~$400K to ~$700K
- Visualized with properly formatted quarter labels (Q1 2015, Q2 2015, etc.)

## Product Category Performance:
- **Technology:** Highest revenue category
- **Furniture:** Second highest
- **Office Supplies:** Third highest

## Regional Performance:
- **West:** Leading region in sales
- **East:** Second highest performing region
- Sales distribution varies significantly by region

## Month-over-Month Trends:
- Clear seasonal patterns visible
- Growth trends analyzed across 4-year period

# 2. Diagnostic Analysis (The Deep Dive - EDA) ✅

## Regional Product Analysis:
- Cross-analysis of product categories by region
- Technology dominance varies by region
- Regional preferences identified for different product categories

## Customer Behavior Analysis:
- High-sales customers vs. frequent buyers correlation
- Average order value calculated per customer
- Scatter plot visualization showing relationship between order frequency and total sales

## Sub-Category Performance:
- Average sales price calculated for all sub-categories
- Identified highest-value sub-categories
- Performance ranking established

# Key Business Insights & Strategic Recommendations 💡

## Insight 1: Focus on High-Value Products, Not Just High Volume
**Finding:** While items like 'Binders' and 'Paper' sell frequently, products like 'Copiers' have dramatically higher average sale values.

**Strategic Recommendation:** Sales team efforts in Q4 should focus on upselling customers to high-ticket items. A single copier sale could be worth more than dozens of smaller transactions.

## Insight 2: Tailor Regional Strategies
**Finding:** Diagnostic analysis revealed that while the West is the biggest market, the East is a powerhouse for high-value Technology sales.

**Strategic Recommendation:** Marketing and sales campaigns should not be one-size-fits-all. For Q4, focus marketing for technology products specifically in the East to capitalize on this regional strength.

## Insight 3: Nurture Your "Whale" Customers
**Finding:** The most valuable customers are not the most frequent buyers but are "whales" who place large, infrequent orders.

**Strategic Recommendation:** Create a VIP program or assign dedicated account managers to these key customers before the Q4 rush. Engaging this segment could lead to significant, high-value deals.

## Final Dashboard Data Preparation:
- Created optimized dataset for dashboard: `data/02_final/final_dashboard_data.csv`
- Selected 11 key columns for dashboard efficiency
- Maintained 9,800 records with clean, analysis-ready data

# Visualization Assets ✅
- **Generated Visualizations:** 7 high-quality charts saved to `outputs/visualizations/`
  - `quarterly_sales.png` - Quarterly performance trends
  - `sales_by_category.png` - Product category comparison
  - `sales_by_region.png` - Regional performance analysis
  - `monthly_sales_trend.png` - Month-over-month growth patterns
  - `regional_category_sales.png` - Regional product preferences
  - `customer_sales_vs_orders.png` - Customer behavior analysis
  - `avg_sales_per_subcategory.png` - Sub-category performance ranking
- **Quality:** 300 DPI resolution, publication-ready
- **Format:** PNG files optimized for presentations and reports
- **Integration:** All visualizations incorporated into Power BI and Excel dashboards

## Stage 5: Dashboard Development (Visualize) ✅

**Status:** Completed

# Dashboard-Ready Data ✅
- **File Location:** `data/02_final/final_dashboard_data.csv`
- **Data Quality:** Fully cleaned and validated
- **Size:** 9,800 records × 11 columns
- **Key Columns:** Order ID, Order Date, Customer Name, Segment, City, State, Region, Category, Sub-Category, Product Name, Sales

# Dashboard Deliverables ✅
- **Power BI Dashboard:** `outputs/dashboards/Sales Dashboard.pbix`
  - Interactive dashboard with executive summary view
  - Operational deep dive with regional and product filters
  - Real-time data refresh capabilities
- **Excel Dashboard:** `outputs/dashboards/Sales_Performance_Dashboard.xlsx`
  - Static dashboard for stakeholders without Power BI access
  - Summary tables and charts for offline analysis
- **Visualization Assets:** 7 high-quality charts in `outputs/visualizations/`
  - All visualizations integrated into dashboard views

## Stage 6: Stakeholder Communication (Share) ✅

**Status:** Dashboard Completed & Ready for Deployment

# Presentation Planning:
- Target audience: Sarah (Head of Sales), Regional Sales Managers, Executive Leadership
- Key message: Data-driven insights for Q4 strategy
- Supporting evidence: Quantified performance by region, product, and time

# Deliverables Completed:
- **Power BI Interactive Dashboard:** Executive and operational views with filtering capabilities
- **Excel Dashboard:** Offline-accessible summary for all stakeholders
- **Supporting Visualizations:** 7 publication-ready charts for presentations
- **Data Documentation:** Complete workflow and methodology documentation

# Success Metrics:
- Dashboard adoption by sales leadership team
- Use of insights for Q4 sales strategy formulation
- Improved decision-making speed and accuracy

---

## Project Status Summary 📊

✅ **Completed:**
- Requirements gathering and stakeholder alignment
- Data retrieval and quality assessment
- Comprehensive data cleaning and preparation
- Descriptive and diagnostic analysis
- Dashboard data preparation
- Interactive Power BI dashboard development
- Excel dashboard creation
- Visualization asset generation
- Complete project documentation