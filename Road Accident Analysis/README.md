# Road Accident Analysis Dashboard

This dashboard provides a comprehensive analysis of road accidents across the UK, comparing trends between the current year (2022) and previous year (2020). It visualizes accident frequency, casualty severity, vehicle involvement, environmental conditions, and geographic hotspots to support data‑driven road‑safety improvements.

---

## 📌 Overview

The dashboard highlights key accident metrics and investigates how weather, road conditions, and vehicle categories influence accident severity. Policymakers, transportation authorities, and safety analysts can use these insights to identify critical risk factors and target public‑safety interventions.

---

## 📊 Dashboard Components

### **1. KPI Summary (YoY Performance)**
- **Total Accidents:** 144,419 ▼15.34%  
- **Total Casualties:** 195,737 ▼15.23%  
- **Fatal Casualties:** 2,855 ▼35.08%  
- **Serious Casualties:** 27,045 ▼20.43%  
- **Slight Casualties:** 165,837 ▼13.86%  

Each KPI includes monthly sparklines to show seasonal patterns.

---

### **2. Accident Count by Vehicle Type**
- Agricultural vehicle, Bus, Car, Motorcycle, Others, Van  
- Shows YoY decline for each category  
- Helps understand which vehicle types are most accident‑prone  

---

### **3. Road Surface Condition – Slight Casualties**
Breakdown of casualties based on surface type:
- Dry: 67.06%  
- Wet: 25.86%  
- Frost/Snow: 6.97%  
- Unknown: 0.11%  

---

### **4. Weather Condition – Slight Casualties**
- Fine: 80.15%  
- Rain: 11.98%  
- Snow: 2.99%  
- Others: 4.88%  

Even “fine” weather contributes to majority of accidents.

---

### **5. Slight Casualties by Road Surface Type**
- Single Carriageway: 121,305  
- Dual Carriageway: 27,180  
- Roundabout: 11,637  
- One Way Street: 3,067  
- Slip Road: 1,964  

---

### **6. Geographic Hotspot Map**
A point‑density map of accident locations across the UK:
- Highlights accident‑dense regions  
- Supports regional safety planning  

---

## 🛠 Tools & Technologies Used
- Tableau Desktop  
- Mapbox (Location Visualization)  
- Donut Charts, Bar Charts, KPI Cards, Sparklines  
- Dataset cleaning using CSV/Excel  

---

## 📁 Recommended Repository Structure
```
Road-Accident-Dashboard/
│
├── Road_Accident_Dashboard.twbx
├── data/
│     └── road_accidents.csv
├── images/
│     └── dashboard.png
└── README.md
```

---

## 📸 Dashboard Preview
```
![Dashboard Preview](images/dashboard.png)
```

---

## 🚀 How to Use
1. Open `.twbx` file in Tableau Desktop  
2. Use filters (Year, Accident Severity)  
3. Explore KPIs, road/weather influence, and accident hotspots  
4. Export insights for reporting or planning  

---

## 🎯 Summary
This dashboard offers an end‑to‑end analysis of road accidents, helping identify the influence of environmental conditions, road types, and vehicle categories. It enables government agencies and safety teams to implement targeted strategies to reduce accidents and improve public safety.
