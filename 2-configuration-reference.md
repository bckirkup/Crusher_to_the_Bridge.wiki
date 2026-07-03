# Configuration Reference

> **[[Home]]** › Configuration Reference

---

The Crusher-to-the-Bridge platform is a data-driven simulation orchestrated by a master configuration file and a suite of interconnected JSON data contracts. This system enforces a decoupled architecture where scientific models (Korkin ABM, CONTAM HVAC, GRUMB Microbiome) are parameterized via external files rather than hardcoded logic [`OPERATORS_MANUAL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/OPERATORS_MANUAL.md?plain=1)

## Master Configuration Overview

The simulation is governed by `crusher_labs/config.yaml`. This file serves as the primary entry point for defining the scope of a simulation run, including the number of epochs, the vessel platform to be used, and the active diagnostic modalities [`crusher_labs/config.yaml`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/config.yaml)

### Configuration Architecture

The diagram below illustrates how the master configuration file aggregates various data contracts to initialize the simulation engines.

**Master Configuration Data Flow**

## Core Configuration Components

The configuration system is divided into several specialized domains, each detailed in its own child page:

### [[2.1-master-configuration-config.yaml|Master Configuration (config.yaml)]])

Covers global simulation settings, the `ship_graph` (population and agent class taxonomy), HVAC parameters, EMOD clinical progression phases, and FRED behavioral compliance settings [`crusher_labs/config.yaml`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/config.yaml) It also manages diagnostic modality parameters and multi-pathogen introduction schedules [`crusher_labs/config.yaml`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/config.yaml) For details, see [[2.1-master-configuration-config.yaml|Master Configuration (config.yaml)]]).

### [[2.2-vessel-platforms|Vessel Platforms]]

The repository includes six pre-built vessel platforms ranging from the `destroyer_baseline` (11 zones) to the `mega_cruise_5000` (67 zones) [`OPERATORS_MANUAL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/OPERATORS_MANUAL.md?plain=1) Each platform is defined by a `spatial_layout.json` (physical zones, volumes, and traffic) and `air_flow_paths.json` (HVAC zones and cross-zone links) [`crusher_labs/config.yaml`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/config.yaml) For details, see [[2.2-vessel-platforms|Vessel Platforms]].

### [[2.3-pathogen-profiles|Pathogen Profiles]]

Defines the biological parameters for outbreaks, including dose-response models (beta-Poisson or exponential), shedding curves, and transmission routes [`README.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/README.md?plain=1) These profiles are stored under `data/pathogens/` and support multi-pathogen concurrent simulation [`crusher_labs/config.yaml`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/config.yaml) For details, see [[2.3-pathogen-profiles|Pathogen Profiles]].

### [[2.4-protocols-and-sops|Protocols and SOPs]]

Documents the reactive intervention system defined in `data/config/protocols.json` [`OPERATORS_MANUAL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/OPERATORS_MANUAL.md?plain=1) Protocols (SOP-001 through SOP-016) are triggered by instrument "stoplight" signals and inject physics modifiers (e.g., HVAC efficiency, PPE scalars) into the simulation [`README.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/README.md?plain=1) For details, see [[2.4-protocols-and-sops|Protocols and SOPs]].

### [[2.5-microbiome-profiles|Microbiome Profiles]]

Covers the integration of GRUMB microbiome data under `data/microbiome_profiles/` [`README.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/README.md?plain=1) This allows for "dual-signal" detection where infections are identified via shifts in background microflora (e.g., coastal vs. open ocean baselines) [`crusher_labs/config.yaml`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/config.yaml) For details, see [[2.5-microbiome-profiles|Microbiome Profiles]].

### [[2.6-adding-new-platforms-and-pathogens|Adding New Platforms and Pathogens]]

A guide for extending the simulation with custom ship designs or new infectious agents while maintaining referential integrity. This involves creating valid JSON contracts and updating the master `config.yaml` [`README.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/README.md?plain=1) For details, see [[2.6-adding-new-platforms-and-pathogens|Adding New Platforms and Pathogens]].

## Strict Configuration Laws

The simulation architecture is governed by six **inviolable laws** enforced by the [[3.1-sanity-checker-and-validation-tools|Sanity Checker]] and the test suite [`README.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/README.md?plain=1):

  1. **No Hardcoded Epoch Schedules** : All interventions must trigger dynamically via stoplights [`OPERATORS_MANUAL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/OPERATORS_MANUAL.md?plain=1)
  2. **No Hardcoded Names** : Zone and pathogen names must be read from JSON at runtime [`README.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/README.md?plain=1)
  3. **Scalar Bounds as Physical Laws** : Probabilities and efficiencies must reside in `[0.0, 1.0]` (e.g., HVAC filter efficiency) [`crusher_labs/config.yaml`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/config.yaml)
  4. **Referential Integrity** : All cross-references (e.g., rooms in airflow paths must exist in spatial layout) must resolve [`OPERATORS_MANUAL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/OPERATORS_MANUAL.md?plain=1)
  5. **Native Python Noise Models** : No external bioinformatics CLI tools; all noise is generated via native modules [`README.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/README.md?plain=1)
  6. **Sibling Repos Read-Only** : Upstream repos (Korkin, CONTAM, GRUMB) are treated as immutable dependencies [`README.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/README.md?plain=1)

**Configuration Law Enforcement**

---

**Navigation:** ← [[1.9-simulation-output-and-telemetry|Simulation Output and Telemetry]] | [[2.1-master-configuration-config.yaml|Master Configuration (config.yaml)]] →
