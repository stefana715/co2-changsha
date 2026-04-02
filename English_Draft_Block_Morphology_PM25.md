# Impacts of Urban Block Spatial Morphology on Fine Particulate Matter (PM₂.₅) Distribution: Evidence from High-Resolution Grid Monitoring in Changsha, China

**Fan Jinglin¹²**, **An Yaning¹**

1. School of Engineering and Management, Hunan University of Finance and Economics, Changsha 410205, China  
2. School of Architecture and Art, Central South University, Changsha 410075, China

---

## Abstract

Fine particulate matter (PM₂.₅) remains the most significant air pollutant threatening public health in urban areas, yet the influence of neighborhood-scale spatial morphology on intra-urban PM₂.₅ distribution is poorly understood. Here, we leverage a dense grid-based air quality monitoring network (110 stations) in the main built-up area of Changsha, China (~866 km²) to generate high-resolution (500 m × 500 m) PM₂.₅ concentration maps using artificial neural networks, incorporating meteorological, topographic, and demographic covariates. We construct a comprehensive block-level spatial morphology indicator system encompassing topographic, two-dimensional (2D) building, three-dimensional (3D) building, road network, and green space factors, and apply the Geodetector method coupled with stepwise regression to identify key morphological drivers of PM₂.₅ spatial variation. Our results reveal a pronounced spatial gradient—"higher east of the Xiang River than west, declining from the urban core to the periphery"—closely linked to the intensity of built-up land use. Among morphological categories, topographic and open-space factors exert the strongest explanatory power (*q* = 0.16–0.26), exceeding those of 2D building metrics (*q* = 0.07–0.18) and 3D building metrics (*q* = 0.08–0.12). Factor interactions, particularly between topography and building indicators, substantially enhance explanatory power (maximum *q* = 0.47). Six critical indicators are identified through regression modeling: the Normalized Difference Vegetation Index (NDVI), mean block elevation, building density, average building height × NDVI interaction, total building height, and building edge density. Threshold analysis yields quantitative design guidelines for block-level PM₂.₅ mitigation. This study provides an empirical basis for neighborhood-scale planning interventions aimed at improving urban air quality.

**Keywords:** urban block morphology; PM₂.₅ spatial distribution; Geodetector; high-resolution monitoring; urban planning

---

## 1. Introduction

Air pollution ranks among the most pressing threats to global public health, with PM₂.₅ identified as the single largest environmental risk factor for premature mortality [Ref: Burnett et al., 2018, *Lancet*; Cohen et al., 2017, *Lancet*]. Globally, approximately 4.5 million deaths per year are attributable to ambient PM₂.₅ exposure, making it the fifth-leading mortality risk factor worldwide [Ref: Shehab & Pope, 2019, *Scientific Reports*; Geng et al., 2021, *Nature Geoscience*]. The health burden falls disproportionately on cardiovascular, respiratory, and neurological diseases, particularly among aging populations [Ref: Chang et al., 2022, *Toxics*; Geng et al., 2021, *Nature Geoscience*].

Despite substantial progress in emission controls across China—national average PM₂.₅ concentrations have declined steadily since 2013 following landmark policies such as the Air Pollution Prevention and Control Action Plan—over 25% of Chinese prefecture-level cities still exceed the annual PM₂.₅ standard of 35 μg/m³ [Ref: Ministry of Ecology and Environment, 2024 China Ecological Environment Status Bulletin]. As urbanization accelerates, understanding the mechanisms by which the built environment shapes intra-urban air pollution becomes increasingly critical for targeted planning interventions.

A growing body of research has examined the relationship between urban form and air quality, predominantly at regional or city scales [Ref: Liu et al., 2021, *Remote Sensing*; Tan et al., 2023, *Building and Environment*; Qiang et al., 2023, *Journal of Cleaner Production*]. These macro-scale studies have illuminated broad patterns—compact urban development, polycentric structures, and green infrastructure corridors can modulate PM₂.₅ levels—but they typically treat cities as internally homogeneous units. Yet the internal structure of cities is inherently heterogeneous. At the neighborhood or block level, building density, height configuration, street geometry, vegetation coverage, and topographic conditions create complex microclimatic environments that directly govern pollutant dispersion and accumulation [Ref: Shi et al., 2019, *Landscape and Urban Planning*; Luan et al., 2020, *Chinese Geographical Science*].

