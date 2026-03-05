# 🏥 MEDISIGHT - Nagpur Hospital Intelligence Dashboard

> Shifting Indian hospitals from reactive crisis management → proactive intelligent operations.

Built for **Mumbai Hackathon 2026** 🏆

## 🎯 What It Does

MEDISIGHT is a unified dashboard that:
1. **Tracks bed availability** across 15 real Nagpur hospitals in real-time
2. **Routes ambulances** to the *best* hospital (not just nearest) using a smart scoring algorithm
3. **Alerts staff** when hospitals reach surge capacity (red/yellow/green system)

## 🛠️ Tech Stack

| Component | Technology | License |
|-----------|-----------|---------|
| Backend | Python Flask | BSD |
| Database | SQLite | Public Domain |
| Frontend | HTML, CSS, JavaScript | - |
| Maps | Leaflet.js | BSD-2 |
| Map Tiles | OpenStreetMap | ODbL |
| Routing | OSRM | BSD-2 |
| Charts | Chart.js | MIT |

**⚠️ No proprietary APIs used. Everything is open source.**

## 📊 Data Sources

- **Hospital locations:** OpenStreetMap + National Health Portal (NHP India)
- **Hospital names & info:** data.gov.in (Open Government Data Platform)
- **Bed counts:** Simulated based on real hospital capacities
- **Coordinates:** Real latitude/longitude for all 15 Nagpur hospitals

## 🚀 How to Run

```bash
# 1. Clone the repo
git clone https://github.com/your-username/medisight.git
cd medisight

# 2. Install dependencies
pip install -r requirements.txt

# 3. Set up database with real Nagpur hospital data
python seed_data.py

# 4. Run the app
python app.py

# 5. Open in browser
# http://localhost:5000
```

## 🔑 Demo Logins

| Hospital | Username | Password |
|----------|----------|----------|
| GMCH Nagpur | hospital1 | medisight1 |
| AIIMS Nagpur | hospital2 | medisight2 |
| IGGMCH | hospital3 | medisight3 |

(Each hospital 1-15 has its own login)

## 📱 Three User Views

### 1. Public Dashboard (`/`)
Anyone can see real-time bed availability across all Nagpur hospitals on an interactive map.

### 2. Ambulance Routing (`/ambulance`)
Ambulance drivers set their GPS location and find the **best** hospital based on:
- Distance (40% weight)
- Bed availability (35% weight)
- Surge status (25% weight)

### 3. Hospital Admin (`/admin/login`)
Hospital staff log in to update bed counts. Changes reflect immediately on the public dashboard.

## 🧠 Smart Routing Algorithm

Our algorithm doesn't just find the nearest hospital. It calculates a **weighted score**:

```
Score = (Distance × 0.40) + (Bed Scarcity × 0.35) + (Surge Level × 0.25)
```

Lower score = better hospital. This prevents ambulances from overwhelming one hospital.

## 👥 Team

- **Member 1** - Frontend & Presentation
- **Member 2** - Backend & Database
- **Member 3** - Data Collection & Testing

## 📄 License

MIT License - Open Source
