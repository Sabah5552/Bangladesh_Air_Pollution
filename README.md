# Air Pollution Pattern Analysis: Bangladesh

> Can unsupervised machine learning find distinct air-pollution profiles among Bangladesh's 64 districts?

![Python](https://img.shields.io/badge/Python-3.x-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange) ![Google Colab](https://img.shields.io/badge/Google-Colab-F9AB00) ![Status](https://img.shields.io/badge/status-complete-brightgreen)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Sabah5552/Bangladesh_Air_Pollution/blob/main/Bangladesh_Air_Pollution_Clustering.ipynb)

## Overview

Air pollution, especially fine particulate matter (PM2.5 and PM10), is a serious environmental and health problem in Bangladesh, and conditions vary widely across regions. Daily measurements show *when* pollution was high, but not *which districts behave alike* across several environmental factors at once.

This project moves from individual daily readings to **district-level environmental profiles**. It uses three unsupervised learning algorithms to discover, without predefined categories, whether Bangladesh's districts fall into natural groups.

**Research question:** *Can unsupervised machine learning identify distinct air-pollution and environmental patterns among the districts of Bangladesh?*

## Key Findings

| | Result |
|---|---|
| Districts analysed | **64** (from 70,144 daily observations) |
| Profiles discovered | **2 clusters** (silhouette score **0.577**) |
| High-pollution cluster | **59 of 64 districts** |
| Particulate difference | **~68% higher PM2.5** and **~64% higher PM10** in the high-pollution cluster |
| Most polluted districts | All **10 districts with the highest PM2.5** fall in the high-pollution cluster |
| Algorithm agreement | K-Means and Agglomerative Clustering gave **identical assignments for all 64 districts** |
| PCA | First two components explain **84.59%** of the variance |

### Cluster profiles

| Feature (district mean) | Cluster 0: Higher pollution | Cluster 1: Lower pollution |
|---|---|---|
| Districts | 59 | 5 |
| PM2.5 | **45.34** | 27.01 |
| PM10 | **60.07** | 36.53 |
| Avg. temperature (°C) | 25.41 | 24.21 |
| Rainfall (mm) | 5.40 | 7.89 |
| Max. wind speed (km/h) | 13.65 | 11.21 |

### Ten districts with the highest average PM2.5

1. Rajshahi · 2. Naogaon · 3. Chuadanga · 4. Meherpur · 5. Nawabganj · 6. Bogra · 7. Natore · 8. Joypurhat · 9. Jhenaidah · 10. Dinajpur

All ten are in the higher-pollution cluster, and all lie in the **west and north-west** of the country. Dhaka is not among them, which suggests that high particulate pollution is a broader regional pattern and not only a capital-city problem.

### Visualising the clusters

<p align="center">
  <img src="images/pca_clusters.png" alt="PCA visualisation of district-level clusters" width="620">
</p>

*Each point is a district, projected onto the first two principal components (84.59% of the variance). The five lower-pollution districts (orange) separate clearly from the rest.*

## Data

**Source:** *Bangladesh 64 Districts Daily Climate and Air Quality* dataset (2023–2025), Mendeley Data.

| | |
|---|---|
| Daily observations | 70,144 |
| Districts | 64 |
| Original variables | Date, District, Latitude, Longitude, Avg_Temperature_C, Rainfall_mm, Max_Wind_Speed_kmh, PM10, PM2.5, AQI_Level |

### From daily readings to district profiles

The research question is about **differences between districts**, not between days, so the daily data were aggregated by district using mean values:

**70,144 daily observations → 64 district-level observations**

This puts each district on an equal footing as one analytical unit, so districts with more records or extreme days don't dominate the clustering.

### Feature selection

**Used for clustering (5):** Average Temperature · Rainfall · Max Wind Speed · PM10 · PM2.5

| Excluded | Why |
|---|---|
| Date | A time identifier, not a district characteristic |
| District | Kept for interpretation only. It is a label, not a measurement |
| Latitude / Longitude | The goal was to group districts by environmental profile, not by location |
| AQI_Level | Derived from pollutant concentrations, so including it would over-weight pollution information |

## Methodology

1. **Data quality checks:** structure, data types, missing values (none found), duplicates, numerical validity and consistent district names
2. **Aggregation:** daily records aggregated to district-level means
3. **Standardisation:** all five features standardised, so variables on larger scales don't dominate distance-based clustering
4. **Clustering:** three algorithms compared. For K-Means and Agglomerative, cluster counts from 2 to 6 were tested, and **k = 2 gave the highest silhouette score for both methods**:

<p align="center">
  <img src="images/silhouette_comparison.png" alt="Silhouette score by number of clusters for K-Means and Agglomerative" width="560">
</p>


| Method | Configuration | Result | Interpretation |
|---|---|---|---|
| **K-Means** | k = 2 (elbow method + silhouette analysis) | 2 clusters, silhouette 0.577 | Clear, interpretable separation |
| **Agglomerative** | 2 clusters | 2 clusters, silhouette ≈ 0.577 | **Identical assignments to K-Means (64/64)** |
| **DBSCAN** | eps = 1.5, min_samples = 4 | 1 cluster (58 districts) + 6 noise points | No comparable two-cluster structure |

5. **Model selection:** K-Means was chosen as the final model, with Agglomerative Clustering as independent validation. Two different algorithms reaching the same 64 assignments is stronger evidence than relying on one.
6. **PCA:** used after clustering for visualisation. Two components capture 84.59% of the variance (PC1: 51.94%, PC2: 32.64%), so the five-dimensional structure can be shown reliably in 2D.

DBSCAN's different result is useful in its own way: it shows that apparent structure depends partly on each algorithm's assumptions, which is why comparing methods matters.

## Interpretation

Particulate matter (PM2.5 and PM10) emerged as the **main difference between the two clusters**. This wasn't assumed in advance; it came out of the clustering and was then confirmed by examining each cluster's feature values.

The analysis answers a **pattern-discovery** question, not a causal one. It shows which districts behave alike, not *why*. Possible drivers such as urbanisation, industry, traffic, land use and seasonal weather would need further study.

## Limitations

- **Aggregation:** district means hide seasonal changes and short-term pollution peaks
- **Available features:** population density, traffic, industrial activity, land use and fuel consumption were not in the dataset
- **No causality:** clusters show statistical similarity, not cause and effect
- **DBSCAN sensitivity:** results depend strongly on `eps` and `min_samples`
- **Time scope:** findings reflect 2023–2025 only

## Future Work

- Add variables such as population density, traffic, industrial activity and land use
- Cluster by season (e.g. dry vs. monsoon) or month to see how district profiles change through the year
- Use a longer time period and satellite-based pollution measurements
- Add spatial analysis of neighbouring districts
- Combine clustering with supervised or time-series models to forecast pollution

## Repository Contents

| File | Description |
|---|---|
| `Bangladesh_Air_Pollution_Clustering.ipynb` | Complete analysis (Google Colab / Jupyter) |
| `Bangladesh_District_Air_Pollution_Clusters.csv` | Final district-level dataset: 64 rows × 9 columns (District, the 5 features, and the `Cluster`, `Agg_Cluster` and `DBSCAN_Cluster` labels) |
| `requirements.txt` | Python libraries needed to run the notebook |
| `images/` | Figures used in this README |
| `README.md` | Project documentation |

## How to Run

1. Click the **Open in Colab** badge at the top, or run it locally:
   ```bash
   git clone https://github.com/Sabah5552/Bangladesh_Air_Pollution.git
   cd Bangladesh_Air_Pollution
   pip install -r requirements.txt
   jupyter notebook Bangladesh_Air_Pollution_Clustering.ipynb
   ```
2. Download the source dataset from Mendeley Data and upload it when the notebook asks for it.
3. Run all cells from top to bottom.

To explore the results without rerunning anything, open `Bangladesh_District_Air_Pollution_Clusters.csv`.

## Tech Stack

Python · pandas · NumPy · scikit-learn (K-Means, AgglomerativeClustering, DBSCAN, PCA, silhouette analysis) · Matplotlib · Seaborn · Google Colab

## Author

**Sabah Azrin Karim**
[LinkedIn](https://linkedin.com/in/sabah-azrin-karim-387bb4215)
