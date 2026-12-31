# EPC Solar Engine — Landing Page, Web Sandbox & EPD Benchmarks (v0.5.0)
### *Interactive Web Sandbox, Product Showcase & Open-Source EPD / SAM CEC Benchmarks*

![Release](https://img.shields.io/badge/Release-v0.5.0-38BDF8?style=for-the-badge)
![Data-Type](https://img.shields.io/badge/Data-Parquet%20%7C%20CSV%20%7C%20JSON-3776AB?style=for-the-badge&logo=apacheparquet)
![License](https://img.shields.io/badge/License-CC--BY--4.0-009688?style=for-the-badge)
![Main Repo](https://img.shields.io/badge/Core%20Engine-epc--solar--engine-646CFF?style=for-the-badge&logo=github)

---

> [!IMPORTANT]
> **Official Dataset Hub:** This repository houses the standardized **Environmental Product Declaration (EPD) Scope 3 Life Cycle Assessment (LCA) benchmarks** and **NREL SAM CEC PV module performance datasets** used by the **[EPC Solar Engine](https://github.com/Realsinister/epc-solar-engine)** software platform.

---

## 📂 Included Datasets & Benchmarks

1. **SAM CEC PV Module Database (`datasets/sam_cec_modules.parquet`):**
   - Contains electrical performance specifications (STC Power, Efficiency, Temperature Coefficients, Degradation Rates) for 500+ commercial & utility-scale PV modules.
2. **EPD Scope 3 Carbon Footprint Benchmarks (`datasets/epd_lca_benchmarks.json`):**
   - Standardized EN 15804 / ISO 14040 Life Cycle Assessment Scope 3 embodied carbon metrics (A1-A3 raw material extraction, module manufacturing, inverter manufacturing, BOS racking).
3. **Custom Vendor EPD Upload Schemas (`templates/vendor_epd_template.csv`):**
   - Sample CSV/Excel templates for importing proprietary vendor EPD declarations into the calculation engine.
4. **Zero-Install Interactive Web Sandbox (`sandbox.html` — New in v0.5.0):**
   - Browser-native simulation of TOPSIS module ranking, Positive-NPV bankability sieving, BESS co-location LCOS, and 24-hour Duck-Curve clipping & arbitrage for macOS, Linux, and mobile reviewers.

---

## ⚡ Core Software Engine

For the full-stack decision support software platform (FastAPI, React 19, MCDA TOPSIS calculation engine, ReportLab PDF exporter), visit the main repository:

👉 **[https://github.com/Realsinister/epc-solar-engine](https://github.com/Realsinister/epc-solar-engine)**  
👉 **Live Browser Sandbox (`v0.5.0`):** **[https://realsinister.github.io/epc-solar-landing-page/sandbox.html](https://realsinister.github.io/epc-solar-landing-page/sandbox.html)**  
👉 **Root Engineering & AI Ops Hub (`v0.5.0`):** **[https://realsinister.github.io/](https://realsinister.github.io/)** (`ops-doc2schema-engine` · `ops-workflow-mcp-engine` · `ops-gridguard-engine` · `ops-signal-engine`)

---

## 📄 License
Data schema and benchmark files are distributed under the **Creative Commons Attribution 4.0 International License (CC BY 4.0)**.
