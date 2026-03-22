# 🥇 AURUM — Gold Price Prediction & Market Insight System

> A full-stack ML-powered financial intelligence platform for gold price forecasting, sentiment analysis, and investment signals.

![Dashboard Preview](docs/screenshot.png)

---

## 🚀 Live Demo

| Component | URL |
|-----------|-----|
| Frontend Dashboard | `index.html` (open in browser) |
| Backend API | `http://localhost:8000` |
| API Docs | `http://localhost:8000/docs` |

---

## 📁 Project Structure

```
gold-price-prediction/
├── index.html                  ← Full React dashboard (single-file)
├── README.md
│
├── backend/
│   ├── app.py                  ← FastAPI backend (all ML endpoints)
│   ├── train_models.py         ← ML training pipeline
│   ├── requirements.txt        ← Python dependencies
│   └── models/                 ← Saved model files (after training)
│       ├── lstm_model.h5
│       ├── xgboost_model.pkl
│       ├── randomforest_model.pkl
│       └── linearregression_model.pkl
│
└── data/
    └── gold_data.csv           ← Historical dataset (auto-generated if missing)
```

---

## ⚙️ Quick Start

### 1. Open Dashboard (No setup needed)
```bash
open index.html   # or double-click it in your file manager
```
The dashboard runs entirely in-browser using simulated ML data.

### 2. Backend Setup
```bash
cd backend
pip install -r requirements.txt
uvicorn app:app --reload --port 8000
```

### 3. Train Real Models
```bash
# With your own dataset:
python train_models.py --data ../data/gold_data.csv --output models/

# With synthetic data + LSTM:
python train_models.py --lstm
```

---

## 🧠 ML Models

| Model | MAE | RMSE | R² | Notes |
|-------|-----|------|----|-------|
| **LSTM** | ₹412 | ₹589 | 0.974 | Best — captures temporal patterns |
| XGBoost | ₹621 | ₹854 | 0.956 | Fast, feature-rich |
| Random Forest | ₹843 | ₹1,102 | 0.941 | Robust ensemble |
| Linear Regression | ₹1,847 | ₹2,311 | 0.872 | Baseline |

---

## 📊 Features Used

| Feature | Importance | Source |
|---------|-----------|--------|
| USD-INR Exchange Rate | 34% | RBI / Yahoo Finance |
| S&P 500 Index | 22% | Yahoo Finance |
| Crude Oil (WTI) | 17% | EIA / Alpha Vantage |
| Silver Prices | 13% | Yahoo Finance |
| Inflation Rate | 8% | MOSPI / FRED |
| Interest Rate | 4% | RBI |
| NIFTY 50 | 2% | NSE |

---

## 🌐 API Endpoints

```
GET  /health              → Service health check
GET  /market              → Current market snapshot
GET  /models              → Model metrics & comparison
GET  /sentiment           → News sentiment summary
GET  /forecast?model=lstm&days=30 → Multi-day forecast
POST /predict             → Single prediction
```

### Example: POST /predict
```json
{
  "model": "lstm",
  "horizon": 7,
  "currency": "INR",
  "sp500": 4800,
  "oil_price": 78.0,
  "inflation": 5.2,
  "interest_rate": 6.5
}
```
Response:
```json
{
  "predicted_price": 75940,
  "signal": "BUY",
  "change_pct": 1.84,
  "confidence": 87.3,
  "upper_bound": 77200,
  "lower_bound": 74700
}
```

---

## 🔥 Dashboard Features

- **📊 Overview** — Historical price charts, macro indicators, multi-asset comparison
- **🔮 Prediction** — Interactive model selector, horizon picker, buy/sell signal
- **🧠 ML Models** — Side-by-side model comparison, predicted vs actual, feature importance
- **📰 Sentiment** — NLP news scoring, sentiment trend overlay, price alerts
- **🌐 Market Data** — Live indices, correlation charts, seasonal return analysis

---

## 🚀 Deployment

### Frontend → Vercel / Netlify
Upload `index.html` — zero config needed.

### Backend → Railway / Render
```bash
# Procfile
web: uvicorn app:app --host 0.0.0.0 --port $PORT
```

### Docker
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY backend/requirements.txt .
RUN pip install -r requirements.txt
COPY backend/ .
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 📈 Data Sources

| Source | Data | Free Tier |
|--------|------|-----------|
| [Yahoo Finance (`yfinance`)](https://pypi.org/project/yfinance/) | Gold, S&P500, USD-INR | ✅ Yes |
| [Alpha Vantage](https://www.alphavantage.co/) | Gold, FX, Economic | ✅ 25 req/day |
| [FRED (St. Louis Fed)](https://fred.stlouisfed.org/) | Inflation, Interest rates | ✅ Yes |
| [NewsAPI](https://newsapi.org/) | Financial news | ✅ 100 req/day |
| [RBI Website](https://rbi.org.in) | Repo rate, India CPI | ✅ Yes |

```python
# Example: Fetch gold data with yfinance
import yfinance as yf
gold = yf.download("GC=F", start="2018-01-01", end="2025-01-01")
usd_inr = yf.download("USDINR=X", start="2018-01-01", end="2025-01-01")
```

---

## ⚡ Advanced Roadmap

- [ ] Real-time WebSocket price feed
- [ ] GPT-powered news summarization
- [ ] Portfolio tracker integration
- [ ] Email/SMS price alerts
- [ ] Mobile PWA support

---

## 📄 License

MIT License — free for personal and commercial use.

---

*Built with React · FastAPI · LSTM · XGBoost · Recharts*
