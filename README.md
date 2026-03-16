# Fashion Trend-to-Inventory Alignment System
### End-to-End Analytics Project | Fashion Retail & D2C | Indian Market

---

## Business Problem

Indian fashion D2C brands and marketplaces lose an estimated 18–25% of potential
seasonal revenue due to misalignment between emerging trend demand and physical
inventory position. Buying teams place purchase orders 45–90 days before a trend
peaks, using intuition rather than data signals. By the time a trend is visibly
popular, inventory is either absent (stockout) or already over-committed on a
dying trend (deadstock).

This project builds an end-to-end analytics system that:
- Ingests social trend signals and maps them against inventory position
- Calculates the buying opportunity window before a trend peaks
- Issues early warnings before inventory gaps become revenue losses
- Predicts dead stock risk and stockout probability at SKU level

---

## Tech Stack

| Layer | Tools |
|---|---|
| Data Generation | Python (Pandas, NumPy, Faker) |
| Database | PostgreSQL 17 |
| Analysis | Python (Jupyter), SQL |
| Machine Learning | Scikit-learn, XGBoost, Gradient Boosting |
| Visualization | Power BI |
| Version Control | Git, GitHub |

---

## Dataset

Synthetic but realistic dataset modelled on Indian fashion retail patterns:

| Table | Rows | Description |
|---|---|---|
| products | 1,170 | Master SKU catalog - 10 brands, 6 categories |
| trend_signals | 2,080 | Weekly trend scores for 20 trends over 2 years |
| inventory | 122,850 | Weekly stock snapshots per SKU |
| sales_transactions | 120,000 | Individual sale records across 18 cities |
| purchase_orders | 8,000 | PO history with supplier delays |
| social_signals | 37,440 | Platform-wise trend mentions (Instagram, Pinterest etc.) |
| trend_sku_mapping | 1,200 | Trend to SKU relevance bridge |
| **TOTAL** | **292,740** | |

---

## Project Architecture
```
Phase 1 → Dataset Generation        Python - 7 tables, 292,740 rows
Phase 2 → PostgreSQL Database        Schema, loading, 15 analysis queries
Phase 3 → Exploratory Data Analysis  9 EDA plots, business insights
Phase 4 → ML Models                  4 models - stockout, decay, deadstock, buying
Phase 5 → Power BI Dashboard         8 pages, executive-level visuals
```

---

## Machine Learning Models

### Model 1 - Stockout Risk Classifier
- **Algorithm:** Random Forest
- **Target:** Will this SKU experience a stockout?
- **AUC:** 1.00 | **CV AUC:** 0.999
- **Key Features:** avg_weekly_qty, avg_weeks_cover, avg_trend_score

### Model 2 - Trend Decay Predictor
- **Algorithm:** Gradient Boosting Regressor
- **Target:** Predict next week trend score
- **R²:** 0.992 | **MAE:** 0.022
- **Key Features:** score_lag1, score_roll4_mean, score_wow_change

### Model 3 - Dead Stock Risk Scorer
- **Algorithm:** XGBoost Classifier
- **Target:** Will this SKU become dead stock?
- **AUC:** 1.00 | **CV AUC:** 0.999
- **Key Features:** avg_weeks_cover, avg_trend_score, avg_weekly_qty

### Model 4 - Buying Window Opportunity Scorer
- **Algorithm:** XGBoost Classifier
- **Target:** Is this a high buying opportunity window?
- **AUC:** 0.9999 | **CV AUC:** 0.9999
- **Key Features:** trend_score, weeks_to_peak, buying_window, relevance_score

> Note: High AUC scores are expected for synthetic data where patterns are
> deterministic. In production with real-world data, expect AUC of 0.78–0.88.

---

## Key Business Insights

- **₹30.4 Crore** total revenue across 2 years, 18 cities, 6 channels
- **49.7% gross margin** - healthy but threatened by 19.4% return rate
- **348 SKUs (29.7%)** identified as dead stock risk - inventory value at risk
- **148 SKUs** flagged as Trend Dying with high inventory cover
- **H&M India & Urbanic** lead revenue; **Zudio** leads volume
- **D2C Website & Myntra** are top channels; Meesho has highest return rate
- **Mumbai, Delhi, Bangalore** drive 40%+ of total revenue
- **Festive season** generates highest revenue; Monsoon has lowest return rate
- **Average supplier lead time: 60 days** - critical for trend window calculations
- **Instagram** is the strongest early trend signal platform

