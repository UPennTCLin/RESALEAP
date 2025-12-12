# RESALEAP

**Real Estate Sales Prediction Dashboard for San Antonio, TX**

A machine learning-powered interactive dashboard that predicts Days on Market (DOM) for residential properties, enabling buyers, sellers, agents, and platforms to make data-driven real estate decisions.

*Final Project - BANA 6920 Machine Learning Applications in Business, Cornell MSBA*

---

## Table of Contents

- [Problem Statement](#problem-statement)
- [Solution Overview](#solution-overview)
- [Technical Architecture](#technical-architecture)
- [Data Sources](#data-sources)
- [Model Performance](#model-performance)
- [Dashboard Features](#dashboard-features)
- [Repository Structure](#repository-structure)
- [Setup and Installation](#setup-and-installation)
- [Usage](#usage)
- [Team Contributions](#team-contributions)

---

## Problem Statement

Understanding how long a home will stay on the market is critical for all real estate stakeholders:

| Stakeholder | Value Proposition |
|-------------|-------------------|
| **Buyers** | Time offers strategically and negotiate better prices |
| **Sellers** | Plan capital allocation and moving logistics |
| **Agents** | Provide reliable, data-backed advice to clients |
| **Platforms** | Differentiate through precise, granular predictions |

Existing market tools (Redfin Hot Home, Zillow, Realtor.com) lack the precision, granularity, and real-time integration required to predict exact days to sale.

---

## Solution Overview

RESALEAP is an interactive Tableau dashboard integrated with a Python-based machine learning model that delivers:

- **Accurate DOM Predictions**: 84% R-squared with 26-day mean absolute error
- **Code-Free Interface**: Drag-and-drop property input for instant predictions
- **Granular Insights**: Zip code-level statistics and comparable property analysis
- **Real-Time Integration**: TabPy server connects Tableau directly to the prediction model

---

## Technical Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     RESALEAP Architecture                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐  │
│  │  Data Layer  │───▶│ Model Layer  │───▶│ Presentation     │  │
│  │              │    │              │    │ Layer            │  │
│  │ - Redfin API │    │ - Sklearn    │    │                  │  │
│  │ - BLS Data   │    │ - Random     │    │ - Tableau        │  │
│  │ - Census     │    │   Forest     │    │   Dashboard      │  │
│  │ - Fed Reserve│    │ - Pipeline   │    │ - TabPy Server   │  │
│  │ - Capital IQ │    │   Processing │    │ - Interactive    │  │
│  │              │    │              │    │   Predictions    │  │
│  └──────────────┘    └──────────────┘    └──────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Data Sources

### Primary Data
- **Redfin API**: ~10,000 San Antonio home sales (December 2023 - June 2024)

### Supplementary Data
| Source | Data Type |
|--------|-----------|
| Bureau of Labor Statistics (BLS) | Unemployment rates |
| U.S. Census Bureau | Demographics, education levels |
| Federal Reserve | Interest rates, mortgage indices |
| Capital IQ | Economic indicators |

### Feature Set (18 Variables)

| Category | Features |
|----------|----------|
| **Target** | SaleDays |
| **Property** | price, beds, baths, sqft, yearBuilt, lotSize, hoaDues |
| **Economic** | InterestRate, CPI, MortgageIndex, MortgageDollar, ActiveListings |
| **Demographics** | Unemployment rate, StateUnemploymentRate, BachelorsDegree |
| **Location/Time** | zip, Season |

---

## Model Performance

### Algorithm: Random Forest Regressor

| Metric | Value |
|--------|-------|
| R-squared | 0.84 |
| Mean Absolute Error | 26 days |
| Training/Test Split | 80/20 |

### Key Predictors (by correlation with DOM)
1. CPI (+0.61)
2. Active Listings
3. Mortgage Index
4. Interest Rate (-0.24)
5. Unemployment Rate (-0.23)

### Model Pipeline
```
Data Preprocessing ─▶ Feature Engineering ─▶ StandardScaler ─▶ OneHotEncoder ─▶ RandomForest
     │                      │                     │                  │              │
     ▼                      ▼                     ▼                  ▼              ▼
 Missing values        Outlier removal      Numeric features   Categorical    Hyperparameter
 handled               (95th percentile)    standardized       (zip, season)  tuning via
                                                               encoded        RandomizedSearchCV
```

---

## Dashboard Features

### 1. Zip Code Analytics
- Average days on market by zip code
- Market activity summary statistics
- Geographic distribution visualization

### 2. Comparable Property Analysis
- Historical sold records by zip code
- Property-level details with external links
- Filtering and sorting capabilities

### 3. Prediction Tool
- Code-free drag-and-drop interface
- Input fields: zip code, price, beds, baths, sqft, year built
- Real-time prediction via TabPy integration

---

## Repository Structure

```
RESALEAP/
├── README.md                              # Project documentation
├── DaysonMarket_SAN.ipynb                 # ML model development notebook
│   ├── Data preprocessing and EDA
│   ├── Correlation analysis
│   ├── Model training (Random Forest)
│   ├── Hyperparameter tuning
│   └── TabPy deployment
├── SATX.csv                               # San Antonio real estate dataset
│   └── ~10,000 property records with 18 features
└── BANA6920_Team 7_Mid-Point Individual Project Proposal.pdf
```

---

## Setup and Installation

### Prerequisites
- Python 3.8+
- Anaconda (recommended)
- Tableau Desktop
- TabPy

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/UPennTCLin/RESALEAP.git
   cd RESALEAP
   ```

2. **Create and activate environment**
   ```bash
   conda create -n resaleap python=3.8
   conda activate resaleap
   ```

3. **Install dependencies**
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn tabpy tabpy-tools
   ```

4. **Start TabPy server**
   ```bash
   tabpy
   ```

5. **Run the notebook** to train the model and deploy to TabPy

6. **Connect Tableau** to TabPy at `http://localhost:9004/`

---

## Usage

### Running Predictions

**Via Python:**
```python
test_data = pd.DataFrame([[
    270000,    # price
    3,         # beds
    1,         # baths
    1125,      # sqft
    1984,      # yearBuilt
    4.28,      # InterestRate
    3.09,      # CPI
    3.7,       # Unemployment rate
    59.2,      # BachelorsDegree
    3.7,       # StateUnemploymentRate
    9139,      # ActiveListings
    202.5,     # MortgageIndex
    45.23,     # MortgageDollar
    78231,     # zip
    'Winter'   # Season
]], columns=column_names)

prediction = final_pipeline.predict(test_data)
print(f"Predicted Days on Market: {prediction[0]:.0f} days")
```

**Via Tableau Dashboard:**
1. Open the Tableau workbook
2. Navigate to the Prediction tab
3. Input property details using drag-and-drop controls
4. View predicted days on market

---

## Team Contributions

This project was developed as a collaborative team effort for BANA 6920.

**My Contributions:**
- Redfin API data collection and integration
- Tableau dashboard design and development
- TabPy integration for real-time Python model execution in Tableau

---

## License

This project was developed for academic purposes as part of the Cornell MSBA program.
