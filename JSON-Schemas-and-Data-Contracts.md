# JSON Schemas and Data Contracts

**Directory:** `schemas/`

All JSON configuration and output files in Crusher-to-the-Bridge are validated against formal JSON Schema definitions (draft 2020-12). This ensures data integrity across the simulation pipeline.

## Available Schemas

| Schema File | Validates | Target Files |
|-------------|-----------|-------------|
| `spatial_layout.schema.json` | Vessel zone definitions | `data/platforms/*/spatial_layout.json` |
| `air_flow_paths.schema.json` | HVAC and airflow networks | `data/platforms/*/air_flow_paths.json` |
| `pathogen_profiles.schema.json` | Pathogen profile definitions | `data/pathogens/*.json` |
| `protocols.schema.json` | Standing operating procedures | `data/config/protocols.json` |
| `resource_costs.schema.json` | Budget and material inventory | `data/config/resource_costs.json` |
| `logging_profile.schema.json` | Fidelity tier configuration | `data/config/logging_profile.json` |
| `simulation_history.schema.json` | Per-epoch simulation state | `telemetry_buffer/simulation_history.json` |
| `lab_notebook.schema.json` | Lab notebook records | `telemetry_buffer/artificial_lab_notebook.json` |
| `protocol_playbook_schema.json` | Protocol playbook definitions | Protocol playbook files |

## Validation Workflow

### Using check-jsonschema

```bash
# Validate a specific file against its schema
check-jsonschema --schemafile schemas/spatial_layout.schema.json \
    data/platforms/destroyer_baseline/spatial_layout.json

# Validate pathogen profiles
check-jsonschema --schemafile schemas/pathogen_profiles.schema.json \
    data/pathogens/active_profiles.json
```

### Using the Sanity Checker

The `tools/sanity_checker.py` tool performs Pydantic-based structural validation that goes beyond JSON Schema:

```bash
python tools/sanity_checker.py --from-config
```

See [[Sanity Checker and Validation Tools]] for details.

## Key Data Contracts

### Simulation History Contract

Each epoch in `simulation_history.json` contains:

```
epoch                               — int: epoch number
trigger_status                      — str: BASELINE | SUSPECTED | CONFIRMED
agents[]                            — array of agent states
  agent_id, role, infection_status, illness_status, current_location,
  symptom_status, shedding_rate, day_post_infection
spaces{}                            — dict of zone states
  zone_name → {pathogen_mass, pathogen_mass_by_id, concentration_per_m3, volume_m3}
summary{}                           — aggregate counts
  susceptible, infected, isolated, recovered, immune, symptomatic, ...
multi_pathogen{}                    — per-pathogen stats
  pathogen_id → {infected, symptomatic, recovered, co_infected_count}
contact_tracing{}                   — four-pathway trace matrix
  shared_room, droplet, hvac_downstream, fomite_trailing, transmission_events
reactive_protocols{}                — SOP state
  active_protocols[], merged_modifiers{}, stoplights{}
cost_accounting{}                   — financial summary
  total_financial_usd, total_labor_hours, ...
observation_engine{}                — per-instrument results
  air_sniffer, surface_swab, wastewater_sequencing,
  clinical_rdt, clinical_qpcr, clinical_microbiology
```

### Lab Notebook Record Contract

Each record in `artificial_lab_notebook.json`:

```
sample_id                           — str: unique sample identifier
timestamp_epoch                     — int: collection epoch
collection_point_type               — str: instrument class
collection_zone                     — str: zone or agent identifier
assay_type                          — str: specific assay name
fidelity_tier                       — str: HIGH_FIDELITY | MID_FIDELITY | LOW_FIDELITY
binary_result                       — str: DETECTED | NOT DETECTED (MID/HIGH only)
inferred_anomaly_score              — float: 0.0–1.0
qc_status                          — str: QC_PASS | QC_FAILURE
```

### Spatial Layout Contract

```
zones[]
  id: str                           — unique zone identifier
  type: str                         — Room | Dining | Free | Boarding
  traffic: str                      — low | medium | high
  volume_m3: float                  — zone volume (> 0)
  deck: str                         — deck identifier
  display: {x: float, y: float}    — visualization coordinates
```

### Air Flow Paths Contract

```
hvac_zones[]
  id: str, rooms: list[str], ach: float
cross_zone_links[]
  from: str, to: str, flow_rate_m3h: float, is_hvac_ducted: bool, path: str
adjacency[]
  from: str, to: str, type: str
```

## Referential Integrity Rules (Law 4)

Cross-references that must resolve:
- Every room in `air_flow_paths.json` → must exist in `spatial_layout.json`
- Every `close_zones` target in `protocols.json` → must exist in `spatial_layout.json`
- Every `transmission_routes` entry → must be a valid route name
- Every material in `per_test_costs` → must exist in `material_inventory`

## Schema Draft

All schemas use JSON Schema **draft 2020-12** (`$schema: "https://json-schema.org/draft/2020-12/schema"`).
