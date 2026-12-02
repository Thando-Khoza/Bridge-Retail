# BRIDGE RETAIL

### Retail Business Analytics & Business Intelligence System

Bridge Retail is an end-to-end retail analytics solution developed using Python, SQL, SQLite, Streamlit and Microsoft Power BI.

The project transforms raw customer, product and sales data into structured information, performs data quality validation and business analysis, and presents actionable insights through interactive dashboards.

## Project Overview

Bridge Retail demonstrates the complete analytics workflow, from raw data processing to business intelligence reporting.

**Core Capabilities**

- Data ingestion and validation
- Data cleaning and preparation
- Multi-source data integration
- SQLite database management
- SQL-based business analysis
- Statistical analysis and visualisation
- Interactive Streamlit dashboard
- Microsoft Power BI reporting
- Processed data exports

## Technology Stack

| Category              | Technologies       |
| --------------------- | ------------------ |
| Programming           | Python             |
| Data Analysis         | Pandas             |
| Database              | SQLite, SQL        |
| Visualisation         | Matplotlib         |
| Interactive Dashboard | Streamlit          |
| Business Intelligence | Microsoft Power BI |
| Data Storage          | CSV                |

## Business Insights

The project analyses a fictional retail dataset containing:

| Business Metric    |     Result |
| ------------------ | ---------: |
| Total Customers    |          5 |
| Total Products     |          5 |
| Sales Transactions |          8 |
| Total Revenue      | R35,710.00 |

### Power BI Business Intelligence Dashboard

The Power BI report provides an overview of retail performance through KPI cards and visual analysis.

**Dashboard Preview**

\<p align="center">   \<img src="screenshots/powerbi/01_powerbi_dashboard.png" width="1000" alt="Bridge Retail Power BI Dashboard"> \</p>

### Streamlit Application

The Streamlit application provides an interactive interface for exploring the processed retail data and business insights.

**Application Screenshots**

\<p align="center">   \<img src="screenshots/streamlit/01_streamlit_dashboard.png" width="1000" alt="Streamlit Dashboard Screenshot 1"> \</p>

\<p align="center">   \<img src="screenshots/streamlit/02_streamlit_dashboard.png" width="1000" alt="Streamlit Dashboard Screenshot 2"> \</p>

\<p align="center">   \<img src="screenshots/streamlit/03_streamlit_dashboard.png" width="1000" alt="Streamlit Dashboard Screenshot 3"> \</p>

\<p align="center">
&#x20; \<img src="screenshots/streamlit/04_streamlit_dashboard.png" width="1000" alt="Streamlit Dashboard Screenshot 4">
\</p>

\<p align="center">
&#x20; \<img src="screenshots/streamlit/05_streamlit_dashboard.png" width="1000" alt="Streamlit Dashboard Screenshot 5">
\</p>

\<p align="center">
&#x20; \<img src="screenshots/streamlit/06_streamlit_dashboard.png" width="1000" alt="Streamlit Dashboard Screenshot 6">
\</p>

## Project Structure

```text
Bridge/
│
├── data/
│   ├── raw/
│   └── processed/
│       └── integrated_sales.csv
│
├── database/
│   └── database.py
│
├── src/
│   ├── data_import.py
│   ├── data_validation.py
│   ├── data_cleaning.py
│   ├── data_integration.py
│   ├── data_analysis.py
│   ├── data_visualization.py
│   └── data_export.py
│
├── screenshots/
│   ├── powerbi/
│   │   └── 01_powerbi_dashboard.png
│   │
│   └── streamlit/
│       ├── 01_streamlit_dashboard.png
│       ├── 02_streamlit_dashboard.png
│       ├── 03_streamlit_dashboard.png
│       ├── 04_streamlit_dashboard.png
│       ├── 05_streamlit_dashboard.png
│       └── 06_streamlit_dashboard.png
│
├── main.py
├── app.py
├── Bridge_Retail_Dashboard.pbix
└── README.md
```

## Running the Project

### 1. Clone the Repository

```bash
git clone https://github.com/Thando-Khoza/Bridge.git
cd Bridge
```

### 2. Install Dependencies

```bash
pip install pandas matplotlib streamlit
```

### 3. Run the Main Program

```bash
python main.py
```

### 4. Launch the Streamlit Dashboard

```bash
python -m streamlit run app.py
```

### 5. Open the Power BI Report

Open `Bridge_Retail_Dashboard.pbix` using Microsoft Power BI Desktop.

## Project Purpose

Bridge Retail demonstrates practical capabilities in data engineering, data analysis, database management, SQL, business intelligence and interactive data visualisation.

It represents an end-to-end approach to transforming raw retail data into meaningful business insights.

## Author

**Thandolethu Jason Khoza**

Aspiring Software Developer | Python | SQL | Data Analytics
