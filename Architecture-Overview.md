# Architecture Overview

Crusher-to-the-Bridge uses an **epoch-driven orchestration loop** that wires together five independent simulation domains into a unified digital twin. The orchestrator is intentionally thin — all domain logic lives in dedicated modules.

## Orchestrator Module Structure

| Module | Responsibility |
|--------|---------------|
| `orchestrator.py` | Main entry point: CLI parsing, init, epoch loop, finalization |
| `orchestrator_types.py` | Shared dataclasses (`SimulationState`, `ObservationEngine`, `ProtocolContext`), constants |
| `orchestrator_init.py` | Spatial layout loading, engine construction, pathogen profiles, observation/protocol setup |
| `orchestrator_epoch.py` | Per-epoch step functions (infection, transmission, observation, protocols, cost) |
| `orchestrator_record.py` | History recording and JSON serialization to `telemetry_buffer/` |
| `orchestrator_display.py` | Terminal output helpers for progress and debug display |

## Epoch Loop

Each simulation epoch executes the following pipeline in order:

```
1. VSP Isolation Sync     — enforce Vessel Sanitation Program 3% threshold
2. FRED Compliance         — stochastic quarantine compliance/refusal
3. Mid-Cruise Introductions — delayed pathogen introductions per profile
4. Infection Progression   — SIR state transitions, dose-response, shedding
5. Transmission Core       — four-pathway dose delivery (direct, droplet, HVAC, fomite)
6. CONTAM Transport        — HVAC mass-balance aerosol drift between zones
7. Surface Decontamination — protocol-driven surface decay
8. Microflora Shifts       — pathogen-induced commensal signature changes
9. Wearable Monitoring     — physiological signal generation + anomaly detection
10. Observation Sampling   — six instrument classes sample ground truth
11. Stoplight Computation  — derive GREEN/AMBER/RED from instrument results
12. Protocol Evaluation    — activate/deactivate SOPs based on stoplights
13. Zone Closures          — apply confinement modifiers from active SOPs
14. Cost Accounting        — debit financial/material/labor for active SOPs
15. Record Epoch           — serialize full state to simulation_history
```

## Data Flow Diagram

```
                    ┌─────────────────────────────────────┐
                    │         orchestrator.py              │
                    │   (main loop: for epoch in epochs)   │
                    └──────────┬──────────────────────────┘
                               │
            ┌──────────────────┼──────────────────────┐
            │                  │                      │
            ▼                  ▼                      ▼
   ┌────────────────┐  ┌──────────────┐   ┌──────────────────┐
   │ infection_      │  │ transmission │   │ py_contam_       │
   │ dynamics_bridge │  │ _core        │   │ bridge           │
   │                 │  │              │   │                  │
   │ Agent states    │  │ 4 pathways:  │   │ CONTAM mass-     │
   │ Dose-response   │  │ 1. Direct    │   │ balance equation │
   │ FRED compliance │  │ 2. Droplet   │   │ dM/dt = ΣQ·C·   │
   │ SIR transitions │  │ 3. HVAC air  │   │ (1-η) - λ·M     │
   └────────────────┘  │ 4. Fomite    │   └──────────────────┘
                       └──────────────┘
                               │
            ┌──────────────────┼──────────────────────┐
            │                  │                      │
            ▼                  ▼                      ▼
   ┌────────────────┐  ┌──────────────┐   ┌──────────────────┐
   │ observation_    │  │ protocol_    │   │ cost_ledger      │
   │ core            │  │ engine       │   │                  │
   │                 │  │              │   │ Budget tracking   │
   │ 6 instruments   │  │ Stoplight →  │   │ Material depletion│
   │ + QC pipeline   │  │ SOP triggers │   │ Labor accounting  │
   └────────────────┘  └──────────────┘   └──────────────────┘
            │                                         │
            ▼                                         ▼
   ┌──────────────────────────────────────────────────────┐
   │              lab_notebook                             │
   │  HIGH: raw curves, Dirichlet params, culture plates   │
   │  MID:  DETECTED/NOT DETECTED, Ct, QC flags            │
   │  LOW:  GREEN / AMBER / RED stoplight only             │
   └──────────────────────────────────────────────────────┘
```

## Feedback Loop

The **Reactive Protocol Engine** closes the feedback loop between diagnostics and interventions:

1. Instruments produce LOW_FIDELITY stoplights each epoch
2. Protocol engine evaluates trigger conditions against stoplights
3. Active SOPs inject physics modifiers (HVAC efficiency, PPE scalars, zone closures)
4. Transmission core reads modified scalars on the next epoch
5. Cost ledger debits financial/material/labor for each active SOP

The **Microflora Disruption** pathway runs in parallel:

1. Infected agents with `microflora_disruption.causes_disruption == true` shed altered microbial signatures
2. GRUMB CLR-space arrays shift in affected rooms and downstream graywater zones
3. Wastewater sequencing instrument detects kingdom-level anomalies
4. This triggers AMBER/RED independently of direct pathogen detection

## Key Types

| Type | Module | Purpose |
|------|--------|---------|
| `SimulationState` | `orchestrator_types.py` | Mutable state carried across epochs (trigger status, isolated IDs, history) |
| `ObservationEngine` | `orchestrator_types.py` | Bundle of all six diagnostic instruments + lab notebook |
| `ProtocolContext` | `orchestrator_types.py` | Protocol engine + cost ledger + resource config |
| `KorkinAgent` | `infection_dynamics_bridge.py` | Agent dataclass with SIR state, shedding, location |
| `TransmissionCore` | `transmission_core.py` | Four-pathway transmission engine |
| `ContamTransportEngine` | `py_contam_bridge.py` | HVAC mass-balance transport |

## Six Strict Configuration Laws

These are inviolable architectural constraints:

1. **No Hardcoded Epoch Schedules** — All interventions trigger dynamically via stoplight signals
2. **No Hardcoded Zone or Pathogen Names** — Read from JSON at runtime
3. **Scalar Bounds Are Physical Laws** — Probabilities in [0,1], volumes non-negative
4. **Referential Integrity Is Mandatory** — All cross-references must resolve
5. **Native Python Noise Models Only** — No external bioinformatics CLI tools
6. **Sibling Repos Are Read-Only** — Never modify infection-dynamics, py-contam, GRUMB, EMOD-Generic, or FRED

## Child Pages

- [[Infection Dynamics Bridge]]
- [[Four-Pathway Transmission Core]]
- [[CONTAM HVAC Transport Bridge]]
- [[Wearable Physiological Monitoring]]
- [[Observation Engine and Instruments]]
- [[Reactive Protocol Engine]]
- [[Cost Ledger]]
- [[Artificial Lab Notebook]]
