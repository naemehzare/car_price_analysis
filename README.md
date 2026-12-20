# 🚗 Iranian Car Price — Exploratory Data Analysis

An exploratory data analysis (EDA) project on a dataset of Iranian cars using Python, Pandas, Matplotlib, and Seaborn.

## ✨ What's Covered

- 📥 Loading and inspecting the dataset (`cars.xlsx`)
- 🧹 Checking data types and missing values
- 📊 Summary statistics (`describe`, `info`)
- 🚘 Average price by car model
- 📈 Data distribution and visualizations

## 📋 Prerequisites

- Python 3.8+
- Jupyter Notebook / JupyterLab

## 🚀 Installation & Run

### 1. Clone the project

```bash
git clone https://github.com/USERNAME/car-price-analysis.git
cd car-price-analysis
```

### 2. Create a virtual environment (optional but recommended)

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# Linux/macOS
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the dataset

Place `cars.xlsx` in the `data/` directory (or update the path in the notebook).

### 5. Run the notebook

```bash
jupyter notebook car_price_analysis.ipynb
```

## 🗂️ Dataset

The dataset contains information about Iranian cars with the following columns:

| Column | Description |
|--------|-------------|
| `Date` | Year of the record (e.g., 1400) |
| `dfdgh` | Day of the month |
| `month` | Persian month |
| `Milage` | Mileage (km) |
| `VIN` | Vehicle identification number |
| `Made` | Manufacturer (e.g., Iran Khodro, Saipa) |
| `Model` | Car model (e.g., Peugeot 206, Pride) |
| `Type` | Body type (Sedan, Hatchback) |
| `Price` | Car price |
| `Order` | Base/order price |
| `Explain` | Condition description |

