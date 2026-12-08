# SmartRoute AI – Intelligent Multi-Purpose Route Optimization System

SmartRoute AI is a **B.Tech CSE (Data Science)** Soft Computing academic project that applies evolutionary computation, swarm intelligence, and graph-theoretic routing to multi-location optimization, capacitated fleet management, simulated traffic-aware routing, and emergency ambulance dispatch.

Built with **Python, Streamlit, NumPy, Pandas, Plotly, Matplotlib, and Supabase Authentication**, SmartRoute AI provides an interactive multi-page workspace protected by user authentication, complete with comparative baselines, dynamic mid-journey replanning, high-DPI PNG chart exports, and CSV reporting.

---

## Project Overview

Combinatorial route optimization problems such as the **Travelling Salesperson Problem (TSP)** and the **Capacitated Vehicle Routing Problem (CVRP)** are NP-hard, meaning exhaustive brute-force enumeration grows factorially and becomes computationally intractable even for medium-sized location sets. SmartRoute AI addresses these challenges across four progressive engineering phases:

1. **Phase 1 – Core Genetic Algorithm (TSP) & Workspace Foundation:** Closed-loop route optimization using Tournament Selection, Order Crossover (OX), Swap Mutation, Elitism, and a 30-tour random baseline benchmark.
2. **Phase 2 – AI Lab (GA vs. ACO vs. PSO) & Multi-Vehicle Fleet Optimization (CVRP):** Head-to-head evolutionary/swarm benchmarking alongside a hybrid Capacitated & Distance-Constrained VRP solver (Clarke-Wright Savings, Polar Sweep, 2-opt, Relocate, Swap, 2-opt*, and Ruin-and-Recreate ILS).
3. **Phase 3 – Smart Traffic Simulation & Dynamic Replanning:** Synthetic road-network graph (Minimum Spanning Tree + $k$-nearest neighbors) with five simulated traffic states, Dijkstra route objectives, detour generation, and non-backtracking mid-journey replanning.
4. **Phase 4 – Emergency Ambulance Routing & Simulated Green Corridor:** Hospital Finder with availability and Emergency Department filtering, priority-weighted emergency route costing, four-strategy route comparison, simulated Green Corridor delay reduction, and live non-backtracking ambulance rerouting.

---

## Key Features

- **Operations Overview Dashboard (`app.py`):** Displays KPI cards (total optimizations, best distance, average improvement, active stop count), recent session activity, active coordinate snapshot, and one-click domain presets.
- **Route Optimizer Studio (`pages/1_Route_Optimizer.py`):** Configure GA hyperparameters (`population_size`, `generations`, `mutation_rate`, optional fixed seed), edit coordinates interactively, or upload validated `Name, X, Y` CSV datasets (3–50 unique locations).
- **AI Lab (`pages/5_AI_Lab.py`):** Fair multi-algorithm comparison of **Genetic Algorithm (GA)**, **Ant Colony Optimization (ACO)**, and **discrete swap-sequence Particle Swarm Optimization (PSO)** on the same distance matrix and shared 30-tour random baseline.
- **Fleet VRP (`pages/6_Fleet_Optimization.py`):** Configure heterogeneous vehicles (`Vehicle_ID`, `Name`, `Capacity`, `Start_Depot`, `Max_Distance`, `Available`), custom stop demands, workload balance weighting, and inspect unassigned-stop diagnostics.
- **Smart Traffic (`pages/7_Smart_Traffic.py`):** Generate simulated road networks, escalate traffic severity or simulate road blockages, compare `Minimum Distance`, `Minimum Travel Time`, and `Traffic Avoidance` objectives, and step vehicles forward without backtracking.
- **Emergency Response (`pages/8_Emergency_Response.py`):** Select ambulance unit, emergency type, and priority (`Critical`, `High`, `Normal`), filter eligible hospitals with open Emergency Departments, compare four routes (`Shortest Distance`, `Traffic-Aware`, `Emergency Optimized`, `Alternative`), toggle the **Simulated Green Corridor**, and export dispatch CSVs.
- **Analytics, History & Documentation (`pages/2_Analytics.py`, `pages/3_History.py`, `pages/4_About.py`):** Interactive Plotly visualizations, session run ledger, and 240-DPI PNG + CSV exports saved under `Results/runs/`.
- **Supabase Authentication:** Landing portal, sign-up with email verification, login, password reset (PKCE link or 6-digit recovery OTP), session token refresh, and a single-row 9-button horizontal workspace navbar.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Language & Runtime** | Python 3.10+ (verified on Python 3.13) |
| **Web UI & Navigation** | Streamlit (`>=1.38.0`), Custom Midnight-Purple & Indigo CSS |
| **Numerical & Data Processing** | NumPy (`>=1.26.0`), Pandas (`>=2.1.0`) |
| **Visualization & Exports** | Plotly (`>=5.20.0`), Matplotlib (`>=3.8.0`) |
| **Authentication & Config** | Supabase Python Client (`>=2.0.0`), `python-dotenv` (`>=1.0.0`) |
| **Automated Testing** | Python `unittest`, `unittest.mock`, `streamlit.testing.v1.AppTest` |