Several recent studies have begun to address this gap. Machine learning approaches—including random forest, XGBoost, and neural networks—have been applied to model urban PM₂.₅ at fine spatial resolutions, revealing nonlinear relationships between 2D/3D urban morphological indicators and pollutant concentrations [Ref: Zhang et al., 2024, *Building and Environment*; comparable studies in Shenzhen and Nanjing]. Mobile monitoring campaigns combined with land-use regression have mapped pedestrian-level PM₂.₅ variation within neighborhoods [Ref: comparable studies in MDPI Land, 2025]. However, these studies typically rely on sparse national monitoring stations or short-term mobile campaigns, limiting their representativeness and temporal robustness.

A parallel limitation concerns the scope of morphological indicators examined. Many studies focus on either 2D (plan-view) metrics such as building density and footprint area, or 3D metrics such as building height and volume, but rarely integrate both comprehensively alongside topographic and green-space characteristics within a unified analytical framework. Furthermore, the interactive effects between morphological factors—which may amplify or attenuate individual effects—remain underexplored, despite growing evidence that factor interactions are often more powerful predictors than individual factors alone [Ref: Wang & Xu, 2017, *Acta Geographica Sinica* (Geodetector methodology)].

The present study addresses these gaps by leveraging a uniquely dense grid-based monitoring network in Changsha, a mid-sized Chinese city characterized by complex terrain (basin topography, bisected by the Xiang River) and ongoing rapid urbanization. Our specific objectives are: (1) to generate spatially continuous, high-resolution (500 m) PM₂.₅ concentration maps using machine learning; (2) to construct a comprehensive block-level spatial morphology indicator system and identify the key morphological drivers of PM₂.₅ distribution, including interactive effects, using the Geodetector framework; and (3) to derive quantitative threshold-based design guidelines for PM₂.₅-informed neighborhood planning.

---

## 2. Study Area and Data

### 2.1 Study Area

The study focuses on the main built-up area of Changsha (approximately 866 km²), the capital of Hunan Province and a rapidly urbanizing inland city in central-south China (Fig. 1). Changsha's topography is characterized by higher elevations in the south and lower terrain in the north, surrounded by hills on multiple sides—conditions that can trap pollutants under stable atmospheric conditions. The Xiang River bisects the city into eastern and western sectors. In 2019, the study period, Changsha reported an annual mean PM₂.₅ concentration of approximately 47 μg/m³, exceeding China's national ambient air quality standard (GB 3095-2012) of 35 μg/m³ [Ref: Changsha Bureau of Statistics, 2020].

### 2.2 Data Collection and Preprocessing

#### PM₂.₅ and Auxiliary Data

We employed data from 110 grid-based monitoring stations operated by the Changsha Ecological Environment Monitoring Center, supplemented by 10 national-standard monitoring stations for independent validation. Grid station data were obtained as hourly measurements for the full year of 2019 and aggregated to daily means. Auxiliary covariates for PM₂.₅ spatial modeling included: ERA5-LAND reanalysis meteorological fields from ECMWF (surface pressure, precipitation, 2 m temperature and dewpoint, 10 m wind components, vegetation leaf area indices) at ~9.6 km resolution; 100 m gridded population estimates from WorldPop, calibrated against the Seventh National Population Census; and 30 m ASTER GDEM elevation data from NASA. All raster data were resampled to a uniform 500 m × 500 m grid.

#### Block Spatial Morphology Data

We constructed a comprehensive morphology indicator system (Table 1) encompassing five categories: **(i) Topographic factors** (mean elevation, maximum elevation, elevation standard deviation, slope); **(ii) 2D building factors** (building density, mean building footprint area, footprint area standard deviation, largest patch index, edge density, planar aggregation index); **(iii) 3D building factors** (mean building height, building height range, tallest building index, height standard deviation, total building height, floor area ratio); **(iv) Road and transit factors** (total road length, public transit route density); and **(v) Green space factors** (NDVI, green space ratio, largest green patch index, green edge density, green space aggregation index). Building footprint and height data were obtained from the Amap open platform; road network data from OpenStreetMap; NDVI from the Resource and Environment Science and Data Center of China (1 km resolution); and green space vectors from OpenStreetMap. Landscape pattern metrics (edge density, aggregation index) were computed using Fragstats [Ref: McGarigal & Marks, 1995].

### 2.3 Methods

#### High-Resolution PM₂.₅ Mapping

An artificial neural network (ANN) was trained to predict daily PM₂.₅ concentrations across the 500 m grid using monitoring station observations as the response variable and meteorological, topographic, and demographic covariates as predictors. The 110 grid stations were split 80:20 into training and test sets. Model performance was evaluated via 10-fold cross-validation using R² and RMSE. Additional validation compared simulated annual means against national-station observations in both temporal (daily time-series correlation) and spatial (mapped distribution) dimensions.

#### Morphological Driver Detection

