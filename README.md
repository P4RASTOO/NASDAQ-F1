# 🏎️ NASDAQ-F1 — The Track-to-Street Pipeline: F1 Events & Market Reaction Analysis

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-E11D48?style=for-the-badge&logo=github&logoColor=white)

> **🌐 Live Track-to-Street Explorer:** [https://p4rastoo.github.io/NASDAQ-F1/](https://p4rastoo.github.io/NASDAQ-F1/)  
> **📜 Archived System Design & Partnership Blueprint (`v1`):** [View Original README (`reports/README_legacy_v1.md`)](reports/README_legacy_v1.md)

---

## 🏁 The Story: From the Pit Wall to Wall Street

On a Formula 1 pit wall, engineers don't wait until the end of the season to see what happened—every Grand Prix weekend acts as a live catalyst that triggers immediate strategy updates. In consumer automotive manufacturing, that same closed-loop architecture powers **Software-Defined Vehicles (SDVs)**, where continuous vehicle telemetry drives predictive maintenance and wireless Over-the-Air (OTA) updates.

**NASDAQ-F1** applies that exact **Track-to-Street Pipeline** to financial markets. Instead of treating global sports events and stock charts as separate worlds, this project connects **2024 Formula 1 Grand Prix weekends** directly to **FWONK** (Formula One Group) daily market behavior—measuring how real-world race events ripple into next-day (**T+1**) and multi-day (**T+3**) trading windows.

---

## 🔄 How the Track-to-Street Pipeline Works

### 1. Architectural Parallel (Industry Context)
Modern motorsport and connected-car manufacturers operate on a closed loop: **Signal Capture → Event Detection → Automated Action**. Financial event-driven desks use the same trigger-and-response design when global catalysts hit the calendar.

| Pipeline Stage | 🏎️ Track (F1 Pit Wall) | 🚗 Street (Connected OEM) | 📈 Market (This Repository's Data) |
| :--- | :--- | :--- | :--- |
| **1. Signal & Trigger** | Car sensors & race-weekend events | Fleet telematics & diagnostic alerts | **2024 F1 Race Schedule** (`f1_events_2024.csv`) |
| **2. Feature Alignment** | Lap-by-lap pace & condition deltas | Battery/ECU drift normalization | **Event-to-Stock Feature Matrix** (`merged_f1_stock_2024_features.csv`) |
| **3. Reaction Window** | Immediate pit-window recalculation | Staged OTA firmware or service update | **Post-Race Trading Windows (`T+1`, `T+3`)** on `stock_daily_FWONK.csv` |
| **4. Decision Output** | Real-time strategy & reliability calls | Reduced recalls & proactive maintenance | **Return, volatility & volume evaluation** in Python + Live Explorer |

*(Note: Live car telemetry and connected-fleet OTA logs serve as the architectural inspiration for this pipeline; the executable datasets in this repository focus on the 2024 F1 race calendar and daily `FWONK` equity records.)*

---

### 2. Executable Data Workflow (Built on Our 2024 Datasets)

| Step | Repository File / Notebook | What It Does |
| :--- | :--- | :--- |
| **📥 Event Ingestion** | `data/raw/f1_events_2024.csv` | Labels 2024 Formula 1 Grand Prix dates as discrete market catalysts (`T0`) |
| **📊 Market Series Prep** | `data/raw/stock_daily_FWONK.csv` | Loads daily `FWONK` trading prices and volume across the 2024 calendar |
| **⚙️ Feature Engineering** | `notebooks/01_feature_engineering_f1.ipynb` & `data/raw/merged_f1_stock_2024_features.csv` | Aligns race weekends with post-event trading days (`T+1`, `T+3`) and engineered features |
| **🧪 Statistical & ML Modeling** | `notebooks/merged_f1_stock_2024_features.ipynb` | Evaluates post-race return patterns, volatility shifts, and hypothesis tests |
| **🌐 Interactive Dashboard** | `index.html` (GitHub Pages) | Connects directly to `data/raw/*.csv` so you can switch datasets, pick numeric metrics, and inspect charts live |

---

## 🗂️ Repository Structure

```text
NASDAQ-F1/
├── 📂 .github/
│   └── 📂 workflows/
│       └── ⚙️ static.yml                         # Deploys GitHub Pages on push to main
├── 📂 data/
│   └── 📂 raw/
│       ├── 📊 f1_events_2024.csv                 # 2024 Formula 1 race event schedule
│       ├── 📊 merged_f1_stock_2024_features.csv  # Merged F1 race & FWONK window features
│       └── 📊 stock_daily_FWONK.csv              # Daily FWONK stock market series
├── 📂 notebooks/
│   ├── 📓 01_feature_engineering_f1.ipynb        # F1 event feature engineering
│   └── 📓 merged_f1_stock_2024_features.ipynb    # Event-to-stock reaction modeling & evaluation
├── 📂 reports/
│   ├── 📄 nasdaq_f1_event_study_summary.txt      # Plain-text summary of the event-study workflow
│   └── 📜 README_legacy_v1.md                    # Archived original system-design README
├── 🌐 index.html                                 # Interactive Track-to-Street CSV & T+1 / T+3 explorer
├── 📄 LICENSE
└── 📖 README.md                                  # Project story, pipeline architecture & live link
