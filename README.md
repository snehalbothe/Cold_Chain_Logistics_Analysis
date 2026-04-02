# Cold Chain Transit Investigation: Operational Resilience & Integrity
### Human-Centric Examination into Logistics Deviations

**Theme:** *"Where the chain breaks, the human factor is usually found."*

This repository is built for **Data Analysts** to investigate the friction points in a logistics network. It moves beyond standard KPI reporting by specifically looking for behavioral anomalies (like "Gaming the System") and operational bottlenecks.

---

## 📂 Workspace Structure

| Directory | Purpose |
| :--- | :--- |
| **[`data/`](file:///e:/Data%20Analysis%20Project/Cold_Chain_Logistics_Analysis/data/)** | Storage for `cold_chain_logs_raw.csv` and the feature-augmented logs. |
| **[`notebooks/`](file:///e:/Data%20Analysis%20Project/Cold_Chain_Logistics_Analysis/notebooks/)** | Primary investigative notebooks focusing on shift friction and reporting integrity. |
| **[`scripts/`](file:///e:/Data%20Analysis%20Project/Cold_Chain_Logistics_Analysis/scripts/)** | Utilities for simulating messy manual logs and extracting project-level features. |

---

## 🔍 Core Investigations

### 1. Shift-Change Friction ([Investigation 01](file:///e:/Data%20Analysis%20Project/Cold_Chain_Logistics_Analysis/notebooks/investigation_01_operational.ipynb))
Analyzing temperature spikes across facilities to identify the "Shift Change Shadow"—consistent breakdowns mirroring human team hand-offs at 2 PM.

### 2. Reporting Integrity Radar ([Investigation 02](file:///e:/Data%20Analysis%20Project/Cold_Chain_Logistics_Analysis/notebooks/investigation_02_integrity_radar.ipynb))
A specialized tool that ranks hubs based on their reporting honesty.
- **The Friday Rush**: Flagging sites that close their backlog suspiciously fast before the weekend.
- **Latency Tracking**: Measuring how long employees wait to report a mistake.

## 🛠️ Tooling
- **Simulators**: [`util_simulate_human_logs.py`](file:///e:/Data%20Analysis%20Project/Cold_Chain_Logistics_Analysis/scripts/util_simulate_human_logs.py) creates realistic, messy data with typos and drift.
- **Extractors**: [`util_feature_extraction.py`](file:///e:/Data%20Analysis%20Project/Cold_Chain_Logistics_Analysis/scripts/util_feature_extraction.py) handles the business logic for calculating friction and heat intensity.

---
*Vibing with the truth in the data. Stay cold.*
