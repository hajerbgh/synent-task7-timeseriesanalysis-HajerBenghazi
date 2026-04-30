# 🟡 Task 7: Time Series Analysis – Amazon Stock Price

**Synent Technologies** – Data Science Internship Program

---

## 👤 Author

**Hajer Benghazi**

---

## 📋 Problem Statement

Analyze time-based trends in **Amazon (AMZN)** stock price data to identify:

- Long-term trends
- Seasonal patterns
- Volatility behavior
- Key trading signals (Golden Cross / Death Cross)

---

## 📊 Dataset Details

| Property            | Description                                     |
| ------------------- | ----------------------------------------------- |
| **Dataset**         | AMZN.csv                                        |
| **Source**          | Amazon Stock Historical Data                    |
| **Features**        | Date, Open, High, Low, Close, Adj Close, Volume |
| **Target Variable** | Close Price                                     |

---

## 🎯 Objectives

- [x] **Trend Analysis** – Moving Averages (50-day & 200-day)
- [x] **Daily Returns** – Distribution & volatility
- [x] **Seasonality Detection** – Time series decomposition
- [x] **Monthly Patterns** – Boxplot analysis by month
- [x] **Stationarity Test** – Augmented Dickey-Fuller (ADF)
- [x] **Volatility Analysis** – 30-day rolling volatility
- [x] **Trading Signals** – Golden Cross / Death Cross detection

---

## 🛠️ Tools & Libraries

| Tool        | Purpose                              |
| ----------- | ------------------------------------ |
| Python 3.x  | Programming Language                 |
| Pandas      | Data manipulation                    |
| NumPy       | Numerical operations                 |
| Matplotlib  | Visualization                        |
| Seaborn     | Statistical plots                    |
| Statsmodels | Time series decomposition & ADF test |

---

## 📈 Key Insights

### 1. 📈 Trend Analysis

- **50-day and 200-day Moving Averages** reveal long-term direction
- **Golden Cross** (50 MA > 200 MA) = Bullish signal
- **Death Cross** (50 MA < 200 MA) = Bearish signal

### 2. 📊 Daily Returns

- Mean daily return analysis
- Volatility measurement (standard deviation)
- Identification of extreme gain/loss days

### 3. 🔍 Seasonality Detection

- **12-month decomposition** reveals yearly patterns
- Trend component shows overall growth trajectory
- Seasonal component highlights recurring monthly effects

### 4. 📅 Monthly Patterns

- Boxplot analysis shows price distribution by month
- Identifies months with higher/lower typical prices

### 5. 🧪 Stationarity

- ADF test determines if the series is stationary
- Stationary = predictable statistical properties over time

### 6. 📉 Volatility

- 30-day rolling volatility shows market uncertainty periods
- Identifies high-risk trading periods

---

## 📁 Repository Structure
📁 synent-task7-timeseriesanalysis-HajerBenghazi/
├── 📄 README.md
├── 📓 time_series_analysis.ipynb
├── 📄 requirements.txt
├── 📄 AMZN.csv
└── 📁 visualizations/
├── closing_price.png
├── moving_averages.png
├── daily_returns.png
├── decomposition.png
├── seasonality_boxplot.png
└── volatility.png



---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/hajerbgh/synent-task7-timeseriesanalysis-HajerBenghazi.git

# Navigate to the directory
cd synent-task7-timeseriesanalysis-HajerBenghazi

# Install dependencies
pip install -r requirements.txt

# Open Jupyter Notebook
jupyter notebook time_series_analysis.ipynb