---

## Architecture Overview

SmartRoute AI follows a modular four-layer architecture keeping pure optimization engines independent of Streamlit UI code:

```text
Smart_Route_AI/
├── app.py                              # Landing / Auth portal & Operations Dashboard
├── pages/
│   ├── 1_Route_Optimizer.py            # GA Route Optimizer, Manual Editor & CSV Upload
│   ├── 2_Analytics.py                  # Interactive Plotly charts & CSV/240-DPI PNG exports
│   ├── 3_History.py                    # Session optimization ledger & run inspector
│   ├── 4_About.py                      # Project & GA pipeline documentation
│   ├── 5_AI_Lab.py                     # Fair GA vs. ACO vs. PSO benchmark lab
│   ├── 6_Fleet_Optimization.py         # Capacitated & Distance-Constrained VRP studio
│   ├── 7_Smart_Traffic.py              # Simulated traffic network & dynamic replanning
│   └── 8_Emergency_Response.py         # Emergency ambulance dispatch & Green Corridor
├── algorithms/
│   ├── genetic_algorithm.py            # Core GA (Tournament, OX, Swap Mutation, Elitism)
│   ├── ant_colony.py                   # ACO (Pheromone trails, evaporation, elitist deposit)
│   ├── pso.py                          # Discrete swap-sequence PSO
│   ├── base.py                         # Shared 30-tour baseline & unified benchmark runner
│   ├── vrp.py                          # Clarke-Wright, Polar Sweep & Memetic CVRP solver
│   ├── traffic_routing.py              # Dijkstra traffic objectives & non-backtrack replanning
│   └── emergency_routing.py            # Priority cost model, 4-route compare & Green Corridor
├── utils/
│   ├── auth.py & auth_ui.py            # Supabase auth flows & 9-button top navbar
│   ├── distance.py & validation.py     # Vectorized Euclidean matrix & strict validators
│   ├── traffic.py & emergency.py       # Simulated TrafficNetwork & Hospital Finder models
│   ├── visualization.py & styling.py   # Plotly figures, PNG exporters & CSS theme
│   └── storage.py                      # Sample presets, session state & CSV/run exports
├── data/                               # 6 bundled domain CSV presets
├── tests/                              # 7 automated test modules (66 tests)
├── Results/                            # Baseline figures & saved run bundles
├── reports/                            # Academic project report (DOCX & PDF)
├── screenshots/                        # Captured dashboard screenshots directory
└── backups/                            # Pre-change project backups
```

---

## Installation Instructions

1. **Navigate to the project root:**
   ```powershell
   cd D:\Smart_Route_AI
   ```

