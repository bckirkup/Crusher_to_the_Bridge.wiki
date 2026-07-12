# Glossary

> **[[Home]]** › Glossary

---

This glossary defines the technical terminology, domain-specific jargon, and architectural patterns used within the **Crusher-to-the-Bridge** digital twin. It serves as a reference for onboarding engineers to bridge the gap between biological concepts and their software implementations.

## Simulation Terminology

Term| Definition| Code Entity / Implementation  
---|---|---  
**Epoch**|  The fundamental unit of time in the simulation. By default, 1 epoch represents a specific shift in the agent schedule (e.g., 24 epochs for a full day).| `num_epochs` in `config.yaml` [`crusher_labs/config.yaml`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/config.yaml); loop in `ShipSimulation.run()` [`orchestrator.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator.py)  
**Stoplight**|  A simplified, three-tier status signal (**GREEN** , **AMBER** , **RED**) derived from complex diagnostic data (Ct, RDT, Anomaly scores). Used to trigger protocols.| `crusher_labs/stoplight.py` [`crusher_labs/stoplight.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/stoplight.py); `ProtocolTrigger` [`tools/sanity_checker.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tools/sanity_checker.py)  
**SIR / SEIQR**|  Epidemiological compartmental models tracking agent states: Susceptible, Exposed, Infected, Quarantined, Recovered.| `InfectionStatus` enum [`engines/infection_dynamics_bridge.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/engines/infection_dynamics_bridge.py); `agent_axes.py` [`telemetry_buffer/agent_axes.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/telemetry_buffer/agent_axes.py)  
**OIS**| **Operational Impact Score**. A weighted metric tracking the "cost" of an outbreak on vessel readiness or commercial viability, beyond just financial USD.| `operational_impact_cumulative` in `cost_accounting` [`orchestrator_record.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_record.py); [`OPERATORS_MANUAL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/OPERATORS_MANUAL.md?plain=1)  
**Ground Truth**|  The "perfect" state of the simulation (who is actually infected), which is hidden from the Observation Engine but used for validation and scoring.| `multi_pathogen_summary` in `record_epoch` [`orchestrator_record.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_record.py); `SimulationState` [`orchestrator_types.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_types.py)  
  

  * `orchestrator.py:51-54`
  * `crusher_labs/config.yaml:8-11`
  * `engines/infection_dynamics_bridge.py:75-83`
  * `orchestrator_record.py:134-163`
  * `OPERATORS_MANUAL.md:43-45`

## Engine Names & Sibling Repositories

The system is a "bridging package" that adapts logic from several domain-specific frameworks:

  * **Korkin (Korkin Lab ABM):** The core agent-based model providing SIR transitions and dose-response math. Adapted in `engines/infection_dynamics_bridge.py` [`engines/infection_dynamics_bridge.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/engines/infection_dynamics_bridge.py)
  * **CONTAM / py-contam:** A multi-zone mass-balance airflow model used to simulate how pathogens move through HVAC ducts. Adapted in `engines/py_contam_bridge.py` [`orchestrator_record.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_record.py)
  * **GRUMB:** A maritime metagenomic pipeline providing microbiome taxonomy and CLR-space anomaly detection logic. [`crusher_labs/config.yaml`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/config.yaml)
  * **EMOD:** An epidemiological modeling framework. Its clinical progression logic (incubation, shedding phases) is implemented in the `emod_progression` config block. [`crusher_labs/config.yaml`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/config.yaml)
  * **FRED:** A framework for agent scheduling and behavioral compliance. Used for quarantine refusal and compliance delays. [`crusher_labs/config.yaml`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/config.yaml)

  * `engines/infection_dynamics_bridge.py:1-25`
  * `crusher_labs/config.yaml:136-162`
  * `README.md:1-9`

## Diagnostic & Modality Terms

  * **Ct (Cycle Threshold):** The number of cycles required for a PCR signal to exceed the background. Lower Ct indicates higher viral load. [`crusher_labs/observation_core.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/observation_core.py)
  * **CLR (Centered Log-Ratio):** A transformation used in metagenomics (GRUMB) to handle compositional data, allowing the detection of microbiome "shifts". [`crusher_labs/config.yaml`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/config.yaml)
  * **TAT (Turnaround Time):** The delay (in epochs) between a sample being collected and the result becoming available. [`crusher_labs/lab_notebook.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/lab_notebook.py); [`README.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/README.md?plain=1)
  * **Fidelity Tiers:** The three levels of data logging: 
    * **HIGH:** Raw instrument telemetry (amplification curves, culture plates).
    * **MID:** Clinical reports (Detected/Not Detected, Ct values, QC flags).
    * **LOW:** Strategic stoplights (Green/Amber/Red).
    * _Source:_ `crusher_labs/lab_notebook.py` [`crusher_labs/lab_notebook.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/lab_notebook.py)

  * `crusher_labs/observation_core.py:38-43`
  * `crusher_labs/lab_notebook.py:5-26`
  * `README.md:71-88`

## Architectural Patterns

### Telemetry Seam

The "Telemetry Seam" refers to the strict decoupling between the simulation state and the recording of that state. The `orchestrator_record.py` module acts as this seam, ensuring that internal engine variables are mapped to the public `simulation_history.json` schema. _Source:_ `orchestrator_record.py` [`orchestrator_record.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_record.py); `tests/test_telemetry_seams.py`

