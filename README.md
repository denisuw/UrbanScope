# UrbanScope

**UrbanScope** is an open-source 3D geospatial digital twin framework designed to support **3D cadastre, urban environmental analysis, and inclusive city planning**.

The platform is developed as a **research-driven software backbone** that integrates multi-source geospatial data into a web-based 3D environment using open standards and open technologies.

---

## 🌍 Why UrbanScope?

Urban geospatial systems are often fragmented across sectors, datasets, and platforms. UrbanScope addresses this gap by providing a unified and extensible framework that connects:

- 3D city models (CityJSON / CityGML concepts)
- Hybrid spatial databases (MongoDB + PostgreSQL/PostGIS)
- Interactive web visualization (Three.js)
- Urban simulation modules (cadastre, vegetation, shadow, flood)

UrbanScope is not just a viewer — it is a **digital twin backbone** for analysis, simulation, and decision support.

---

## 🎯 Research Scope

UrbanScope focuses on three main domains:

### 1. 3D Cadastre
- Representation of legal and physical boundaries
- Visualization of ownership in vertical space
- Attribute-based querying of land and property

### 2. Urban Environment
- 3D vegetation modeling
- Building and tree shadow analysis
- Flood simulation and visualization
- Environmental comfort indicators

### 3. Inclusive Urban Planning
- Walkability and shading analysis
- Spatial indicators for accessible public space
- Integration of legal and environmental perspectives

---

## 🏗️ System Architecture

UrbanScope follows a **three-tier architecture**:

### Presentation Layer
- Web-based 3D interface
- Three.js rendering engine
- Interactive visualization

### Application Layer
- Node.js + Express.js API
- Business logic and simulation modules
- ETL pipeline for spatial data transformation

### Data Layer
- **MongoDB** → CityJSON storage (hierarchical data)
- **PostgreSQL/PostGIS** → spatial queries and topology

---

## ⚙️ Key Features

- Load and visualize 3D city models in browser
- Parse CityJSON into efficient 3D geometries
- Interactive object selection and editing
- Hybrid database synchronization (MongoDB ↔ PostGIS)
- 3D cadastral query and visualization
- Shadow simulation based on solar position
- Flood visualization with dynamic water levels
- Vegetation modeling and spatial analysis

---

## 🧰 Technology Stack

### Geospatial Processing
- QGIS
- 3dfier
- UAV orthophoto, DSM, DTM

### Backend
- Node.js
- Express.js
- MongoDB
- PostgreSQL/PostGIS

### Frontend
- JavaScript (ES6+)
- Vite
- Three.js
- HTML5 / CSS3

### Standards
- CityJSON
- CityGML (conceptual)
- GeoJSON
- REST API

---

## 📁 Repository Structure
urbanscope/
│
├── apps/
│   ├── web/                 # Frontend (Three.js viewer)
│   └── api/                 # Backend (Node.js + Express)
│
├── packages/                # Shared modules (optional monorepo)
│   ├── core/
│   ├── cityjson-tools/
│   └── gis-utils/
│
├── data/
│   ├── raw/                 # UAV, orthophoto, DSM, DTM (NOT tracked)
│   ├── processed/           # CityJSON, GeoJSON
│   └── samples/             # Small demo datasets
│
├── database/
│   ├── mongodb/
│   ├── postgis/
│   └── migrations/
│
├── docs/
│   ├── overview/
│   ├── methodology/
│   ├── deployment/
│   ├── api/
│   └── research/
│
├── scripts/
│   ├── import-cityjson.js
│   ├── sync-db.js
│   └── benchmark.js
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── performance/
│
├── examples/
│   ├── minimal-demo/
│   ├── cadastral-demo/
│   └── flood-demo/
│
├── infra/
│   ├── docker/
│   └── nginx/
│
├── .github/
│   ├── workflows/
│   └── ISSUE_TEMPLATE/
│
├── README.md
├── LICENSE
├── .gitignore
├── docker-compose.yml
└── .env.example
