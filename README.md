# EPC Solar Engine

![EPC Solar Engine](assets/hero_dashboard.png)

Welcome to the official repository for the **EPC Solar Engine** — a next-generation PV Module Multi-Criteria Decision Analysis (MCDA) and Executive Financial Optimizer built as a standalone desktop library for utility-scale solar EPCs.

---

## 🛑 Intellectual Property Restriction Notice
**The full EPC Solar Engine source code, including its proprietary TOPSIS scoring algorithms, dynamic LCOE optimization logic, and Executive Financial layers, is strictly locked to protect intellectual property.** 

This repository serves as the public-facing hub and documentation for the project. To allow stakeholders to experience the speed and utility of the engine, a mathematically-limited **Alpha Demo** is available for download below.

---

## 🚀 Alpha Demo Available Now
We have released a sandboxed **Alpha Demo** for public testing and portfolio demonstration. The downloadable executable is a natively compiled Windows binary containing a restricted version of the physics engine.

### Demo Limitations
- **Module Ranking:** Locked to display only the Top 5 modules.
- **Optimization Scenario:** Hard-locked to the "Eco-Flagship (Minimize Carbon)" scenario.
- **Project Scope:** Maximum project size capped at 5 MWp.

📥 **[Download the Alpha Demo (Windows Executable) in the Releases Tab](https://github.com/Realsinister/epc-solar-landing-page/releases)**

---

## ⚙️ Under the Hood: Data & Architecture
While the proprietary math is hidden, the engine is built upon rigorous, real-world data science and modern software architecture.

### Real-World Datasets
- **SAM CEC Module Database:** Utilized for accurate baseline electrical parameters and temperature coefficients across the industry.
- **Logistical Carbon Benchmarks:** Integrated with real-world LCA (Life Cycle Assessment) and EPD metrics to calculate exact Scope 3 logistical carbon footprints.
- *(Note: Specific proprietary yield-modifiers and supply chain pricing data have been removed from the public alpha).*

### Tech Stack
- **FastAPI & Python:** The core physics engine is built on Python, utilizing FastAPI to handle asynchronous calculation requests.
- **Parquet / PyArrow Database:** Replaced legacy relational databases with predicate-pushdown Parquet data structures, enabling zero-latency querying and evaluation across 21,000+ PV modules.
- **Nuitka Compilation:** The entire Python backend and React frontend are natively compiled into a seamless, offline Windows `.exe` application—no terminal or Python installation required.
- **React & Vite Frontend:** A premium, glassmorphism UI built with TailwindCSS and Recharts for interactive Radar and Tornado analytics.

---

## 🔒 Full-Fledged Premium Features (Private Engine)
The unrestricted premium version of the software is actively utilized for utility-scale project modeling. Its full capabilities include:
* **1-Click Executive PDF Export (Phase 2):** Generates formal 2-page C-Suite Procurement Briefing PDF reports equipped with project parameters, top-3 winner comparison matrices, LCA carbon footprint stacks, and automated executive pitch defenses.
* **Custom EPD & Vendor Data Upload (Phase 3):** Enables "Bring Your Own Data" CSV/Excel uploading for vendor quotes.
* **Multi-Block Hybrid Deployment Strategy:** Intelligently pairs primary LCOE leader modules with secondary carbon-offset modules across inverter blocks while maintaining strict 100% MPPT & string uniformity.
* **Interactive Pareto Trade-Off Frontier (Phase 1):** Interactive 2D scatter surface plotting System LCOE (€/MWh) vs System Embodied Carbon (kgCO2e/kWp) with TOPSIS-weighted bubble scaling. Clicking any data point instantly focuses the Deep-Dive Analytics on that panel.
* **Inverter Database & BOS Configurator:** Real-world inverter dataset (Sungrow, SMA, Huawei, SolarEdge) with dynamic DC/AC ratio clipping, BOS racking/cabling carbon accounting, and Year 15 inverter replacement CAPEX modeling (-10% EoL credit).
* **SQLite Simulation History & Comparison:** Local, privacy-first SQLite repository (`sim_history.db`) logging simulation runs with a dedicated side-by-side comparative dashboard evaluating inputs, winning panels, carbon footprints, and financial metrics.
* **Dynamic Bifacial Albedo Physics:** Real-time calculation of rear-side energy gain based on ground reflectance factors, panel view angles, and bifaciality coefficients.
* **Unrestricted MCDA Modeling:** Full access to the TOPSIS mathematical matrix, allowing for cost-biased (LCOE) or efficiency-biased (Space Constrained) procurement ranking.
* **Financial Tornado Sensitivity:** Real-time manipulation of CAPEX/OPEX inputs to visualize IRR and NPV impacts instantly.
* **Automated Executive Pitch Generator:** Synthetic natural language generation of board-ready elevator pitches defending procurement choices based on Pareto dominance.

---

## 🔮 In Active Development & Upcoming Features
We are currently expanding the private engine's backend to include advanced capabilities:
* **8,760-Hour Irradiance Profiles (Phase 4):** Vectorized hourly solar profiles to evaluate diurnal weather shifts and Time-of-Use PPA tariffs.
* **Battery Storage (BESS) LCA Integration (Phase 5):** Complete Hybrid Solar + Storage optimizer evaluating LCOE/LCOS and $GWP_{BESS}$ embodied carbon.
* **AI Predictive Integration:** Machine Learning models to forecast yield degradation and predict long-term financial impacts based on local climate data.

## Developer Contact
For business inquiries, access to the full premium software, or to discuss the mathematical implementation of the MCDA and Life Cycle Assessment tracking, please contact the developer:

**Yash Gupta**
- [LinkedIn Profile](https://www.linkedin.com/in/yashjgupta/)
