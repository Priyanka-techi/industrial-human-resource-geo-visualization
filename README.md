# 📊 Industrial Human Resource Geo-Visualization

A Streamlit dashboard for analyzing and visualizing the industrial workforce distribution across Indian states using data preprocessing, NLP-based industry classification, and interactive Plotly charts.

---

## 🧭 Problem Statement

In India, the industrial classification of the workforce is essential for understanding the distribution of the labor force across various sectors. The classification of **main workers** and **marginal workers** (other than cultivators and agricultural laborers) by sex, section, division, and class has traditionally been used to understand economic status and employment trends. However, current data may not accurately reflect the present state of the workforce.

This project aims to update, clean, and visualize this data to provide relevant and accurate insights for **policy making and employment planning**.

---

## 🛠️ Tech Stack

| Category | Tools / Libraries |
|---|---|
| Language | Python 3.10+ |
| Dashboard | Streamlit |
| Visualization | Plotly Express |
| Data Handling | Pandas, NumPy |
| NLP | Custom keyword-based NLP (NLTK-compatible) |
| Storage | CSV files (state-wise) |

---

## 📁 Project Structure

```
Industrial_HR_Geo_Visualization MP 6/
│
├── app.py                  ← Main Streamlit dashboard application
├── test.py                 ← Script to test the pipeline independently
├── requirements.txt        ← Python dependencies
├── README.md               ← Project documentation (this file)
│
├── data/                   ← State-wise CSV datasets
│   ├── TAMIL_NADU.csv
│   ├── GUJARAT.csv
│   ├── JHARKHAND.csv
│   ├── ARUNACHAL_PRADESH.csv
│   ├── MANIPUR.csv
│   ├── PUDUCHERRY.csv
│   └── TRIPURA.csv
│
├── src/                    ← Modular source code
│   ├── data_loader.py      ← Loads and merges all state CSV files
│   ├── preprocessing.py    ← Cleans column names, derives total workers
│   ├── nlp_analysis.py     ← NLP-based industry category classification
│   └── visualization.py   ← Plotly chart functions
│
└── notebooks/              ← (Reserved for EDA notebooks)
```

---

## ⚙️ Setup & Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Priyanka-techi/industrial-hr-geo-visualization.git
cd "Industrial_HR_Geo_Visualization MP 6"
```

### 2. Create and Activate a Virtual Environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🚀 Usage

### Run the Streamlit Dashboard

```bash
streamlit run app.py
```

The app will open automatically at `http://localhost:8501`.

### (Optional) Test the Pipeline

```bash
python test.py
```

Runs the full data pipeline and opens a standalone Plotly chart to verify everything works correctly.

---

## 🔄 Pipeline Overview

```
data/*.csv
    └──▶ data_loader.py      (merge all CSVs, add state_name column)
              └──▶ preprocessing.py  (normalize column names, derive total_workers)
                        └──▶ nlp_analysis.py   (classify NIC names into industry categories)
                                  └──▶ visualization.py  (generate Plotly charts)
                                            └──▶ app.py   (Streamlit dashboard)
```

---

## 📊 Dashboard Features

| Feature | Description |
|---|---|
| State filter | Select any state from the sidebar dropdown |
| KPI cards | Total, male, and female worker counts |
| Industry distribution | Bar chart of workers by NLP-classified industry category |
| Top industries table | Ranked by total workers in the selected state |
| Gender distribution | Pie chart of male vs female workers |
| Top 5 detailed industries | Horizontal bar chart by NIC name |
| Rural vs Urban workers | Pie chart of rural vs urban distribution |
| Tabbed layout | Overview / Industries / Demographics tabs |

---

## 🧠 NLP Industry Classification

Industry names (`NIC Name` column) are classified into categories using keyword-based NLP (`src/nlp_analysis.py`):

| Category | Keywords Matched |
|---|---|
| Agriculture | crop, animal, farming, growing, agriculture |
| Manufacturing | manufacturing |
| Retail | retail, trade |
| Construction | construction, building |
| Poultry/Fishery | fish, poultry |
| Other | everything else |

---

## 📦 Dataset

The dataset contains **state-wise counts** of industrial classification of main and marginal workers (males and females) across various NIC (National Industrial Classification) categories — including manufacturing, construction, retail trade, fisheries, and more.

Each CSV file in `data/` corresponds to one Indian state or union territory:
- Tamil Nadu, Gujarat, Jharkhand, Arunachal Pradesh, Manipur, Puducherry, Tripura

---

## 📋 Coding Standards

This project follows [PEP 8](https://www.python.org/dev/peps/pep-0008/) Python coding standards:
- Functions are modular and single-responsibility
- All source logic is separated into `src/` modules
- Column names are normalized to `snake_case`
- No hardcoded paths — data folder is scanned dynamically

---

## 📌 Project Evaluation Checklist

- [x] State-wise CSV data loaded and merged dynamically
- [x] Data cleaning and column normalization
- [x] NLP-based industry category classification
- [x] Interactive Plotly visualizations (bar, pie, horizontal bar)
- [x] Streamlit dashboard with sidebar filters and tabbed layout
- [x] KPI metrics (total, male, female workers)
- [x] Rural vs urban distribution chart
- [x] Modular `src/` code structure
- [x] PEP 8 coding standards followed
- [x] README with full workflow and execution steps

---

## 🙋 Author

Priyanka
Project: Industrial Human Resource Geo-Visualization
Domain: Resource Management | EDA | NLP | Visualization
