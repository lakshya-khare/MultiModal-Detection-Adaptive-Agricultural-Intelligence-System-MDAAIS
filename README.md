# MDAAIS — Multi-Modal Detection & Adaptive Agricultural Intelligence System

An autonomous precision agriculture platform combining **computer vision** (leaf species, disease, and weed detection), **environmental sensing**, **adaptive decision fusion**, and **automated actuation** in a lightweight edge-ready web application.

---

## Architecture

```text
[Camera / Leaf Upload] ──► Vision Detector (OpenCV + Preset CNN/YOLO) ──┐
                                                                        ├──► Adaptive Decision Fusion ──► SPRAY / ALERT / MONITOR
[Simulated / IoT Sensors] ──► Env & Temporal Risk Scoring ──────────────┘             │
   (Temp, Humidity, Moisture, Lux, pH)                                                ▼
                                                                           Actuators (Pump / Sprayer) + SQLite Log
```

### Decision Fusion Formula
$$\text{Composite Score} = 0.40 \cdot S_{\text{disease}} + 0.20 \cdot S_{\text{weed}} + 0.25 \cdot R_{\text{env}} + 0.15 \cdot R_{\text{temporal}}$$

- **`SPRAY`** ($\ge 0.60$): Triggers precision sprayer valve and logs a high-priority intervention.
- **`ALERT`** ($0.40 - 0.59$): Dispatches an advisory warning for closer inspection.
- **`MONITOR`** ($< 0.40$): Continues routine telemetry tracking.

Weights dynamically adapt via user feedback calibration in the dashboard and persist in SQLite.

---

## Project Structure

```text
MAAIDS/
├── app.py                  # Flask server & REST API endpoints
├── requirements.txt        # Python dependencies
├── core/
│   ├── simulator.py        # Realistic sensor drift & scenario simulator
│   ├── detector.py         # Leaf species, disease & weed vision analyzer
│   ├── fusion.py           # Adaptive Decision Fusion Engine & weight calibration
│   ├── actuator.py         # Water pump & precision sprayer state controller
│   └── db.py               # SQLite3 persistence (telemetry, actions, weights)
├── templates/
│   └── index.html          # Real-time monitoring & camera capture dashboard
├── static/
│   ├── css/style.css       # Dashboard styling
│   ├── js/app.js           # Live polling, Chart.js trends & WebRTC camera capture
│   ├── images/             # PlantVillage & CWFID reference leaf images
│   └── uploads/            # Captured / uploaded leaf images
└── tests/
    └── test_core.py        # Runnable pipeline self-check suite
```

---

## Quickstart

### 1. Install Dependencies
```bash
pip install Flask opencv-python numpy Pillow
```

### 2. Run Self-Check Tests
```bash
python tests/test_core.py
```

### 3. Launch Dashboard
```bash
python app.py
```
Open **[http://127.0.0.1:5000](http://127.0.0.1:5000)** in your browser.

---

## Key Features

- **Live Telemetry & Scenarios**: Simulates realistic drift for Temperature (°C), Air Humidity (%), Soil Moisture (%), Light Intensity (Lux), and Soil pH across `Normal`, `Drought`, `High Blight Risk`, and `Soil pH Stress`.
- **WebRTC Camera Capture & Image Upload**: Snap a leaf photo directly from your webcam or upload an image to identify plant species (*Tomato*, *Bell Pepper*, *Corn*, *Field Weed*) and pathology (*Healthy*, *Early Blight*, *Yellow Leaf Curl Virus*, *Weed Infestation*).
- **Adaptive Decision Fusion**: Combines visual, environmental, and temporal risk scores with live weight calibration buttons.
- **Actuator Control & History**: Toggle Water Pump and Precision Sprayer relays manually or automatically, with all decisions logged to `mdaais.db`.

---

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/telemetry` | Fetch latest sensor readings, vision inference, fusion score, actuators, and history |
| `POST` | `/api/scenario` | Switch sensor simulation scenario (`normal`, `drought`, `blight`, `ph_stress`) |
| `POST` | `/api/leaf` | Switch active dataset specimen (`healthy`, `early_blight`, `yellow_curl`, `weed_infest`) |
| `POST` | `/api/upload` | Upload or capture a leaf image for live OpenCV species & pathology classification |
| `POST` | `/api/actuators` | Manually toggle `pump` or `sprayer` relay state |
| `POST` | `/api/calibrate` | Reward a model (`disease`, `weed`, `env`, `temporal`) to adjust fusion weights |
| `GET` | `/api/history` | Retrieve recent decision engine logs |

---

## Roadmap & Future Scope

- [ ] **Trained Edge Models**: Swap heuristic vision/risk modules for exported **MobileNetV2 (TFLite)**, **YOLOv5-nano**, **XGBoost**, and **2-layer LSTM** weights.
- [ ] **Hardware & MQTT Integration**: Add `POST /api/telemetry` ingestion for **ESP32** sensor nodes and **Raspberry Pi** GPIO relay/L298N rover motor drivers.
- [ ] **Detection Logging & CSV Export**: Persist vision predictions into the `detections` table and add telemetry/history CSV export.
- [ ] **Multi-Plot Support**: Track multiple crop zones/plants instead of a single node.
