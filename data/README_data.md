# Data Sources & Download Instructions

## How to download the required open datasets

### 1. ChinaHighPM2.5 (CHAP)
- **URL**: https://zenodo.org/records/6398971
- **What to download**: `ChinaHighPM25_2019_D1K.nc` (daily 1km PM2.5 for 2019)
- **Size**: ~2-3 GB per year
- **Place in**: `data/raw/chap/`

### 2. CNBH-10m (Building Height)
- **URL**: https://zenodo.org/records/7827315
- **What to download**: The tile covering Changsha (lat ~28°, lon ~112-113°)
- **Size**: Varies by tile
- **Place in**: `data/raw/cnbh/`

### 3. WorldPop (Population)
- **URL**: https://hub.worldpop.org/project/categories?id=3
- **Steps**: Select China → 2019 → Constrained → 100m
- **Format**: GeoTIFF
- **Place in**: `data/raw/worldpop/`

### 4. ESA WorldCover (Land Cover, optional)
- **URL**: https://worldcover2020.esa.int/
- **Resolution**: 10m
- **Place in**: `data/raw/landcover/`

## Data you already have (not uploaded to GitHub)
- PM2.5 grid monitoring (110 stations, 2019 hourly)
- Amap building footprint & height
- ERA5-LAND meteorology
- ASTER GDEM elevation
- OpenStreetMap roads & green space
- NDVI (RESDC)

> **Note**: Large data files should NOT be pushed to GitHub. Use `.gitignore` to exclude them. Only processed summary data and analysis results should be committed.
