# JSON Schemas and Data Contracts

> **[[Home]]** › JSON Schemas and Data Contracts

---

The Crusher-to-the-Bridge platform utilizes **JSON Schema (Draft 2020-12)** to define and enforce strict data contracts across all simulation domains. These schemas ensure that configuration files for vessel platforms, pathogens, and reactive protocols are structurally sound before the simulation begins. Validation is integrated into the development workflow through automated tests and specialized tools that verify both structural conformity and referential integrity.

## Schema Directory Overview

The `schemas/` directory contains the formal definitions for every major data structure in the repository [`.agents/skills/testing-data-contracts/SKILL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/.agents/skills/testing-data-contracts/SKILL.md?plain=1) These contracts are used by the orchestrator to initialize simulation state and by external tools to generate valid simulation inputs.

### Configuration Schemas

Schema File| Target Data Contract| Description  
---|---|---  
`spatial_layout.schema.json`| `data/platforms/*/spatial_layout.json`| Defines the zone/room node graph, volumes, and display coordinates [`.agents/skills/testing-data-contracts/SKILL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/.agents/skills/testing-data-contracts/SKILL.md?plain=1)  
`air_flow_paths.schema.json`| `data/platforms/*/air_flow_paths.json`| Defines HVAC zones, cross-zone links, and adjacency for CONTAM-style transport [`schemas/air_flow_paths.schema.json`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/schemas/air_flow_paths.schema.json)  
`pathogen_profiles.schema.json`| `data/pathogens/*.json`| Multi-pathogen definitions including shedding curves and dose-response models [`schemas/pathogen_profiles.schema.json`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/schemas/pathogen_profiles.schema.json)  
`protocols.schema.json`| `data/config/protocols.json`| Stoplight-triggered SOPs, triggers, and physics modifiers [`schemas/protocols.schema.json`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/schemas/protocols.schema.json)  
`resource_costs.schema.json`| `data/config/resource_costs.json`| Budget, material inventory, and per-test cost definitions [`schemas/resource_costs.schema.json`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/schemas/resource_costs.schema.json)  
`logging_profile.schema.json`| `data/config/logging_profile.json`| Configuration for multi-fidelity diagnostic logging [`schemas/logging_profile.schema.json`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/schemas/logging_profile.schema.json)  
  
### Output and Telemetry Schemas

Schema File| Target Data Contract| Description  
---|---|---  
`simulation_history.schema.json`| `telemetry_buffer/simulation_history.json`| The full per-epoch state capture for dashboard visualization [`.agents/skills/testing-data-contracts/SKILL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/.agents/skills/testing-data-contracts/SKILL.md?plain=1)  
`lab_notebook.schema.json`| `telemetry_buffer/artificial_lab_notebook.json`| Three-tier fidelity diagnostic records for biosurveillance ingestion [`schemas/lab_notebook.schema.json`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/schemas/lab_notebook.schema.json)  
  

* * *

## Data Contract Relationships

The following diagram illustrates how natural language simulation concepts map to specific JSON entities and how these entities reference one another to form a coherent simulation environment.

### Entity Relationship and Reference Map

* * *

## Validation Workflow

Validation is a multi-stage process that ensures the simulation never runs with "illegal" or physically impossible configurations.

### 1\. Structural Validation (`check-jsonschema`)

The first line of defense is standard JSON Schema validation. Developers use the `check-jsonschema` CLI tool to verify that files match the schema definitions [`.agents/skills/schema-validation/SKILL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/.agents/skills/schema-validation/SKILL.md?plain=1)

This tool is used to validate all config files, platforms in a loop, and simulation output files [`.agents/skills/schema-validation/SKILL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/.agents/skills/schema-validation/SKILL.md?plain=1)

### 2\. Physical Law and Referential Integrity

Structural validation alone cannot catch logical errors, such as an HVAC link referencing a room that doesn't exist. The `tools/sanity_checker.py` utility uses Pydantic models to enforce:

  * **Scalar Bounds** : Probabilities must be in `[0.0, 1.0]`, and volumes must be positive [`.agents/skills/testing-data-contracts/SKILL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/.agents/skills/testing-data-contracts/SKILL.md?plain=1)
  * **Referential Integrity** : All room IDs in `air_flow_paths.json` must exist in `spatial_layout.json` [`.agents/skills/testing-data-contracts/SKILL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/.agents/skills/testing-data-contracts/SKILL.md?plain=1)
  * **Dose-Response Validity** : Model parameters (e.g., $\alpha + \beta > 0$ for beta-Poisson) are checked for mathematical validity [`.agents/skills/testing-data-contracts/SKILL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/.agents/skills/testing-data-contracts/SKILL.md?plain=1)

### 3\. Automated Testing

The `tests/test_data_contracts.py` and `tests/test_sanity_checker.py` suites programmatically execute these checks across all platform and configuration directories [`.agents/skills/testing-data-contracts/SKILL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/.agents/skills/testing-data-contracts/SKILL.md?plain=1)

### Validation Pipeline Diagram

* * *

## Specialized Tools

For detailed information on the validation tools and the pipeline for generating spatial data, see the following child pages:

  * **[[3.1-sanity-checker-and-validation-tools|Sanity Checker and Validation Tools]]** : Deep dive into `tools/sanity_checker.py`, Pydantic-based bound checking, and cross-file referential integrity logic.
  * **[[3.2-deck-asset-pipeline|Deck Asset Pipeline]]** : Documentation for the offline asset generation pipeline, including GeoJSON feature generation and platform tiers.

---

**Navigation:** ← [[2.6-adding-new-platforms-and-pathogens|Adding New Platforms and Pathogens]] | [[3.1-sanity-checker-and-validation-tools|Sanity Checker and Validation Tools]] →
