# Protocols and SOPs

**File:** `data/config/protocols.json`

Standing Operating Procedures (SOPs) define the reactive interventions available to the simulation's protocol engine. Each protocol maps a LOW_FIDELITY stoplight trigger condition from a specific instrument class to physics/behavior modifiers and resource costs.

## Protocol Schema

```json
{
  "protocol_id": "SOP-001",
  "name": "Enhanced Ventilation",
  "description": "Upgrade HVAC filtration when airborne anomaly is detected.",
  "trigger": {
    "instrument_class": "continuous_air_sampler",
    "stoplight_level": "AMBER",
    "min_zones_affected": 1
  },
  "modifiers": {
    "hvac_filter_efficiency_override": 0.80,
    "hvac_filter_type_label": "MERV-16"
  },
  "costs_per_epoch": {
    "financial_usd": 150.00,
    "materials": {"hvac_filters": 0},
    "labor_person_hours": 1.0
  },
  "activation_costs": {
    "financial_usd": 500.00,
    "materials": {"hvac_filters": 2},
    "labor_person_hours": 4.0
  },
  "category": "intervention"
}
```

## Field Reference

### Identity

| Field | Type | Description |
|-------|------|-------------|
| `protocol_id` | `str` | Unique ID (`"SOP-001"` through `"SOP-010"`) |
| `name` | `str` | Human-readable name |
| `description` | `str` | Detailed description |
| `category` | `str` | `"intervention"` or `"surveillance"` |

### Trigger Conditions

| Field | Type | Description |
|-------|------|-------------|
| `instrument_class` | `str` | Which instrument drives this SOP |
| `stoplight_level` | `str` | Minimum level: `"GREEN"`, `"AMBER"`, or `"RED"` |
| `min_zones_affected` | `int` | Minimum zones at threshold (environmental instruments) |
| `min_agents_affected` | `int` | Minimum agents at threshold (clinical instruments) |

### Instrument Classes

| Class | Type | Keyed By |
|-------|------|----------|
| `continuous_air_sampler` | Environmental | Zone |
| `targeted_surface_swab` | Environmental | Zone |
| `wastewater_sequencing_grid` | Environmental | Zone |
| `clinical_rdt` | Clinical | Agent ID |
| `clinical_qpcr` | Clinical | Agent ID |
| `clinical_microbiology` | Clinical | Agent ID |

### Physics/Behavior Modifiers

| Modifier | Type | Range | Description |
|----------|------|-------|-------------|
| `hvac_filter_efficiency_override` | `float` | [0, 1] | Override HVAC filter η |
| `surface_decontamination_factor` | `float` | [0, 1] | Fraction of surface mass removed |
| `surface_decay_rate_override` | `float` | [0, 1] | Override surface decay rate |
| `ppe_transmission_reduction` | `float` | [0, 1] | PPE effectiveness |
| `direct_contact_scalar` | `float` | [0, 1] | Scale direct contact pathway |
| `droplet_scalar` | `float` | [0, 1] | Scale droplet generation |
| `hvac_airborne_scalar` | `float` | [0, 1] | Scale HVAC transport |
| `fomite_scalar` | `float` | [0, 1] | Scale fomite pickup |
| `close_zones` | `list[str]` | — | Zones to close (must exist in spatial_layout) |
| `restrict_dining` | `bool` | — | Restrict dining access |
| `quarantine_symptomatic` | `bool` | — | Force symptomatic isolation |

### Cost Structure

Two cost types per protocol:

**Activation Costs** (one-time, on protocol activation):
```json
{
  "financial_usd": 500.00,
  "materials": {"hvac_filters": 2},
  "labor_person_hours": 4.0
}
```

**Per-Epoch Costs** (recurring while protocol is active):
```json
{
  "financial_usd": 150.00,
  "materials": {"hvac_filters": 0},
  "labor_person_hours": 1.0
}
```

## Pre-Built SOPs

| SOP | Name | Trigger | Category |
|-----|------|---------|----------|
| SOP-001 | Enhanced Ventilation | Air sniffer AMBER, 1 zone | Intervention |
| SOP-002 | HEPA Lockdown Ventilation | Air sniffer RED, 1 zone | Intervention |
| SOP-003 | Surface Decontamination Protocol | Surface swab AMBER, 1 zone | Intervention |
| SOP-004 | Targeted PCR Screening | Clinical RDT RED, 1 agent | Surveillance |
| SOP-005 | Mass Quarantine | Clinical qPCR RED, 3+ agents | Intervention |
| SOP-006 | Wastewater Alert Response | Wastewater seq AMBER, 1 zone | Surveillance |
| SOP-007 | PPE Distribution | Multiple clinical RED | Intervention |

## Drafting Custom SOPs

When adding new protocols:

1. Choose an `instrument_class` and `stoplight_level` trigger
2. Define physics/behavior modifiers (all scalars in [0, 1] — Law 3)
3. Specify activation and per-epoch costs
4. Ensure any `close_zones` references exist in `spatial_layout.json` (Law 4)
5. Run `python tools/sanity_checker.py` to validate
6. The protocol engine will automatically evaluate the new SOP each epoch

## Key Architectural Rules

- **Law 1**: No hardcoded epoch schedules — protocols activate dynamically
- **Law 3**: All modifier scalars must be in [0, 1]
- **Law 4**: `close_zones` targets must exist in spatial layout
- Material references in `costs_per_epoch` and `activation_costs` must exist in `resource_costs.json` material inventory

---

_Parent: [[Configuration Reference]]_