2. **(Recommended) Create and activate a virtual environment:**
   ```powershell
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   ```

3. **Install Python dependencies:**
   ```powershell
   pip install -r requirements.txt
   ```

4. **Configure Supabase Authentication (`.env`):**
   ```powershell
   Copy-Item .env.example .env
   ```
   Open `.env` and populate your own Supabase **Project URL** (`SUPABASE_URL`) and **anon / publishable key** (`SUPABASE_ANON_KEY`) from **Supabase Dashboard → Project Settings → API**, keeping `SUPABASE_REDIRECT_URL=http://localhost:8501`. Never commit `.env` or use a `service_role` key.

---

## How to Run the Application

Launch the Streamlit dashboard locally from `D:\Smart_Route_AI`:

```powershell
streamlit run app.py
```

By default, Streamlit serves the application at `http://localhost:8501`.

---

## Screenshots

Store captured UI screenshots in the `screenshots/` directory using the naming convention below (also referenced in `reports/SmartRoute_AI_Project_Report.docx` and `reports/SmartRoute_AI_Project_Report.pdf`):

| View | Recommended Filename |
| :--- | :--- |
| Login & Authentication Portal | `screenshots/01_login_page.png` |
| Main Operations Dashboard | `screenshots/02_main_dashboard.png` |
| Route Optimizer Studio | `screenshots/03_route_optimizer.png` |
| AI Lab (GA vs. ACO vs. PSO) | `screenshots/04_ai_lab.png` |
| Fleet Optimization (CVRP) | `screenshots/05_fleet_optimization.png` |
| Smart Traffic Simulation | `screenshots/06_smart_traffic.png` |
| Emergency Response & Green Corridor | `screenshots/07_emergency_response.png` |
| Analytics & Export Center | `screenshots/08_analytics.png` |

---

## Testing Information

SmartRoute AI includes **66 automated unit and Streamlit UI integration tests** across 7 test modules (`tests/`):

- `tests/test_genetic_algorithm.py` (16 tests)
- `tests/test_ai_lab_algorithms.py` (7 tests)
- `tests/test_vrp_fleet.py` (5 tests)
- `tests/test_smart_traffic.py` (6 tests)
- `tests/test_emergency_routing.py` (7 tests)
- `tests/test_auth.py` (12 tests, mocked Supabase flows)
- `tests/test_dashboard_and_exports.py` (13 tests, including headless `AppTest` checks across all 9 pages)

Run the complete test suite:

```powershell
python -m unittest discover -s tests -v
```

**Latest Verified Result:** `Ran 66 tests` — **66 passed, 0 failed, 0 errors**.

---

## Limitations

- **2D Euclidean Coordinate Space:** All stops and maps use planar `(X, Y)` Euclidean coordinates rather than real-world GPS latitude/longitude or street-network map tiles.
- **Simulated Traffic & Green Corridor:** Road congestion levels, speed multipliers, blockages, and Green Corridor priority signal reductions are synthetic simulation models; no live traffic APIs or physical traffic signals are controlled.
- **In-Memory Session Persistence:** Active datasets, optimization history, and hospital/traffic states live in `st.session_state` (with optional CSV/PNG export bundles to `Results/runs/`) rather than an external database.
- **Metaheuristic Near-Optimality:** GA, ACO, PSO, and hybrid VRP solvers yield high-quality near-optimal routes quickly without claiming mathematical proof of global optimality.

---

## Future Scope

- Geographic road-network routing via OpenStreetMap / OSRM / GraphHopper APIs.
- Persistent PostgreSQL storage (via Supabase) for optimization history, fleet presets, and hospital registries.
- Delivery time-window constraints (VRPTW) and multi-pickup emergency dispatch.
- Hybrid memetic local-search integration (2-opt / Lin-Kernighan) across AI Lab algorithms.
- Live GPS and authorized external traffic-feed integration for production deployment.