The Geodetector framework [Ref: Wang & Xu, 2017, *Acta Geographica Sinica*] was used to quantify both single-factor explanatory power (*q*-statistic) and two-factor interaction effects on PM₂.₅ spatial distribution. Interaction types were classified following standard Geodetector typology: nonlinear weakening, single-factor enhancement, two-factor enhancement, independence, and nonlinear enhancement. Following Geodetector analysis, forward stepwise regression was applied to identify the optimal combination of predictors, using variance inflation factor (VIF < 10) to remove collinear variables and R²/RMSE to evaluate model fit. Significant nonlinear enhancement interactions between factors were represented as multiplicative terms.

#### Threshold-Based Regulatory Analysis

The relationship between each regression-selected indicator and PM₂.₅ concentration was examined for nonlinear threshold effects—points at which small changes in morphological indicators produce disproportionate changes in PM₂.₅ levels—to derive quantitative target ranges for planning interventions.

---

## 3. Results

### 3.1 Model Performance

The ANN model achieved strong performance: validation-set R² = 0.96, RMSE = 8.78 μg/m³. Pearson correlation coefficients between simulated and observed daily values at national stations ranged from 0.95 to 0.97. Spatial comparison of annual mean maps confirmed close agreement between predicted and observed PM₂.₅ distributions (Fig. 3–4), demonstrating the model's capacity to capture fine-scale spatial variation.

### 3.2 PM₂.₅ Spatial Distribution

The annual mean PM₂.₅ concentration across the study area was 47.23 μg/m³ (consistent with the officially reported value of 47 μg/m³), with block-level values ranging from 41.32 to 49.87 μg/m³—all exceeding the national annual standard. Spatially, PM₂.₅ concentrations exhibited a clear pattern: **higher east of the Xiang River (47.58 μg/m³) than west (46.63 μg/m³), with a gradient declining from the urban core to the periphery** (Fig. 5). Approximately 70% of blocks had annual mean concentrations above 47 μg/m³, concentrated in the central urban area. A concentric-ring × quadrant analysis linked high-concentration zones to areas of intensive commercial and industrial activity (e.g., Wuyi Square commercial district, Changsha Railway Station, Wanjiali commercial district, Changsha Economic and Technological Development Zone), where dense construction, high traffic volumes, and frequent anthropogenic activities produce elevated emissions and impede pollutant dispersion.

### 3.3 Single-Factor Effects

Table 3 presents the Geodetector *q*-values for all morphological indicators. The overall ranking of factor categories was: **open-space factors (*q* = 0.26) > topographic factors (*q*: 0.16–0.21) > 2D building factors (*q*: 0.07–0.18) > 3D building factors (*q*: 0.08–0.12)**.

Among individual indicators, NDVI showed the strongest explanatory power (*q* = 0.26, *p* < 0.01), reflecting vegetation's role in PM₂.₅ adsorption and deposition [Ref: Ren et al., 2022, *Acta Ecologica Sinica*; Beckett et al., 2000, *Global Change Biology*]. Notably, green space coverage alone did not pass significance testing, suggesting that NDVI—which integrates plant species characteristics, growth status, and coverage extent—captures the pollution mitigation function of vegetation more effectively than simple areal measures [Ref: Feng & Zeng, 2022, *Ecology and Environmental Sciences*]. Topographic indicators all had strong effects, with maximum elevation showing the highest (*q* = 0.21), consistent with topography's direct role in modifying airflow and ventilation conditions [Ref: Chen et al., 2015, *Systems Engineering*; Gao, 2019, Chongqing University dissertation]. Among 2D building factors, building density was the most influential (*q* = 0.18), while among 3D factors, total building height and floor area ratio (*q* = 0.12 each) outperformed mean building height (*q* = 0.08), indicating that block-level crowding intensity matters more than individual building height [Ref: Shi et al., 2019, *Landscape and Urban Planning*; Luan et al., 2020, *Chinese Geographical Science*].

### 3.4 Two-Factor Interaction Effects

Interaction analysis revealed that **all pairwise factor combinations explained more PM₂.₅ variation than either factor alone**. Nonlinear enhancement was the dominant interaction type (140 pairs), followed by two-factor enhancement (82) and independent effects (31). Inter-category interactions (*q*: 0.12–0.47) were generally stronger than intra-category interactions (*q*: 0.12–0.45). **The strongest interactions occurred between topographic factors and other categories**: topography × 2D building (*q*: 0.22–0.47), topography × 3D building (*q*: 0.25–0.43), and topography × open space (*q*: 0.21–0.47). The maximum interaction effect was observed for mean elevation × building density (*q* = 0.47), underscoring the coupled role of terrain and building configuration in governing ventilation and pollutant dispersion [Ref: Yuan et al., 2021, *Journal of Shenyang Jianzhu University*; Xu & Zhang, 2012, *Urban Development Research*].

