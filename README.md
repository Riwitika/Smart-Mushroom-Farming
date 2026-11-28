<div align="center">

# 🍄 Smart Mushroom Farming

**Autonomous IoT Microclimate Telemetry & Predictive Fungal Health Analytics**

A full-stack precision agro-technology platform monitoring cultivation parameters (temperature, humidity, ventilation, pH, and light), predicting disease risks via Scikit-Learn pipelines, and streaming real-time telemetry across Jetpack Compose mobile & Streamlit web dashboards.

---

[![Kotlin](https://img.shields.io/badge/Kotlin-Android%20Compose-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML%20Pipeline-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Production%20Engine-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Telemetry%20UI-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Cloud Firestore](https://img.shields.io/badge/Firestore-Live%20Sync-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com/)

</div>

<br />

## 🌟 Overview

Mushroom cultivation requires strict environmental equilibrium. Minor deviations in ambient humidity or airflow trigger mold outbreaks and harvest spoilage. **Smart Mushroom Farming** bridges IoT sensors and predictive machine learning to detect adverse trends before crop loss occurs:

- **Multiparameter Telemetry Ingestion:** Tracks temperature, relative humidity, air ventilation, substrate pH, and illumination.
- **Predictive Risk Assessment:** Classifies growth stages into *Optimal*, *Moderate Risk*, or *Severe Contamination Risk* with probabilistic confidence scores.
- **Dual Client Ecosystem:** A lightweight Material 3 Android app with native custom canvas visualizations and a Streamlit laboratory playground.
- **Prescriptive Guidance:** Suggests precise automated actions (e.g. increase misting cycle by 15%, exhaust CO2, lower room temp by 2°C).

---

## 🏗️ Architecture & Dataflow

```mermaid
flowchart TD
    subgraph IoT["🌡️ Cultivation Microclimate"]
        S1[Temperature Sensor]
        S2[Humidity Sensor]
        S3[Ventilation / CO2 Sensor]
        S4[Substrate pH Probe]
        S5[Photodiode Lux Meter]
    end

    subgraph Core["⚡ Machine Learning & API Engine"]
        API[FastAPI Gateway /predict]
        Prep[StandardScaler Preprocessing Pipeline]
        Model[Trained Classifier best_model.pkl]
        Action[Prescriptive Logic Engine]

        API --> Prep --> Model --> Action
    end

    subgraph Clients["📊 Client Interfaces"]
        direction TB
        App[Android Compose Client]
        Streamlit[Streamlit Laboratory Dashboard]
        DB[(Cloud Firestore Telemetry Logs)]
    end

    IoT -->|JSON Telemetry Payload| API
    Action -->|Inference & Health Classification| App
    Action -->|Inference & Health Classification| Streamlit
    App -.->|Historical Sync| DB

    style IoT fill:#0f172a,stroke:#38bdf8,color:#f8fafc
    style Core fill:#1e1b4b,stroke:#a855f7,color:#f8fafc
    style Clients fill:#1c1917,stroke:#10b981,color:#f8fafc
```

---

## 📊 Optimal Environmental Thresholds

| Parameter | Optimal Range | Critical Low | Critical High | Corrective Action |
|:---|:---:|:---:|:---:|:---|
| **Temperature** | 22°C – 26°C | < 18°C | > 29°C | Trigger Peltier cooling / heat mat |
| **Humidity** | 85% – 95% | < 75% | > 98% | Cycle ultrasonic humidifiers |
| **Ventilation (CO2)** | 800 – 1200 ppm | — | > 2000 ppm | Engage exhaust fans / fresh air damper |
| **Substrate pH** | 6.0 – 6.8 | < 5.2 | > 7.4 | Adjust calcium carbonate buffer |
| **Light Exposure** | 500 – 1000 Lux | < 200 Lux | > 2000 Lux | Adjust 12h photoperiod LED arrays |

---

## 📱 Mobile App Highlights

- **Dual-Tab Analytics:** Smooth toggle between real-time environmental dial gauges and long-term trend analysis.
- **Custom Canvas Charts:** Native zero-dependency Jetpack Compose `Canvas` rendering for:
  - Fungal risk distribution pie charts.
  - Multi-flush historical parameter line graphs.
- **Offline Resilient:** Telemetry cache with automatic Cloud Firestore reconciliation when connectivity restores.

---

## 💻 Tech Stack

- **Android:** Kotlin, Jetpack Compose, Material 3, ViewModel, StateFlow, Retrofit2, Coroutines.
- **Backend & ML:** Python 3.10+, FastAPI, Scikit-Learn, Pandas, NumPy, Joblib, Pydantic.
- **Web Simulation:** Streamlit, Altair / Plotly.
- **Database:** Firebase Authentication & Cloud Firestore.

---

## 🚀 Quickstart

### 1. Launch Inference API

```bash
git clone https://github.com/Riwitika/Smart-Mushroom-Farming.git
cd Smart-Mushroom-Farming

# Install dependencies
python3 -m venv venv && source venv/bin/activate
pip install -r backend/requirements.txt  # or install fastapi uvicorn scikit-learn pandas

# Run FastAPI server
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```

### 2. Launch Streamlit Laboratory UI

```bash
streamlit run app.py
```

### 3. Run Android Application

1. Open `smart-mushroom-farming-android/` in **Android Studio**.
2. Configure your local backend address inside `Constants.kt`.
3. Build and launch on any Android 8.0+ device or emulator.

---

<div align="center">
<sub>Designed & Maintained by <a href="https://github.com/Riwitika">Riwitika</a></sub>
</div>
