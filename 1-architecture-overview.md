# Architecture Overview

> **[[Home]]** › Architecture Overview

---

Crusher-to-the-Bridge is a biodefense digital twin designed to simulate multi-pathogen outbreaks in maritime environments. It functions as a **bridging package** — a middleware layer that orchestrates five independent simulation domains into a unified, epoch-driven feedback loop [`OPERATORS_MANUAL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/OPERATORS_MANUAL.md?plain=1)

The system follows a strict decoupled architecture where domain-specific logic (e.g., HVAC transport, agent biology, diagnostics) is isolated within specialized engines, while a central orchestrator manages data flow, state transitions, and the execution of reactive protocols [`README.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/README.md?plain=1)

## The Orchestration Loop

The simulation is driven by the `ShipSimulation` class (part of the Picard framework), which is invoked by the `orchestrator.py` master script [`orchestrator.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator.py) Each simulation cycle (epoch) represents a discrete unit of time where the following sequence occurs:

  1. **Agent Mobility & Biology**: The `KorkinShipEngine` advances agent SIR states and locations [`orchestrator_epoch.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_epoch.py)
  2. **Environmental Transport** : Pathogens are distributed via the `TransmissionCore` (six-pathway model) and the `ContamTransportEngine` (HVAC mass-balance) [`orchestrator_record.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_record.py)
  3. **Observation & Sampling**: Six diagnostic instruments sample the environment and agents, generating telemetry across three fidelity tiers [`orchestrator_types.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_types.py)
  4. **Reactive Protocols** : The `ProtocolEngine` evaluates instrument "stoplights" (GREEN/AMBER/RED) to activate or deactivate Standing Operating Procedures (SOPs) [`orchestrator_init.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_init.py)
  5. **Cost Accounting** : The `CostLedger` debits financial, material, labor, and Operational Impact Score (OIS) resources [`orchestrator_record.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_record.py)

### Core Orchestrator Modules

Module| Responsibility  
---|---  
`orchestrator_types.py`| Defines the `SimulationState` container, instrument bundles, and shared constants [`orchestrator_types.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_types.py)  
`orchestrator_init.py`| Handles spatial layout loading, ship graph setup, and engine construction [`orchestrator_init.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_init.py)  
`orchestrator_epoch.py`| Contains per-epoch logic for FRED compliance, infection progression, and sampling [`orchestrator_epoch.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_epoch.py)  
`orchestrator_record.py`| Serializes simulation history, multi-pathogen summaries, and lab notebook data [`orchestrator_record.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_record.py)  
`orchestrator_display.py`| Manages terminal-based progress bars and initialization banners [`orchestrator_display.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_display.py)  
  

## System Domains and Data Flow

The architecture bridges "Natural Language Space" (SOPs, ship zones, symptoms) to "Code Entity Space" (JSON contracts, engine classes, telemetry schemas).

### Decoupled Simulation Domains

The system integrates five primary domains, each documented in detail on their respective child pages:

  * **Infection Dynamics** : Adapts the Korkin Lab Java ABM to handle agent SIR states, clinical progression (EMOD), and behavioral compliance (FRED). For details, see [[1.1-infection-dynamics-bridge|Infection Dynamics Bridge]].
  * **Transmission Core** : A six-pathway engine (Direct, Droplet, HVAC, Fomite, Food, Environmental) that calculates pathogen dose delivery. For details, see [[1.2-four-pathway-transmission-core|Four-Pathway Transmission Core]].
  * **HVAC Transport** : A CONTAM-style mass-balance model for inter-zone aerosol drift driven by `air_flow_paths.json`. For details, see [[1.3-contam-hvac-transport-bridge|CONTAM HVAC Transport Bridge]].
  * **Physiological Monitoring** : Simulates wearable device data (Oura, Garmin) and uses a confounder-aware anomaly scorer. For details, see [[1.4-wearable-physiological-monitoring|Wearable Physiological Monitoring]].
  * **Observation Engine** : A suite of six diagnostic instruments with native Python noise models and turnaround time (TAT) logic. For details, see [[1.5-observation-engine-and-instruments|Observation Engine and Instruments]].

## Operational Feedback Loop

The "Crusher Labs" suite creates an autonomous feedback loop. Unlike traditional simulations with hardcoded schedules, interventions in this system are triggered dynamically by diagnostic data [`OPERATORS_MANUAL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/OPERATORS_MANUAL.md?plain=1)

### Key Reactive Components

  * **Protocol Engine** : Evaluates conditions such as `min_zones_affected` or `stoplight_level` to activate SOPs and apply physics modifiers. For details, see [[1.6-reactive-protocol-engine|Reactive Protocol Engine]].
  * **Cost Ledger** : Tracks the operational and financial impact of all actions, including the 4th dimension: Operational Impact Scores (OIS). For details, see [[1.7-cost-ledger|Cost Ledger]].
  * **Artificial Lab Notebook** : A multi-fidelity serializer (HIGH/MID/LOW) that provides data to the "Command Deck" (Dashboard). For details, see [[1.8-artificial-lab-notebook|Artificial Lab Notebook]].

## Output and Telemetry

Simulation results are exported to the `telemetry_buffer/` directory:

  1. **`simulation_history.json`** : A high-fidelity record of every agent axis (Infection, Presentation, Compliance) and zone state per epoch [`orchestrator_record.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_record.py)
  2. **`artificial_lab_notebook.json`** : A flat, biosurveillance-ready log of all diagnostic samples [`orchestrator_record.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_record.py)

For details on data formats and schema validation, see [[1.9-simulation-output-and-telemetry|Simulation Output and Telemetry]].

---

**Navigation:** [[1.1-infection-dynamics-bridge|Infection Dynamics Bridge]] →