### Modifier Injection

Instead of hardcoding the effects of an SOP, the `ProtocolEngine` injects **physics modifiers** (HVAC efficiency, PPE scalars, zone closures) into the next epoch. _Source:_ `crusher_labs/protocol_engine.py` [`OPERATORS_MANUAL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/OPERATORS_MANUAL.md?plain=1)

### Natural Language to Code Entity Mapping

The following diagram bridges the conceptual "Natural Language" domain used by operators with the specific "Code Entities" used by engineers.

**System Concept to Code Mapping**

```mermaid
graph TD
    subgraph "Natural Language Space"
        A["SOP / Protocol"]
        B["Sick Call"]
        C["Air Sampling"]
        D["Vessel Layout"]
    end

    subgraph "Code Entity Space"
        A1["StandingProtocol (dataclass)"]
        B1["ClinicalRapidDiagnostic (class)"]
        C1["ContinuousAirSniffer (class)"]
        D1["SpatialLayout (schema)"]
        
        A2["protocol_engine.py"]
        B2["observation_core.py"]
        C2["observation_core.py"]
        D2["sanity_checker.py"]
    end

    A --> A1
    A1 --> A2
    B --> B1
    B1 --> B2
    C --> C1
    C1 --> C2
    D --> D1
    D1 --> D2
```

Sources: [crusher_labs/observation_core.py:12-16](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/observation_core.py#L12-L16); [crusher_labs/observation_core.py:170-173](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/observation_core.py#L170-L173); [tools/sanity_checker.py:1-25](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tools/sanity_checker.py#L1-L25)

## Data Contract Terms

  * **spatial_layout:** A JSON definition of the ship's physical zones (ID, volume, type). [`crusher_labs/config.yaml`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/config.yaml); [`tools/sanity_checker.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tools/sanity_checker.py)
  * **air_flow_paths:** A JSON definition of HVAC connections, cross-zone air links, and adjacencies. [`crusher_labs/config.yaml`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/config.yaml); [`tools/sanity_checker.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tools/sanity_checker.py)
  * **shedding_curve:** A log10 copies/g array defining how much pathogen an agent emits over time. [`engines/infection_dynamics_bridge.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/engines/infection_dynamics_bridge.py)
  * **dose-response:** Mathematical models (`beta-Poisson` or `exponential`) that calculate infection probability. [`engines/transmission_core.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/engines/transmission_core.py); [`engines/infection_dynamics_bridge.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/engines/infection_dynamics_bridge.py)

**Data Flow: Configuration to Orchestration**

```mermaid
graph LR
    subgraph "Input Contracts"
        P["pathogen_profiles.json"]
        S["spatial_layout.json"]
        C["config.yaml"]
    end

    subgraph "Validation"
        SC["sanity_checker.py"]
    end

    subgraph "Runtime Objects"
        TX["TransmissionCore"]
        ENG["KorkinShipEngine"]
        OBS["ObservationEngine"]
    end

    P --> SC
    S --> SC
    C --> SC

    SC -- "Validates" --> TX
    SC -- "Validates" --> ENG
    SC -- "Validates" --> OBS

    TX -- "Reads" --> P
    ENG -- "Reads" --> S
    OBS -- "Reads" --> C
```

Sources: [tools/sanity_checker.py:34-36](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tools/sanity_checker.py#L34-L36); [orchestrator_init.py:1-102](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_init.py#L1-L102); [engines/transmission_core.py:159-187](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/engines/transmission_core.py#L159-L187)

  * `crusher_labs/config.yaml:124-126`
  * `engines/infection_dynamics_bridge.py:38-53`
  * `engines/transmission_core.py:1-35`
  * `tools/sanity_checker.py:1-53`
  * `orchestrator_record.py:1-130`
  * `crusher_labs/observation_core.py:1-20`
  * `OPERATORS_MANUAL.md:71-110`

---

**Navigation:** ← [[7.2-stackelberg-decision-engine|Stackelberg Decision Engine]]
