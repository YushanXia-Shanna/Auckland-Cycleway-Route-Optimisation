# Auckland Cycleway Route Optimisation

### GIS-Based Spatial Analysis & Multi-Criteria Decision Modelling

![ArcGIS Pro](https://img.shields.io/badge/ArcGIS-Pro-007AC2)
![Spatial Analysis](https://img.shields.io/badge/Spatial-Analysis-green)
![MCDA](https://img.shields.io/badge/MCDA-Modelling-orange)
![Terrain Analysis](https://img.shields.io/badge/Terrain-Analysis-brown)
![Network Analysis](https://img.shields.io/badge/Network-Analysis-purple)
![New Zealand](https://img.shields.io/badge/Location-New%20Zealand-blue)

## Project Overview

An independent GIS-based spatial analysis project integrating terrain suitability, road network connectivity, public service accessibility and multi-criteria decision analysis (MCDA) to identify a suitable long-distance cycling corridor between Albany and Wellsford, Auckland, New Zealand.

**Massey University | Geospatial Science | 2025**

## Key Results

| Indicator | Result |
|---|---:|
| Recommended Cycling Route | **Approximately 76 km** |
| Reference Cycling Time | **4.5 hours (Google Maps estimate)** |
| DEM Spatial Resolution | **25 m** |
| Preferred Slope Gradient | **0–3.5%** |
| Maximum Screening Gradient | **7%** |
| Railway Exclusion Buffer | **5 m** |
| Weighted Accessibility Criteria | **4** |

## Final Recommended Cycling Route

**Albany → Orewa → Warkworth → Wellsford**

<p align="center">
  <img src="./images/Result.png" width="420" alt="Final recommended cycling route">
</p>

<p align="center">
  <em>Recommended cycling corridor integrating terrain suitability, service accessibility and road network analysis.</em>
</p>

---

## Technical Skills

| Technical Area | Methods and Tools |
|---|---|
| GIS Software | ArcGIS Pro |
| Data Processing | Clip, Dissolve, Attribute Selection |
| Raster Analysis | DEM Processing, Slope Classification |
| Vector Analysis | Road Network and Spatial Overlay |
| Proximity Analysis | Multi-Distance Buffer Analysis |
| Decision Modelling | Multi-Criteria Decision Analysis (MCDA) |
| Accessibility Analysis | Weighted Service Accessibility |
| Network Analysis | Node Frequency and Connectivity |
| Route Optimisation | Customised Impedance Modelling |
| Visualisation | Thematic Mapping and Cartography |

## GIS Analysis Workflow

**Data Collection → Spatial Preprocessing → Terrain Analysis → Road Suitability → Service Accessibility → Weighted Modelling → Network Connectivity → Route Optimisation**

---

## GIS Methodology & Visualisations

### 1. Study Area & Existing Infrastructure

Defined the study boundary using LINZ locality data and prepared the existing road and cycling infrastructure datasets.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./images/Study%20area.jpg" width="330" alt="Study area">
      <br><b>Study Area</b>
    </td>
    <td align="center" width="50%">
      <img src="./images/existing%20cycle%20network.jpg" width="330" alt="Existing cycle network">
      <br><b>Existing Cycling Infrastructure</b>
    </td>
  </tr>
</table>

### 2. Terrain & Road Suitability

Processed a 25 m Digital Elevation Model and integrated slope classifications with road network data to identify suitable candidate road segments.

| Slope Gradient | Cycling Suitability |
|---|---|
| 0–3.5% | Preferred |
| 3.5–5% | Suitable for shorter sections |
| 5–7% | Challenging |
| Greater than 7% | Excluded |

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./images/slope%20analysis.jpg" width="400" alt="Slope analysis">
      <br><b>DEM-Based Slope Classification</b>
    </td>
    <td align="center" width="50%">
      <img src="./images/slope%20with%20road.jpg" width="400" alt="Road suitability">
      <br><b>Road Suitability Analysis</b>
    </td>
  </tr>
</table>

### 3. Road Safety & Public Service Accessibility

Applied spatial constraints and proximity analysis to evaluate road suitability and access to essential public services.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./images/Railway%20and%20Road%20Safety.png" width="330" alt="Road safety analysis">
      <br><b>Railway & Road Safety Constraints</b>
    </td>
    <td align="center" width="50%">
      <img src="./images/OpenSpace.jpg" width="400" alt="Public amenities">
      <br><b>Public Amenities Distribution</b>
    </td>
  </tr>
</table>

### 4. Multi-Criteria Weighted Accessibility Modelling

Developed a weighted spatial decision model to evaluate the relative accessibility of essential public services.

| Accessibility Criterion | Buffer Distance | Weight |
|---|---:|---:|
| Towns and Villages | 2 km | 40% |
| Public Open Spaces | 2 km | 30% |
| Public Toilets | 1 km | 15% |
| Bus Stops | 1 km | 15% |
| **Total** | | **100%** |

**Composite Accessibility Model**

> S = 0.40T + 0.30G + 0.15P + 0.15B

Where T represents towns and villages, G represents public open spaces, P represents public toilets, and B represents bus stops.

The weighted model prioritises road segments offering stronger access to essential services.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./images/services%20analysis.jpg" width="330" alt="Weighted accessibility analysis">
      <br><b>Weighted Service Accessibility</b>
    </td>
    <td align="center" width="50%">
      <img src="./images/weighted%20road%20analysis.png" width="330" alt="Network connectivity analysis">
      <br><b>Network Connectivity Analysis</b>
    </td>
  </tr>
</table>

### 5. Integrated GIS Analysis & Route Optimisation

Integrated terrain suitability, weighted service accessibility, network connectivity and road classification to evaluate candidate cycling corridors.

- Multi-layer spatial overlay
- Node frequency analysis
- Road classification and impedance modelling
- Route suitability assessment
- Final corridor identification

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./images/network%20connectivity.png" width="330" alt="Integrated GIS analysis">
      <br><b>Integrated Multi-Criteria Spatial Analysis</b>
    </td>
    <td align="center" width="50%">
      <img src="./images/GIS%20analysis.png" width="330" alt="Route optimisation">
      <br><b>Route Optimisation & Spatial Overlay</b>
    </td>
  </tr>
</table>

---

## Data Sources

| Organisation | Spatial Dataset |
|---|---|
| Land Information New Zealand (LINZ) | Road Geometry, Road Addressing, Suburb Locality |
| Manaaki Whenua – Landcare Research | North Island 25 m DEM |
| Auckland Transport | Cycle Facility Network |
| Auckland Council | Park Asset Location |
| OpenStreetMap | Roads, Buildings, Public Amenities and Land Features |

## Project Outcomes

- Identified an approximately 76 km recommended cycling corridor.
- Developed a multi-criteria spatial decision-making framework.
- Integrated multiple raster and vector datasets.
- Evaluated terrain, accessibility and potential network discontinuities.
- Produced thematic maps and spatial planning recommendations.

## Industry Applications

The analytical framework can be adapted to:

| Industry | Potential Application |
|---|---|
| Agriculture | Farm accessibility and operational route planning |
| Transport | Route optimisation and infrastructure planning |
| Environmental Management | Terrain and land suitability assessment |
| Infrastructure | Corridor selection and spatial constraint analysis |
| Logistics | Network accessibility and route suitability |
| Geospatial Consulting | Spatial decision support and multi-criteria modelling |

## Project Documentation

- Technical Research Report — to be added
- Academic Research Poster — to be added
- [Full GIS Map Collection](./images/)

---

## Author

**Shanna Xia**

Postgraduate Diploma in Arts (Geospatial Science) — Distinction

Massey University, New Zealand

---

*This project represents an academic GIS-based planning assessment rather than an officially approved or field-validated cycling route.*
