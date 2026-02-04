
<img width="624" height="359" alt="F1-Image-1" src="https://github.com/user-attachments/assets/74f0c9de-c128-422d-bb82-e83b36424dbc" />



# Yahoo Finance-F1 an Event-Driven ML Project
Analyze whether high-impact Formula 1 race events influence next-day stock behavior of F1-related companies;
Event: F1 Races
Response: Stock Market Prices the following dates

## Project Structure & ML Pipeline

| Project Structure              | ML Pipeline                                                                 |
|-------------------------------|------------------------------------------------------------------------------|
| F1 Race Event                 | Problem definition & event labeling                                          |
| ↓                             |                                                                              |
| Event Feature Engineering     | Feature extraction, aggregation, and normalization                            |
| ↓                             |                                                                              |
| Market Reaction Window (T+1, T+3) | Target construction (returns, volatility) & temporal alignment              |
| ↓                             |                                                                              |
| Statistical / ML Analysis     | Modeling (regression / classification), evaluation, and hypothesis testing   |





f1-event-driven-market-analysis/
│
├── data/
│   ├── f1_events.csv
│   ├── stock_daily.csv
│
├── notebooks/
│   ├── 01_feature_engineering_f1.ipynb
│   ├── 02_market_reaction.ipynb
│   ├── 03_modeling.ipynb
│
├── src/
│   ├── f1_features.py
│   ├── market_features.py
│
├── README.md


# “What’s the data opportunity here?”, this is the translation 👇
 Strategic Data Value of the Partnership

Why this partnership matters from a data & ML perspective:
 #  1. Massive Behavioral Data
  Fan engagement (regions, timing, content interaction)
  Sponsor exposure & brand lift metrics
  Event-driven data (races, highlights, announcements)
➡️ ML Use Case:
Audience segmentation, engagement prediction, churn modeling

#  2. Client Intelligence & Market Signals
One-third of F1 partners are Yahoo Finance-listed companies
Opportunity to correlate:
Market activity
Brand exposure
Investor sentiment
➡️ ML Use Case:
Sentiment analysis, event-based market reaction models, volatility prediction

#  3. Time-Series at Scale (Yahoo Finance × F1)
Financial time-series (prices, volume)
Sports telemetry & event timing
Global audience behavior over time
➡️ ML Use Case:
Time-series forecasting, anomaly detection, regime shift modeling


#  4. Global Reach = Cross-Market Modeling
21 countries = different:
Time zones
Market reactions
Regulatory environments
➡️ ML Use Case:
Multi-market modeling, transfer learning, regional risk modeling

# Yahoo Finance × Mercedes-AMG PETRONAS F1 — Event-Driven ML Pipelines

This repository presents the design of **end-to-end machine learning pipelines** inspired by a strategic partnership between **Yahoo Finance** and the **Mercedes-AMG PETRONAS Formula One Team**.

The project demonstrates how similar ML principles can be applied across **high-frequency motorsport data** and **financial market data** to support real-time decision-making, forecasting, and risk management.

---

## Project Overview

The repository contains **two complementary ML pipelines**:

1. **Mercedes-AMG PETRONAS Formula One Team** — real-time performance optimization and strategy support
2. **Yahoo Finance** — market intelligence, forecasting, and anomaly detection

Both pipelines focus on:

* Time-series modeling
* Event-driven feature engineering
* Robust validation strategies
* Production-ready deployment concepts

---

## 1. ML Pipeline — Mercedes-AMG PETRONAS Formula One Team

### Business Objective

* Improve car and driver performance
* Reduce pit stop time
* Predict component failure
* Support race strategy decisions in real time

---

### Data Sources

* **Telemetry data**: speed, acceleration, engine temperature, tire pressure
* **GPS & track positioning**: lap position, sector timing, racing line deviation
* **Sensor logs**: brake wear, vibration, power unit metrics
* **Weather data**: track temperature, humidity, wind
* **Driver inputs**: throttle, brake, steering angle

