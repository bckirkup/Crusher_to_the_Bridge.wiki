# Crusher-to-the-Bridge Wiki

**Biodefense digital twin for multi-pathogen maritime outbreak simulation**

Crusher-to-the-Bridge is a bridging middleware package that orchestrates five independent simulation domains—agent-based infection dynamics, six-pathway transmission, CONTAM-style HVAC transport, wearable physiological monitoring, and a six-instrument observation engine—into a unified, epoch-driven feedback loop. Interventions are triggered dynamically by diagnostic stoplights rather than hardcoded schedules.

| | |
|---|---|
| **Repository** | [bckirkup/Crusher_to_the_Bridge](https://github.com/bckirkup/Crusher_to_the_Bridge) |
| **License** | MIT |
| **Entry point** | `orchestrator.py` · `crusher_labs/config.yaml` |

---

## Quick start

1. Read the [[1-architecture-overview|Architecture Overview]] for the orchestration loop and domain map.
2. Configure a run via [[2-configuration-reference|Configuration Reference]] and [[2.1-master-configuration-config.yaml|config.yaml]].
3. Validate contracts with the [[3.1-sanity-checker-and-validation-tools|Sanity Checker]] before launching.
4. Explore results in the [[4-streamlit-dashboard|Streamlit Dashboard]] or `telemetry_buffer/` exports.

---

## System at a glance

```mermaid
flowchart TB
    subgraph Epoch["Each simulation epoch"]
        A[Agent Mobility & Biology<br/>Korkin ABM + EMOD + FRED]
        B[Environmental Transport<br/>Transmission Core + CONTAM HVAC]
        C[Observation & Sampling<br/>6 diagnostic instruments]
        D[Reactive Protocols<br/>Stoplight → SOP activation]
        E[Cost Accounting<br/>USD · materials · labor · OIS]
    end
    A --> B --> C --> D --> E
    E -.->|modifiers| A
    E -.->|modifiers| B
    C --> NB[Artificial Lab Notebook]
    NB --> DASH[Command Deck Dashboard]
```

---

## Documentation map

### 1 · Architecture

The core simulation stack—how domains connect and how the operational feedback loop works.

| Topic | Page |
|---|---|
| Orchestration loop & domain bridge | [Architecture Overview](1-architecture-overview) |
| Korkin ABM · EMOD · FRED | [Infection Dynamics Bridge](1.1-infection-dynamics-bridge) |
| Six-pathway dose delivery | [Four-Pathway Transmission Core](1.2-four-pathway-transmission-core) |
| CONTAM HVAC mass-balance | [CONTAM HVAC Transport Bridge](1.3-contam-hvac-transport-bridge) |
| Wearable anomaly scoring | [Wearable Physiological Monitoring](1.4-wearable-physiological-monitoring) |
| Six diagnostic instruments | [Observation Engine](1.5-observation-engine-and-instruments) |
| Assay physics (PCR, RDT, sequencing…) | [Diagnostic Modalities](1.5.1-diagnostic-modalities) |
| Stoplight-triggered SOPs | [Reactive Protocol Engine](1.6-reactive-protocol-engine) |
| Financial & OIS accounting | [Cost Ledger](1.7-cost-ledger) |
| Multi-fidelity lab notebook | [Artificial Lab Notebook](1.8-artificial-lab-notebook) |
| `simulation_history.json` & telemetry | [Simulation Output & Telemetry](1.9-simulation-output-and-telemetry) |

### 2 · Configuration

Data contracts that parameterize every engine—no hardcoded science.

| Topic | Page |
|---|---|
| Master config overview | [Configuration Reference](2-configuration-reference) |
| `crusher_labs/config.yaml` | [Master Configuration](2.1-master-configuration-config.yaml) |
| Vessel platforms & spatial layouts | [Vessel Platforms](2.2-vessel-platforms) |
| Pathogen dose-response profiles | [Pathogen Profiles](2.3-pathogen-profiles) |
| SOP-001 … SOP-016 protocols | [Protocols and SOPs](2.4-protocols-and-sops) |
| GRUMB microbiome baselines | [Microbiome Profiles](2.5-microbiome-profiles) |
| Extending platforms & pathogens | [Adding New Platforms & Pathogens](2.6-adding-new-platforms-and-pathogens) |

### 3 · Schemas & validation

JSON contracts, referential integrity, and the deck asset pipeline.

| Topic | Page |
|---|---|
| Schema catalog | [JSON Schemas & Data Contracts](3-json-schemas-and-data-contracts) |
| `tools/sanity_checker.py` | [Sanity Checker](3.1-sanity-checker-and-validation-tools) |
| GeoJSON deck asset generation | [Deck Asset Pipeline](3.2-deck-asset-pipeline) |

### 4 · Dashboard

Streamlit command deck for spatial and fleet visualization.

| Topic | Page |
|---|---|
| Dashboard overview | [Streamlit Dashboard](4-streamlit-dashboard) |
| Spatial & fleet views | [Spatial & Fleet Visualization](4.1-spatial-and-fleet-visualization) |

### 5 · Testing

CI workflows, agent skills, and golden regression parity.

| Topic | Page |
|---|---|
| Test suite overview | [Test Suite](5-test-suite) |
| GitHub Actions & agent skills | [CI/CD & Agent Skills](5.1-cicd-and-agent-skills) |
| Golden regression & parity | [Golden Regression Tests](5.2-golden-regression-tests-and-parity) |

### 6 · Architecture laws & framework

Inviolable configuration laws, sibling repos, and the Picard framework.

| Topic | Page |
|---|---|
| Six strict configuration laws | [Strict Configuration Laws](6-strict-configuration-laws) |
| Korkin · CONTAM · GRUMB · EMOD · FRED | [Sibling Repositories](6.1-sibling-repositories) |
| `ShipSimulation` · `PicardRunSpec` | [Picard Framework](6.2-picard-framework) |

### 7 · Fleet simulation & decisions

Presidio fleet runs and the Stackelberg decision engine.

| Topic | Page |
|---|---|
| Presidio & decision runtime | [Fleet Simulation (Presidio)](7-fleet-simulation-presidio-and-decision-engine) |
| Social interaction & OIS weights | [Social Interaction & OIS Weights](7.1-social-interaction-and-ois-weights) |
| Stackelberg policy rounds | [Stackelberg Decision Engine](7.2-stackelberg-decision-engine) |

### Reference

| Topic | Page |
|---|---|
| Terminology & code-entity mapping | [Glossary](8-glossary) |

---

## Configuration laws (summary)

The platform enforces six inviolable laws—full detail on [[6-strict-configuration-laws|Strict Configuration Laws]]:

1. **No hardcoded epoch schedules** — interventions flow from diagnostic stoplights.
2. **Telemetry seams** — engines communicate only through defined JSON contracts.
3. **Scalar bounds as physical laws** — out-of-range values fail validation.
4. **Referential integrity mandatory** — cross-file IDs must resolve.
5. **Native Python noise models only** — no external RNG side channels.
6. **Sibling repositories are read-only** — bridges wrap, never fork.

---

*Use the sidebar for full navigation. Each page includes breadcrumbs and prev/parent/next links.*
