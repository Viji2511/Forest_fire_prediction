# 🔥 Forest Fire Prediction and Spread Simulation System 

## 📌 Project Overview
Forest fires pose a severe threat to ecosystems, biodiversity, climate, and human settlements. This project presents an **AI-driven forest fire prediction and spread simulation system** that operates at **30 m spatial resolution**, enabling **next-day fire risk forecasting** and **short-term fire spread simulation**.

The system integrates **remote sensing data, weather parameters, terrain characteristics, fuel availability, and human influence factors** to:
1. Predict the probability of forest fire occurrence (binary classification: fire / no fire).
2. Simulate fire spread over **1, 2, 3, 6, and 12 hours** from high-risk zones using a **Cellular Automata (CA)** framework.

---

## 🎯 Objectives
- Generate a **next-day forest fire prediction raster** at 30 m resolution.
- Produce a **binary fire/no-fire classification map**.
- Identify high-risk ignition zones.
- Simulate **temporal fire spread** from predicted fire-prone regions.
- Visualize fire spread through **time-stamped rasters and animations**.

---

## 🗺️ Study Area
- **Region:** Uttarakhand, India *(extendable to other regions)*  
- **Spatial Resolution:** 30 m  
- **Output Format:** GeoTIFF rasters  

---

## 🧩 System Architecture
The system consists of two main modules:
Data Collection → Preprocessing → Feature Stack
↓
Module 1: Fire Prediction (ML/DL)
↓
High-Risk Fire Zones
↓
Module 2: Fire Spread Simulation (Cellular Automata)
↓
Raster Outputs + Animation


---

## 🔍 Module 1: Fire Prediction (Binary Classification)

### 📥 Input Datasets
- **Weather Data:** Temperature, relative humidity, rainfall, wind speed, wind direction  
  *(ERA-5 / MOSDAC / IMD)*  
- **Terrain Data:** Slope and aspect  
  *(30 m DEM from Bhoonidhi portal)*  
- **Fuel Data:** Land Use / Land Cover (LULC)  
  *(Sentinel / Bhuvan datasets)*  
- **Human Influence:** Roads and settlement density *(GHSL)*  
- **Historical Fire Data:** VIIRS active fire records (used as labels)

---

### 🧩 Feature Stack
Each pixel is represented by a multi-dimensional feature vector:

- Temperature  
- Rainfall  
- Wind speed  
- Wind direction  
- Relative humidity  
- Slope  
- Aspect  
- LULC / fuel type  
- Distance to roads  
- Settlement density  

All rasters are:
- Reprojected to a common CRS
- Resampled to **30 m resolution**
- Spatially aligned

---

### 🧠 Model Design
- **Primary Model:** U-NET (pixel-wise binary classification)
- **Optional Extension:** ConvLSTM (for multi-day temporal weather inputs)
- **Loss Function:** Binary Cross-Entropy + Dice Loss
- **Training Strategy:** Temporal split (by date) to avoid data leakage

---

### 🗺️ Output (Module 1)
- **Fire Prediction Raster**
  - Format: GeoTIFF
  - Resolution: 30 m
  - Values:
    - `1` → Fire
    - `0` → No Fire

---

## 🔥 Module 2: Fire Spread Simulation

### ⚙️ Simulation Framework
- **Approach:** Cellular Automata (CA)
- **Grid Cell States:**
  - `0` → Non-burnable
  - `1` → Burnable
  - `2` → Burning
  - `3` → Burned

---

### 🔁 Fire Spread Factors
Fire spread probability is influenced by:
- **Wind speed and direction** (enhanced spread in downwind direction)
- **Slope and aspect** (fires spread faster uphill)
- **Fuel type** (forest > grassland > cropland)
- **Base ignition probability**

---

### ⏱️ Temporal Simulation
Fire spread is simulated for:
- 1 hour  
- 2 hours  
- 3 hours  
- 6 hours  
- 12 hours  

Each time step updates cell states based on neighborhood interaction rules.

---

### 🎞️ Outputs (Module 2)
- Time-stamped raster maps:
fire_t1.tif
fire_t2.tif
fire_t3.tif
fire_t6.tif
fire_t12.tif

- Fire spread animation (`.gif` / `.mp4`) generated using Matplotlib or OpenCV.

---

## 📊 Evaluation Metrics

### 🔹 Fire Prediction Performance
- Accuracy  
- Precision  
- Recall  
- F1-Score  
- ROC-AUC  

### 🔹 Fire Spread Simulation
- Intersection over Union (IoU)  
- Dice Coefficient  
- Visual and spatial overlap analysis with observed fire data (if available)

---

## 🛠️ Tools & Technologies

### 🔧 Programming Language
- Python  

### 📚 Libraries
- NumPy  
- Pandas  
- Scikit-learn  
- TensorFlow / Keras  
- Rasterio  
- GDAL  
- OpenCV  
- Matplotlib  
- Seaborn  

### 🗺️ GIS & Visualization Tools
- QGIS  
- Google Earth Engine (for preprocessing)  
- Folium / Kepler.gl (interactive maps)

---

## 📦 Project Structure
forest-fire-prediction/
│
├── data/
│ ├── raw/
│ └── processed/
│
├── models/
│ ├── unet/
│ └── convlstm/
│
├── simulation/
│ └── cellular_automata.py
│
├── outputs/
│ ├── prediction/
│ ├── spread_rasters/
│ └── animations/
│
├── notebooks/
│
├── README.md
└── requirements.txt

---

## 🌟 Key Contributions & Novelty
- Pixel-level **next-day fire prediction** at 30 m resolution  
- Integration of **AI-based prediction and physics-inspired fire spread modeling**  
- Terrain- and wind-aware **Cellular Automata simulation**  
- Scalable and adaptable framework for operational fire risk assessment  
- Potential application in **early warning and disaster management systems**

---

## 🚀 Future Enhancements
- Incorporate historical fire frequency as an additional feature  
- Use seasonal and multi-day weather trends  
- Real-time data integration for operational deployment  
- Alert generation system for high-risk zones  
- Web-based dashboard for visualization and decision support  

---

## 📜 License
This project is intended for **academic and research purposes**.  
License details can be added as per institutional or open-source requirements.