### 3.5 Comprehensive Effects and Design Thresholds

Forward stepwise regression identified six indicators in the optimal model (R² = 0.31, RMSE = 0.78 μg/m³): NDVI, building density, mean block elevation, average building height × NDVI (interaction term), total building height, and building edge density. Threshold analysis revealed the following design implications:

| Indicator | Target Range | Relationship with PM₂.₅ |
|-----------|-------------|------------------------|
| Mean elevation | > 45 m | Negative (higher terrain → better ventilation → lower PM₂.₅) |
| Building density | < 0.25 | Positive (denser construction → higher PM₂.₅) |
| Building edge density | < 400–500 m/ha | Positive (more complex building forms → fragmented green space → higher PM₂.₅) |
| Total building height | < 600 floors | Positive (vertical crowding → impeded dispersion) |
| Building height × NDVI | 3–5 (interaction index) | Negative within range, reverses at extremes |
| NDVI | > 0.6–0.7 | Negative (more and healthier vegetation → stronger PM₂.₅ removal) |

These thresholds translate into actionable planning strategies: (i) scientific site selection that avoids low-lying basins; (ii) preservation of natural topographic features during development; (iii) controlling construction intensity—avoiding large-scale low-rise, morphologically complex buildings and promoting height-varied layouts; (iv) selective demolition of scattered low-rise structures in older neighborhoods to reduce building density; (v) expanding green space through rooftop gardens, vertical greening, and converting vacant lots; and (vi) selecting high-NDVI plant species with strong particle-capture capacity, prioritizing evergreen tree and shrub species [Ref: Liu & Zhang, 2022, *World Forestry Research*; Ren et al., 2022, *Acta Ecologica Sinica*].

---

## 4. Discussion

### 4.1 Key Findings in Context

Our finding that topographic and vegetation factors dominate the morphological influence on PM₂.₅ distribution is broadly consistent with studies in other Chinese cities. Research in Beijing found that 3D urban morphology significantly affects PM₂.₅ through modifying ventilation conditions [Ref: Luan et al., 2020, *Chinese Geographical Science*], while a multi-city study across 626 Chinese cities demonstrated that building landscape metrics influence long-term PM₂.₅ trends differently depending on city size and urbanization stage [Ref: Scientific Reports, 2020, urban air pollution multi-city study]. However, the pronounced role of topography identified here—and particularly the dominance of topography × building interactions—highlights the importance of terrain-aware approaches to air quality management in basin cities such as Changsha.

The weak-to-moderate effect of green space coverage versus the strong effect of NDVI aligns with recent PNAS findings that the relationship between urban green space and air quality is highly variable and context-dependent, with vegetation structure and species composition mattering more than area alone [Ref: PNAS, 2024, "Reassessing the role of urban green space in air pollution control"]. This has direct implications for urban greening strategies: simply increasing green coverage may be insufficient without attention to plant type selection and structural diversity.

### 4.2 Limitations and Future Directions

Several limitations should be acknowledged. First, the study is based on a single city and a single year (2019); extending the analysis to multiple cities with diverse climates and topographies, and incorporating multi-year temporal dynamics, would strengthen the generalizability of findings. Second, the regression model's explanatory power (R² = 0.31) suggests that substantial PM₂.₅ variation at the block level is driven by factors beyond spatial morphology—including emission sources, traffic patterns, and atmospheric chemistry—that were not explicitly modeled. Future work should integrate emission inventory data and traffic flow information. Third, the Geodetector approach requires categorical inputs, which may obscure continuous nonlinear relationships; emerging interpretable machine learning methods (e.g., SHAP-based analysis with gradient boosting models) could provide more nuanced insights. Finally, scenario-based simulation—quantifying PM₂.₅ reductions achievable through specific morphological interventions—would provide stronger evidence for planning practice.

---

## 5. Conclusions

(1) Machine learning achieves high-accuracy simulation of spatially continuous PM₂.₅ distributions at 500 m resolution using dense grid monitoring networks, providing a robust basis for block-level environmental analysis.

(2) PM₂.₅ in Changsha's built-up area exhibits a pattern of "higher east of the river, declining from center to periphery," closely tied to urban development intensity. Among morphological categories, topographic and green-space factors have the strongest influence, followed by 2D building factors and then 3D building factors. Factor interactions—particularly between topography and building characteristics—substantially enhance explanatory power.

