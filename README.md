# Geospatial Mining Environmental Impact Analysis (method demo)

> **Note:** This is a **method demonstration with synthetic data**. Mine locations, areas and all monitoring-station values (PM10, manganese in water, noise, pH) are **randomly generated** in `mining_impact.py`; they are **not field measurements**. The topic is inspired by my M.Tech dissertation work on manganese mining in Central India, but no data from that fieldwork is used here.

Spatial modelling of environmental impact zones around mine sites in the Central India ore belt, using distance-decay functions and synthetic monitoring data.

**Author:** Goutam Raman · MSc Integrated Climate System Sciences, Universität Hamburg  
**Topic inspired by:** M.Tech dissertation on manganese and iron ore deposits in Central India (no field data used)

---

## What it does

- Models dust (PM10), water contamination (Mn leaching), and noise impact zones around 6 mine sites
- Uses Gaussian distance-decay functions scaled by mine area and activity status
- Overlays synthetic monitoring station data (PM10, water Mn, noise dB, pH)
- Classifies the study area by impact severity (critical / high / moderate / low)
- Generates a 4-panel dark-theme geospatial map

## Example study area (illustrative values)

| Mine site | Type | Area (ha) | Status |
|-----------|------|-----------|--------|
| Chikla | Manganese | 145 | Active |
| Balaghat | Manganese | 280 | Active |
| Dongargarh | Iron Ore | 520 | Active |
| Rowghat | Iron Ore | 780 | **Inactive** |
| Tirodi | Manganese | 95 | Active |
| Ramrama | Manganese | 60 | **Inactive** |

## Example output (synthetic data, illustrative only)

- Average PM10 at monitoring stations: **189 µg/m³** (WHO 24h limit: 50 µg/m³)
- Maximum Mn in water: **790 ppb** (WHO drinking water limit: 50 ppb)
- Iron ore mines generate broader impact footprints due to larger area

## Sample output

![Mining Impact Map](outputs/mining_impact_map.png)

## Quickstart

```bash
pip install numpy pandas matplotlib geopandas shapely
python mining_impact.py
```

## With real GIS data

Replace synthetic mine coordinates with actual shapefiles:

```python
import geopandas as gpd
mines_gdf = gpd.read_file("chikla_mines.shp")
monitoring = gpd.read_file("monitoring_stations.shp")
```

Real shapefiles available via: GSI (Geological Survey of India), Bhuvan portal, or field GPS data export from ArcGIS / QGIS.

## Methods

- Impact model: Gaussian spatial decay `I = scale × exp(-d² / 2σ²)`
- σ values: dust 2 km, water contamination 3 km, noise 1 km
- Inactive mines assigned 30% of active mine impact (legacy contamination)
- Composite score: equal-weighted average of three normalised impact layers
