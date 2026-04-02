# 🏙️ Urban Block Morphology × PM₂.₅ — Changsha Study

> **城市街区空间形态对PM₂.₅浓度分布的影响研究**  
> Impacts of Urban Block Spatial Morphology on Fine Particulate Matter (PM₂.₅) Distribution

**Target journals:** Landscape and Urban Planning / Building and Environment

---

## 📋 Project Overview

This project investigates how neighborhood-scale spatial morphology (topography, 2D/3D building form, road networks, green space) affects intra-urban PM₂.₅ distribution in Changsha, China (~866 km²), using a dense grid-based monitoring network (110 stations) at 500m × 500m resolution.

### Key Innovations (planned upgrades)
- **Dense grid monitoring**: 110 stations (vs. typical 5-10 national stations)
- **Interpretable ML**: XGBoost + SHAP (replacing Geodetector + stepwise regression)
- **Seasonal analysis**: Spring / Summer / Autumn / Winter comparison
- **Population exposure**: Health risk spatial mapping with WorldPop data
- **Open & reproducible**: All data from open-source platforms

---

## 📁 Repository Structure

```
co2-changsha/
│
├── README.md                              ← 本文件
├── English_Draft_Block_Morphology_PM25.md ← 英文论文初稿（含引用建议）
├── 开源数据补充方案_PM25论文升级.md        ← 数据补充方案与升级路线
│
├── data/                                  ← 数据文件夹（待补充）
│   ├── raw/                               ← 原始数据
│   ├── processed/                         ← 处理后的500m格网数据
│   └── README_data.md                     ← 数据来源说明
│
├── code/                                  ← 分析代码（待补充）
│   ├── 01_data_preprocessing.py
│   ├── 02_pm25_mapping.py
│   ├── 03_xgboost_shap_analysis.py
│   ├── 04_seasonal_analysis.py
│   ├── 05_population_exposure.py
│   └── utils/
│
├── figures/                               ← 论文图表（待补充）
└── results/                               ← 分析结果（待补充）
```

---

## 📊 Data Sources

| Data | Source | Resolution | Status |
|------|--------|-----------|--------|
| PM₂.₅ monitoring | Changsha Eco-Env Monitoring Center (110 stations) | hourly, 2019 | ✅ Have |
| PM₂.₅ gridded | [ChinaHighPM2.5 (CHAP)](https://zenodo.org/records/6398971) | 1km, daily | 🔲 To download |
| Building footprint & height | Amap Open Platform | vector | ✅ Have |
| Building height (open) | [CNBH-10m](https://zenodo.org/records/7827315) | 10m | 🔲 To download |
| Population | [WorldPop](https://hub.worldpop.org/) | 100m | 🔲 To download |
| Meteorology | ERA5-LAND (ECMWF) | ~9.6km, hourly | ✅ Have |
| DEM | ASTER GDEM (NASA) | 30m | ✅ Have |
| Road network | OpenStreetMap | vector | ✅ Have |
| NDVI | RESDC China | 1km | ✅ Have |
| Green space | OpenStreetMap | vector | ✅ Have |

---

## 🔬 Methods

### Current (小论文 baseline)
- ANN for PM₂.₅ spatial mapping
- Geodetector for single/interaction factor analysis
- Stepwise regression (R² = 0.31)
- Threshold-based design guidelines

### Upgraded (for L&UP / B&E submission)
- **XGBoost + SHAP** for interpretable nonlinear analysis
- **Seasonal stratification** (4 seasons × SHAP)
- **Population-weighted exposure** assessment
- **Multi-model comparison** (ANN vs XGBoost vs RF)
- **ChinaHighPM2.5** for validation / multi-year extension

---

## 📅 Timeline

| Week | Task |
|------|------|
| Week 1 | Download open data (CHAP, WorldPop, CNBH-10m); preprocess to 500m grid |
| Week 1-2 | XGBoost model training; SHAP analysis (annual + seasonal) |
| Week 2 | Population exposure; figure production |
| Week 3 | English manuscript writing; figure polishing |

---

## 📚 Key References

- Wei, J. et al. (2021). Reconstructing 1-km-resolution high-quality PM₂.₅ data records. *Remote Sensing of Environment*, 252, 112136.
- Lundberg, S. & Lee, S. (2017). A unified approach to interpreting model predictions. *NeurIPS*.
- Wang, J. & Xu, C. (2017). Geodetector: Principle and prospective. *Acta Geographica Sinica*, 72(1), 116–134.
- Wu, W. et al. (2023). CNBH-10m: A first Chinese building height estimate. *Remote Sensing of Environment*, 291, 113578.
- Shi, Y. et al. (2019). Investigating the influence of urban land use and landscape pattern on PM₂.₅. *Landscape and Urban Planning*, 189, 15–26.

---

## 👤 Authors

- **Fan Jinglin** (樊瀞琳) — Hunan University of Finance and Economics / Central South University
- **An Yaning** (安娅宁) — Hunan University of Finance and Economics

---

## 📄 License

This project is for academic research purposes. Please cite appropriately if you use any materials from this repository.