(3) Six key indicators drive PM₂.₅ spatial variation: NDVI, mean block elevation, building density, building height × NDVI interaction, total building height, and building edge density. Threshold analysis yields quantitative design targets, supporting planning strategies of scientific site selection, terrain preservation, building intensity control, selective redevelopment, green space expansion, and informed plant species selection.

---

## Key References (suggested for the English version)

### Core methodology and framework
- Wang, J., & Xu, C. (2017). Geodetector: Principle and prospective. *Acta Geographica Sinica*, 72(1), 116–134.
- McGarigal, K., & Marks, B. J. (1995). FRAGSTATS: Spatial pattern analysis program for quantifying landscape structure. USDA Forest Service.

### PM₂.₅ and health
- Burnett, R., et al. (2018). Global estimates of mortality associated with long-term exposure to outdoor fine particulate matter. *PNAS*, 115(38), 9592–9597.
- Cohen, A. J., et al. (2017). Estimates and 25-year trends of the global burden of disease attributable to ambient air pollution. *Lancet*, 389(10082), 1907–1918.
- Geng, G., et al. (2021). Drivers of PM₂.₅ air pollution deaths in China 2002–2017. *Nature Geoscience*, 14(9), 645–650.

### Urban morphology and air quality
- Shi, Y., Ren, C., Lau, K. K.-L., et al. (2019). Investigating the influence of urban land use and landscape pattern on PM₂.₅ spatial variation using mobile monitoring and WUDAPT. *Landscape and Urban Planning*, 189, 15–26.
- Luan, Q., Jiang, W., Liu, S., et al. (2020). Impact of urban 3D morphology on PM₂.₅ concentrations: Case study of Beijing. *Chinese Geographical Science*, 30, 294–308.
- Liu, Y., He, L., Qin, W., et al. (2021). The effect of urban form on PM₂.₅ concentration: Evidence from China's 340 prefecture-level cities. *Remote Sensing*, 14(1), 7.
- Tan, X., Zhou, Z., & Wang, W. (2023). Relationships between urban form and PM₂.₅ concentrations. *Building and Environment*, 234, 110147.

### Green space and air quality
- PNAS (2024). Reassessing the role of urban green space in air pollution control. *PNAS*, 121(5), e2306200121.
- Ren, F., Bai, H., Qiu, Z., et al. (2022). Roadside vegetation barriers for reducing particulate matter pollution. *Acta Ecologica Sinica*, 42(13), 5177–5186.

### Machine learning for PM₂.₅ modeling
- Zhang, M., Tan, S., Liang, J., et al. (2024). Predicting impacts of urban development on urban thermal environment using machine learning. *Journal of Environmental Management*, 356, 120560.
- Wei, J., et al. (2021). Reconstructing 1-km-resolution high-quality PM₂.₅ data records from 2000 to 2018 in China. *Remote Sensing of Environment*, 252, 112136.

### Multi-city and landscape pattern studies
- Scientific Reports (2020). Urban and air pollution: A multi-city study of long-term effects of urban landscape patterns on air quality trends. *Scientific Reports*, 10, 18412.
- Qiang, W., et al. (2023). Can urban polycentricity improve air quality? *Journal of Cleaner Production*, 406, 137080.

### Terrain and ventilation
- Yuan, J., Yuan, J., & Miao, Y. (2021). Influence of multi-storey building layout on wind environment in mountainous region. *J. Shenyang Jianzhu University*, 37(2), 330–337.
- Zheng, Y., Shi, Y., Ren, C., et al. (2016). Urban ventilation strategies for micro climate improvement in subtropical high-density cities. *Urban Planning International*, 31(5), 68–75.

---

## Appendix: Gap Analysis Summary for Nature Cities / Nature Communications

| Dimension | Current Status | Required for Nature-tier | Priority |
|-----------|---------------|------------------------|----------|
| Geographic scope | Single city (Changsha) | Multi-city comparison (2–3+ cities) | ★★★ |
| Temporal scope | Single year (2019) | Multi-year or seasonal analysis | ★★☆ |
| ML methods | ANN (black box) | Interpretable ML (XGBoost + SHAP) | ★★★ |
| Regression | Stepwise linear (R²=0.31) | Nonlinear methods (GAM, partial dependence) | ★★☆ |
| Health linkage | None | Population exposure/health risk assessment | ★★★ |
| Scenario simulation | None | "What-if" urban design scenarios | ★★☆ |
| Visual morphology data | Traditional metrics only | Street view image-derived indices (SVF, GVI) | ★★☆ |
| Physical verification | None | CFD simulation for select blocks | ★☆☆ |
| Narrative framing | China-centric | Global relevance, policy implications | ★★★ |
