# AirSentinel

**AI fault detection for air handling units (AHUs)**

AirSentinel watches every air handling unit in a fleet of buildings. It names the fault, points to the part that failed, and gives the technician the repair steps.

**Live:** https://airsentinel.twinstackstudio.com

> Final Year Project (BS Computer Science). The original 2024 version is in [Final_Year_Project_AHU](https://github.com/Bhatti89/Final_Year_Project_AHU); this repository shows the rebuilt version.

![AirSentinel command centre](./assets/airsentinel-dashboard.png)

## Results

All scores are measured on units the model never saw during training (4-fold cross-validation, grouped by unit).

| Measure | Result |
| --- | --- |
| Single readings named correctly | 97.8% |
| 3-hour diagnoses named correctly | 97.5% |
| Fault episodes named correctly | 96.4% |
| False alarms on healthy readings | 0.41% |
| Anomaly detector AUC | 0.951 |

## What it does

- **Diagnosis:** a LightGBM classifier names one of 12 faults from a unit's sensor readings (stuck dampers, passing or stuck valves, fouled coil, clogged filter, slipping fan belt, duct leakage, drifted sensors). An Isolation Forest flags unusual behaviour that has no name yet.
- **Where and how to fix it:** each fault maps to a part on an animated schematic of the unit, with symptoms, likely causes, repair steps, tools and time.
- **Alarm handling:** acknowledge, assign to a technician, track work and notes.
- **Planned maintenance:** routine tasks per unit with due dates and sign-off. Filter changes follow each unit's measured pressure drop.
- **Operations reports:** energy used against a healthy baseline, avoidable cost, faults raised and cleared, mean time to clear.
- **Ask Sentinel:** an assistant that answers questions in English, Urdu or Roman Urdu. Every number it quotes comes from the live fleet data.
- **Fault Lab:** break a unit on purpose and watch the model find it.

![Operations report](./assets/airsentinel-reports.png)

![Planned maintenance](./assets/airsentinel-maintenance.png)

## The data

There is no public dataset of a city's AHUs with labelled faults, so the fleet is simulated: 8 buildings, 64 units, one year of readings every 15 minutes (2.24 million rows) with 928 fault episodes. Each unit is a physical model (mixing box, filter, coils, fan, duct, zones) running real control sequences. Faults are injected where they physically happen, and the controls react to them.

These numbers describe the simulated fleet. A real building would need its own history before they could be trusted.

## Architecture

```mermaid
flowchart LR
  SIM[Physical AHU simulator<br/>8 buildings · 64 units · 1 year] --> M[Fault models<br/>LightGBM 12-class + Isolation Forest]
  M --> API[Fleet service]
  KB[Fault knowledge base<br/>part · causes · repair steps] --> API
  PM[Maintenance planner] --> API
  API --> CP[Ask Sentinel<br/>assistant]
  API --> UI[Web console<br/>command centre · alarms · maintenance · reports]
```

## Tech stack

Python · LightGBM (GPU) · Isolation Forest · scikit-learn · pandas · Flask · React

## Source code

The source code is private. This repository shows what the system does and how well it works. I'm happy to walk through the code and design in an interview.

© 2026 Wasil Nadeem. All rights reserved.
