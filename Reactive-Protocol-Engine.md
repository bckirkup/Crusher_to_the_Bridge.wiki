# Reactive Protocol Engine

**Module:** `crusher_labs/protocol_engine.py`

The Reactive Protocol Engine evaluates standing protocols (SOPs) against LOW_FIDELITY stoplight indicators at the end of each epoch. When an instrument class trips a trigger condition, the engine autonomously activates the designated SOPs, injecting physics/behavior modifiers and debiting costs.

## The Feedback Loop

```
Instruments → LOW_FIDELITY stoplights → Protocol trigger evaluation
    → Active SOPs → Physics modifier injection → Next epoch
    → Cost ledger debits
```

This loop is **fully autonomous** — SOPs activate when trigger conditions are met and deactivate when conditions clear. There is **no manual epoch-by-epoch scheduling** (Law 1).

## Stoplight Computation

The `compute_stoplights()` function derives per-zone and per-agent stoplight levels from raw instrument results:

```python
stoplights = compute_stoplights(
    air_results,      # dict[zone, data] → stoplight_from_ct
    swab_results,     # dict[zone, data] → stoplight_from_ct
    ww_results,       # dict[zone, data] → stoplight_from_anomaly
    clin_rdt_results, # dict[agent_id, data] → stoplight_from_rdt
    clin_qpcr_results,# dict[agent_id, data] → stoplight_from_ct
    clin_microbio_results  # dict[agent_id, data] → stoplight_from_disruption
)
```

Returns a dict keyed by instrument class:
```python
{
    "continuous_air_sampler": {"Bridge": "GREEN", "MedBay": "RED", ...},
    "targeted_surface_swab": {"Bridge": "GREEN", ...},
    "wastewater_sequencing_grid": {"Engine_Room": "AMBER", ...},
    "clinical_rdt": {"0": "GREEN", "3": "RED", ...},
    "clinical_qpcr": {"0": "GREEN", ...},
    "clinical_microbiology": {"0": "GREEN", ...},
}
```

## StandingProtocol Class

Each SOP is loaded from `data/config/protocols.json`:

| Field | Type | Description |
|-------|------|-------------|
| `protocol_id` | `str` | e.g., `"SOP-001"` through `"SOP-010"` |
| `name` | `str` | Human-readable name |
| `trigger` | `dict` | Activation conditions |
| `modifiers` | `dict` | Physics/behavior overrides |
| `costs_per_epoch` | `dict` | Recurring costs while active |
| `activation_costs` | `dict` | One-time costs on activation |
| `category` | `str` | `"intervention"` or `"surveillance"` |

### Trigger Conditions

```json
{
    "instrument_class": "continuous_air_sampler",
    "stoplight_level": "AMBER",
    "min_zones_affected": 1
}
```

A protocol triggers when the number of zones/agents at or above the required stoplight level meets the minimum count. The `meets_threshold()` function uses an ordered comparison: GREEN < AMBER < RED.

## Protocol Evaluation

The `ProtocolEngine` evaluates all standing protocols each epoch:

1. **Check triggers**: For each protocol, count matching zones/agents in the stoplights
2. **Activate**: If trigger is met and protocol is not already active, activate it (charge activation costs)
3. **Maintain**: If already active and trigger still met, charge per-epoch costs
4. **Deactivate**: If trigger is no longer met, deactivate the protocol
5. **Merge modifiers**: All active SOP modifiers are merged into a single modifier dict

## Physics Modifiers

Active SOPs inject these modifier types into the next epoch:

### HVAC Modifiers
- `hvac_filter_efficiency_override` — Override filter η (e.g., MERV-16 → 0.80, HEPA → 0.999)

### Transmission Modifiers
- `direct_contact_scalar` — Scale direct contact pathway [0, 1]
- `droplet_scalar` — Scale droplet generation [0, 1]
- `hvac_airborne_scalar` — Scale HVAC transport [0, 1]
- `fomite_scalar` — Scale fomite pickup [0, 1]
- `ppe_transmission_reduction` — PPE effectiveness [0, 1]

### Surface Modifiers
- `surface_decontamination_factor` — Fraction of surface mass removed [0, 1]
- `surface_decay_rate_override` — Override surface decay rate [0, 1]

### Confinement Modifiers
- `close_zones` — List of zones to close (agents relocated)
- `restrict_dining` — Dining access restrictions
- `quarantine_symptomatic` — Force isolation of symptomatic agents

## Example SOPs

| SOP | Trigger | Key Modifiers |
|-----|---------|---------------|
| SOP-001: Enhanced Ventilation | Air sniffer AMBER, 1 zone | HVAC filter → MERV-16 (0.80) |
| SOP-002: HEPA Lockdown | Air sniffer RED, 1 zone | HVAC filter → HEPA (0.999) |
| SOP-003: Surface Decontamination | Surface swab AMBER, 1 zone | Decontam factor 0.50, decay 0.30 |
| SOP-004: Targeted PCR Screening | Clinical RDT RED, 1 agent | Surveillance intensification |
| SOP-005: Mass Quarantine | Clinical qPCR RED, 3 agents | Zone closures, dining restriction |

## Modifier Application Functions

```python
# Apply HVAC modifiers to the CONTAM engine
apply_hvac_modifiers(contam_engine, merged_modifiers, original_filter_eff)

# Apply transmission modifiers to the TransmissionCore
apply_transmission_modifiers(tx_core, merged_modifiers)

# Reset modifiers at epoch start
reset_modifiers(contam_engine, tx_core, original_filter_eff)
```

---

_Parent: [[Architecture Overview]]_