---

### Data Ingestion & Storage

* Real-time ingestion using **Kafka / MQTT**
* Time-series storage with **InfluxDB**
* Historical data archived in a **Data Lake (S3)**

---

### Data Cleaning & Preprocessing

* Sensor noise and spike removal
* Time synchronization across multiple sensors
* Missing value imputation
* Feature scaling (StandardScaler / MinMaxScaler)

---

### Feature Engineering

* Lap-level aggregations
* Pace and consistency profiles
* Tire degradation rate estimation
* Weather and track condition interactions

---

### Model Selection

| Objective              | Model Options                    |
| ---------------------- | -------------------------------- |
| Lap time prediction    | Gradient Boosting, XGBoost       |
| Tire degradation       | RNN, LSTM, Time-series models    |
| Reliability prediction | Random Forest, Survival Analysis |
| Strategy optimization  | Reinforcement Learning           |

---

### Training & Validation

* Time-based splits (no random shuffling)
* Session-blocked cross-validation
* Evaluation metrics: RMSE, MAE, Recall (failure detection)

---

### Deployment

* Real-time inference via **FastAPI / Flask**
* Strategy dashboards using **Grafana / Tableau**
* Alerts through Slack or SMS

---

### Monitoring & Retraining

* Data drift detection
* Weekly or post-race retraining
* Continuous performance tracking

---

## 2. ML Pipeline — Yahoo Finance

### Business Objective

* Price and return forecasting
* Market sentiment analysis
* Fraud and anomaly detection
* Risk and volatility monitoring

---

### Data Sources

* **Market data**: OHLC prices, volume, order book depth
* **External signals**: financial news, social media sentiment, macroeconomic indicators

---

### Data Ingestion & Storage

* Tick-level data ingestion
* Streaming pipelines using **Kafka**
* Time-series databases for historical analysis

---

### Data Cleaning

* Outlier detection and removal
* Corporate action adjustments (splits, dividends)
* Timestamp alignment between news and price data

---

### Feature Engineering

* Technical indicators: SMA, EMA, RSI
* Volatility metrics: ATR, rolling standard deviation
* NLP-based sentiment scores

---

### Model Selection

| Objective                   | Model Options          |
| --------------------------- | ---------------------- |
| Short-term price prediction | LSTM, GRU              |
| Trend classification        | Random Forest, XGBoost |
| Model interpretability      | SHAP                   |
| Anomaly detection           | Autoencoders           |

---

### Training & Validation

* Walk-forward validation
* Rolling window retraining
* Metrics: RMSE, MAPE, Sharpe Ratio

---

### Deployment

* Trading signal APIs
* Risk and exposure dashboards
* Compliance and monitoring tools

---

## Why Yahoo Finance × F1? FWONK

Despite operating in different domains, both systems:

* Rely on high-frequency time-series data
* Are driven by real-world events
* Require real-time inference
* Must adapt to data drift and regime change

This project demonstrates how **shared ML architecture principles** scale across sports engineering and global financial markets.

---

## Tech Stack

* **Languages**: Python
* **Data**: Pandas, NumPy
* **ML**: scikit-learn, XGBoost, TensorFlow / PyTorch
* **Streaming**: Kafka, MQTT
* **Databases**: InfluxDB, SQL
* **APIs**: FastAPI, Flask
* **Visualization**: Grafana, Tableau

---
## Setbacks
I initially considered combining F1 telemetry with stock prices, but due to severe time-scale mismatch and lack of intraday equity data, I reframed the project as an event-driven analysis rather than a predictive joint model.

## Disclaimer

This project is **conceptual and educational**. It does not use proprietary data from Yahoo Finance or Mercedes-AMG PETRONAS Formula One Team.
While the potential of FWONK as an investment is acklowledged, there is reason to believe certain AI stocks offer greater upside potential and carry less downside risk. 

---

