# 🌍 TERRA5 — WORLDVIEW
### Tactical Geospatial Intelligence Platform

> A real-time 3D globe intelligence dashboard running entirely in the browser — tracking live flights, satellites, earthquakes, wildfires, volcanoes, and ships across the entire planet.

![Platform](https://img.shields.io/badge/Platform-Web%20Browser-00ff9d?style=flat-square&labelColor=060a0f)
![License](https://img.shields.io/badge/License-MIT-00ff9d?style=flat-square&labelColor=060a0f)
![Status](https://img.shields.io/badge/Status-Live-00ff9d?style=flat-square&labelColor=060a0f)
![Data](https://img.shields.io/badge/Data-Real--Time-00ff9d?style=flat-square&labelColor=060a0f)

---

## 🚀 Live Demo

👉 **[Open WORLDVIEW](https://dinkar12.github.io/terra5/)**

---

## 📡 What It Tracks

| Layer | Source | Update |
|-------|--------|--------|
| ✈️ Live Flights (800+) | OpenSky Network | Every 60s |
| 🛰 Satellites (19) | wheretheiss.at + orbital math | Every 5min |
| 🌋 Earthquakes (M2.5+) | USGS Real-Time Feed | Every 2min |
| 🔥 Wildfires / Hotspots | NASA FIRMS VIIRS | Every 10min |
| 🌋 Active Volcanoes (15) | Curated global dataset | Static |
| 🚢 Ships (20) | Major shipping lanes | Demo |
| 🗺️ Country Borders | Natural Earth GeoJSON | Static |

---

## 🎮 Features

### 🖱️ Click Anything
Click any object on the globe to get a full intelligence panel:
- **Planes** → Callsign, altitude, speed, heading, ICAO code, and which **country it's flying over**
- **Satellites** → Name, orbit type (LEO/MEO/GEO), altitude, NORAD ID, ground location
- **Earthquakes** → Magnitude, depth type, time ago, exact place name
- **Volcanoes** → Eruption status, elevation, country
- **Wildfires** → Fire Radiative Power (MW), brightness, location
- **Ships** → Vessel name, type, flag, speed, length

### 🎨 Visual Modes
Switch between 6 tactical display modes:
- **NORMAL** — Standard satellite imagery
- **NVG** — Night Vision Green phosphor simulation
- **FLIR** — Forward Looking Infrared thermal imaging
- **CRT** — Retro CRT monitor with scanlines
- **NOIR** — High contrast black & white
- **SNOW** — Cold blue winter filter

### 🔍 Search & Navigate
- Type any **city name** or **lat,lon coordinates** to fly there instantly
- 12 **Quick Fly-To** buttons for major cities worldwide (including Chennai & Mumbai)
- Click any item in the **feed panels** to fly the globe to that location

### ⚠️ Smart Alerts
- Auto alert ticker for **M6.0+ earthquakes**
- Alert for **actively erupting volcanoes**

### 🛤️ Flight Trails
Toggle purple trail lines behind aircraft to visualize flight paths

### 🗺️ Map Layers
- ArcGIS satellite imagery base layer
- OpenStreetMap roads and labels overlay (city names, roads visible on zoom)
- Green country border polylines

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| [CesiumJS 1.114](https://cesium.com) | 3D globe rendering engine |
| [OpenSky Network API](https://opensky-network.org) | Live flight data |
| [USGS Earthquake API](https://earthquake.usgs.gov) | Real-time seismic data |
| [wheretheiss.at](https://wheretheiss.at) | ISS live position |
| [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov) | Wildfire hotspot data |
| [Nominatim / OSM](https://nominatim.openstreetmap.org) | Reverse geocoding |
| [Natural Earth](https://naturalearthdata.com) | Country border GeoJSON |
| GLSL Shaders | Custom visual mode post-processing |

---

## 🖥️ How to Run Locally (Windows)

```bash
# 1. Clone the repo
git clone https://github.com/Dinkar12/terra5.git
cd terra5

# 2. Start a local web server
python -m http.server 8000

# 3. Open in browser
# Go to: http://localhost:8000/index.html
```

> ⚠️ Must be served via a local server — opening index.html directly won't work due to browser CORS restrictions.

---

## 📸 Screenshots

> *(Add screenshots here after deployment)*

---

## 🌐 Data Sources & APIs

All data sources used are **free and open**:

- **OpenSky Network** — `opensky-network.org/api/states/all`
- **USGS Earthquake Feed** — `earthquake.usgs.gov/earthquakes/feed/v1.0/summary/2.5_day.geojson`
- **wheretheiss.at** — `api.wheretheiss.at/v1/satellites/25544`
- **NASA FIRMS** — `firms.modaps.eosdis.nasa.gov`
- **OpenStreetMap Nominatim** — `nominatim.openstreetmap.org/reverse`
- **ArcGIS World Imagery** — `services.arcgisonline.com`

---

## ⚡ Keyboard & Controls

| Action | Control |
|--------|---------|
| Rotate globe | Left click + drag |
| Zoom | Scroll wheel |
| Tilt | Right click + drag |
| Click object | Left click |
| Close info panel | Click ✕ |

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

## 🙏 Credits

Built with ❤️ using [CesiumJS](https://cesium.com), open data from USGS, OpenSky, NASA, and OpenStreetMap contributors.

Originally inspired by the [Terra5](https://github.com/portwally/Terra5) macOS project by [@portwally](https://github.com/portwally).

---

<div align="center">
  <sub>WORLDVIEW — See everything. Know everything.</sub>
</div>