---

## Power BI Dashboard - 8 Pages

| Page | Description |
|---|---|
| 1. Executive Summary | Top-line KPIs, weekly revenue trend, brand revenue |
| 2. Trend Intelligence | Lifecycle curves, phase distribution, social signals |
| 3. Inventory Gap Analysis | Gap scores, action flags, danger zone scatter |
| 4. ML Risk Scores | Dead stock risk, stockout risk, SKU status matrix |
| 5. Brand & Channel | Revenue by brand/segment, margin heatmap, channel analysis |
| 6. Geographic Intelligence | City revenue, trend sensitivity, regional breakdown |
| 7. Supplier & Supply Chain | Delay rates, lead times, supplier grades, PO timeline |
| 8. Seasonal Intelligence | Season revenue, category heatmap, return rate by season |

---

## SQL Analysis — 15 Queries

| Query | Business Question |
|---|---|
| Q1 | Trend phase distribution |
| Q2 | Top 10 rising trends right now |
| Q3 | Trend-to-inventory gap analysis (core query) |
| Q4 | Dead stock early warning |
| Q5 | Buying window calculator |
| Q6 | Brand-wise revenue and margin |
| Q7 | Channel performance analysis |
| Q8 | Geographic trend sensitivity |
| Q9 | Seasonal inventory vs sales alignment |
| Q10 | Supplier lead time and delay analysis |
| Q11 | Social signal momentum by platform |
| Q12 | Category trend alignment score |
| Q13 | Weekly revenue time series |
| Q14 | Stockout impact analysis |
| Q15 | Executive KPI summary |

---

## Project Structure
```
fashion-trend-inventory-analytics/
│
├── Data/
│   ├── Raw/                         ← 7 generated CSV files
│   └── Processed/                   ← 15 Power BI export files + ML scores
│
├── Notebooks/
│   ├── 01_data_generation.ipynb     ← Dataset generation
│   ├── 02_eda.ipynb                 ← Exploratory data analysis
│   ├── 03_ml_models.ipynb           ← 4 ML models
│   ├── 04_powerbi_prep.ipynb        ← Power BI data exports
│   ├── EDA Plots/                   ← 9 EDA visualizations
│   └── ML Plots/                    ← 4 ML model plots
│        Models/                     ← 4 saved ML model files
│
├── SQL/
│   ├── 01_schema.sql                ← Database schema
│   ├── 02_verify_load.sql           ← Data verification
│   └── 03_analysis_queries.sql      ← 15 business queries
│
├── Dashboard/
│   └── fashion_trend_dashboard.pbix ← Power BI dashboard
│
└── README.md
```

---

## How to Run

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/fashion-trend-inventory-analytics.git
cd fashion-trend-inventory-analytics
```

### 2. Install dependencies
```bash
pip install pandas numpy faker scikit-learn xgboost prophet matplotlib seaborn plotly psycopg2-binary sqlalchemy openpyxl
```

### 3. Generate dataset
```
Run Notebooks/01_data_generation.ipynb
```

### 4. Set up PostgreSQL
```
Create database: fashion_trend_db
Run SQL/01_schema.sql
Run Notebooks/01_data_generation.ipynb → Cell 11 (data loader)
```

### 5. Run analysis
```
Run Notebooks/02_eda.ipynb
Run Notebooks/03_ml_models.ipynb
Run Notebooks/04_powerbi_prep.ipynb
```

### 6. Open dashboard
```
Open Dashboard/fashion_trend_dashboard.pbix in Power BI Desktop
```

---

## Target Companies

This project directly addresses problems faced by:
- **D2C Startups:** Bewakoof, Snitch, The Souled Store, Urbanic, FabAlley
- **Marketplaces:** Myntra, Ajio, Meesho, Amazon Fashion
- **Traditional Retail D2C:** Manyavar, FabIndia, Biba, W, Libas
- **Fast Fashion:** Zudio, H&M India, Styli, Virgio

---

## Author

**Mohsin Raza**
Data Analyst | Fashion Retail & D2C Analytics

[LinkedIn](https://linkedin.com/in/yourprofile) |
[GitHub](https://github.com/yourusername)

---

*Built as part of an end-to-end analytics portfolio targeting
entry-level Data Analyst roles in Indian Fashion Retail & D2C.*
