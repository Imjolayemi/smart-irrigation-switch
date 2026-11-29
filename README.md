# Smart Irrigation Switch: Hysteresis vs. Single-Threshold Control

An open-loop Python control simulation comparing a **hysteresis (deadband) irrigation controller** against a **single-threshold controller** using real hourly soil moisture data and simulated sensor noise. The project demonstrates how a hysteresis deadband eliminates rapid relay/pump switching (**chattering**) without sacrificing predictable state transitions.

## Key Results

| Scenario (168 Hourly Readings) | Hysteresis (`0.30–0.35 m³/m³`) | Single-Threshold (`0.325 m³/m³`) | Switching Reduction |
| :--- | :---: | :---: | :---: |
| **Clean ERA5-Land Data** | 2 switches | 4 switches | **50% fewer switches** |
| **Noisy Sensor (`std = 0.01 m³/m³`, `seed = 42`)** | 4 switches | 10 switches | **60% fewer switches** |

* **Edge-Case Verification:** `update_pump_state()` passed **16 unit tests** covering normal transitions, exact boundary hits (`0.30` and `0.35 m³/m³`), missing values (`None`, `NaN`), invalid data types (strings, booleans), and physically impossible sensor spikes (`< 0.0` or `> 1.0 m³/m³`).

---

## Visual Verification

### 1. Soil Moisture Readings & Illustrative Thresholds
![Soil Moisture Readings and Thresholds](outputs/01_soil_moisture_thresholds.png)

### 2. Hysteresis Controller Pump State (4 Switches)
![Hysteresis Pump State](outputs/02_hysteresis_pump_state.png)

### 3. Single-Threshold Controller Pump State (10 Switches — Chattering Visible)
![Single-Threshold Pump State](outputs/03_single_threshold_pump_state.png)

---

## Dataset & Attribution

* **Source:** [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) (ERA5-Land reanalysis, Copernicus Climate Change Service). Weather data by Open-Meteo.com (CC BY 4.0).
* **Location & Window:** `7.15° N, 3.35° E` | 7 days (`2025-10-01` to `2025-10-07`, 168 hourly rows, 0 missing values).
* **Variable & Units:** `soil_moisture_0_to_7cm` in volumetric water content (`m³/m³`), ranging from **0.279** to **0.420 m³/m³** (mean **0.328 m³/m³**).
* **Local Snapshot:** Saved offline at `data/soil_moisture.csv` for full reproducibility.

---

## Engineering Assumptions & Limitations

1. **Open-Loop Simulation:** Turning the simulated pump `ON` does not feed water back into the historical soil moisture time series, and pump flow rates are not modelled. Results strictly measure **reduced mechanical switching (relay/pump wear)**—they do **not** claim verified water savings.
2. **Illustrative Thresholds:** The `0.30 m³/m³` (ON) and `0.35 m³/m³` (OFF) setpoints were chosen to sit within the dataset's observed moisture range. Real-world deployment requires soil texture analysis (field capacity vs. permanent wilting point), crop-stage water requirements, and on-site sensor calibration.
3. **Fail-Safe State Retention:** When corrupted or missing readings arrive, the controller holds its previous state rather than forcing an unverified transition.

---

## Project Structure

```text
smart-irrigation-switch/
├── data/
│   └── soil_moisture.csv                  # Local 7-day ERA5-Land hourly dataset
├── outputs/
│   ├── 01_soil_moisture_thresholds.png    # Moisture curves + threshold lines
│   ├── 02_hysteresis_pump_state.png       # Hysteresis ON/OFF step plot
│   └── 03_single_threshold_pump_state.png # Single-threshold ON/OFF step plot
├── irrigation_simulation.ipynb            # Full notebook with tests, plots & stage observations
├── requirements.txt                       # Pinned Python dependencies
├── .gitignore                             # Excludes .venv and cache files
└── README.md                              # Project documentation
```

---

## How to Run Locally

```bash
# 1. Clone the repository
git clone [https://github.com/](https://github.com/)<your-username>/smart-irrigation-switch.git
cd smart-irrigation-switch

# 2. Create and activate a virtual environment
python -m venv .venv
# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# macOS / Linux:
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Open irrigation_simulation.ipynb in VS Code or Jupyter and select the .venv kernel
```