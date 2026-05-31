# 📊 Stock Price Analyzer

> A hybrid stock market analysis system that combines **C++ data structures** (Heap & Stack) with **Python machine learning models** to analyze, predict, and visualize stock price movements.

---

## 🧠 About the Project

Stock Price Analyzer is a multi-language project that bridges low-level data structure efficiency with high-level machine learning predictions for stock market analysis.

### What it does

- **C++ Core Engine** — Uses a **Max-Heap** to efficiently track maximum stock prices and identify peak values, and a **Stack** to perform span analysis (how many consecutive days a stock price was less than or equal to today's price). It also computes profit opportunities based on historical price data.

- **Python ML Pipeline** — Trains and compares **three machine learning models** to predict next-day stock prices:
  - 📈 **Linear Regression** — baseline prediction using price features
  - 🌲 **Random Forest** — ensemble model with simulated sentiment features
  - ⚡ **XGBoost** — gradient-boosted model for high-accuracy price change prediction

- **Streamlit Dashboard** — An interactive web dashboard that visualizes:
  - Historical stock price trends
  - Side-by-side model prediction comparisons (Actual vs Predicted)
  - Mean Absolute Error (MAE) metrics for each model

### Data Source

Stock data is fetched using the **Yahoo Finance API (`yfinance`)** for any given ticker symbol (default: `AAPL`) starting from January 2024.

---

## 🗂️ Project Structure

```
Stock-price-analyzer/
│
├── include/                    # C++ header files
│   ├── heap_analysis.h         # Max-Heap for peak price tracking
│   ├── stack_analysis.h        # Stack for price span calculation
│   └── profit_analysis.h       # Profit computation logic
│
├── src/                        # C++ source files
│   ├── main.cpp                # C++ entry point
│   ├── heap_analysis.cpp       # Heap implementation
│   ├── stack_analysis.cpp      # Stack implementation
│   └── profit_analysis.cpp     # Profit analysis implementation
│
├── data/                       # Generated CSVs (after running scripts)
│   ├── features.csv            # Processed feature dataset
│   ├── lr_results.csv          # Linear Regression predictions
│   ├── rf_results.csv          # Random Forest predictions
│   └── xgb_results.csv         # XGBoost predictions
│
├── download_data.py            # Step 1: Download stock data from Yahoo Finance
├── train_linear_model.py       # Step 2a: Train Linear Regression model
├── train_random_forest.py      # Step 2b: Train Random Forest model
├── train_xgboost.py            # Step 2c: Train XGBoost model
├── dashboard.py                # Step 3: Launch Streamlit dashboard
└── README.md
```

---

## ⚙️ How to Run

### Prerequisites

Make sure you have the following installed:

- **Python 3.8+**
- **g++ compiler** (for the C++ component)
- Required Python libraries:

```bash
pip install yfinance pandas scikit-learn xgboost streamlit matplotlib
```

---

### Step 1 — Download Stock Data

This fetches historical stock prices from Yahoo Finance and saves them as `raw_prices.csv`.

```bash
python download_data.py
```

> You can change the `ticker` variable inside `download_data.py` to analyze a different stock (e.g., `"TSLA"`, `"GOOGL"`).

---

### Step 2 — Run the C++ Analyzer

Compile and run the C++ engine to generate `data/features.csv` with heap/stack-derived features (span, max price, min price, profit).

```bash
# Compile
g++ -o main.exe src/main.cpp src/heap_analysis.cpp src/stack_analysis.cpp src/profit_analysis.cpp

# Run
./main.exe
```

> On Windows, use `main.exe` directly. On macOS/Linux, use `./main.exe` or rename to `./main`.

---

### Step 3 — Train the ML Models

Run each training script to generate prediction result CSVs inside the `data/` folder:

```bash
python train_linear_model.py    # Generates data/lr_results.csv
python train_random_forest.py   # Generates data/rf_results.csv
python train_xgboost.py         # Generates data/xgb_results.csv
```

---

### Step 4 — Launch the Dashboard

```bash
streamlit run dashboard.py
```

Open your browser and go to **`http://localhost:8501`** to view the interactive dashboard.

---

## 📊 Dashboard Features

| Section | Description |
|---|---|
| 📈 Stock Price Trend | Line chart of historical closing prices |
| 📊 Model Comparison | Overlaid plot of actual vs predicted prices for all 3 models |
| 📊 Model Errors (MAE) | Side-by-side Mean Absolute Error comparison cards |

---

## 👥 Contributors

| Name | Role |
|---|---|
| **Shrihari** | Project Contributor |
| **Dhairya** | Project Contributor |
| **Utkarsh** | Project Contributor |
| **Jainam** | Project Contributor |
| **Dhyey** | Project Contributor |
| **Yashvabhav** | Project Contributor |

---

## 📄 License

This project was built for academic and learning purposes.
