# Four-Pathway Transmission Core

**Module:** `engines/transmission_core.py`

The transmission core models pathogen transport through the shipboard environment via four distinct, independent pathways. Each pathway produces both a **dose contribution** to susceptible agents and a **contact-tracing record** for surveillance inference.

## The Four Pathways

### 1. Direct Contact

Stochastic person-to-person transmission when an infectious and susceptible agent share the same room node. Scaled by the room's vicinity density from the `avgR` contact pool array (from `Person.java`).

```
dose_direct = shedding_rate × contact_probability × dose_adjustment
```

The contact pool is calibrated to `AVG_R_POOL = [1, 2, 1, 2, 1, 1, 1, 2, 1, 1, 1, 2]`.

### 2. Short-Range Droplet

Immediate aerosolization within the shared room. A fraction of agent shedding becomes room-level aerosol:

```
aerosol_deposit = shedding_rate × DROPLET_AEROSOL_FRACTION (0.05)
dose_droplet = room_aerosol_pool × AEROSOL_INHALATION_FRACTION (0.02)
```

Large droplets settle quickly; fine aerosols remain suspended in the room's airborne mass pool for HVAC transport.

### 3. Long-Range Airborne (HVAC Drift)

The py-contam bridge reads the suspended aerosol pools and drifts a fraction through ductwork to downstream room nodes via `air_flow_paths.json`. The CONTAM mass-balance equation governs inter-zone transport:

```
dM_i/dt = Σ Q_ji · C_j · (1−η) − Q_out · C_i + S_i − λ · M_i
```

See [[CONTAM HVAC Transport Bridge]] for details.

### 4. Fomite Deposition & Surface Touch

Pathogen mass from air and direct shedding deposits onto fixed surface pools. Agents entering later have a stochastic probability of picking up surface mass:

```
surface_deposit = shedding_rate × SURFACE_DEPOSITION_FRACTION
dose_fomite = surface_pool × FOMITE_PICKUP_PROBABILITY (0.10) × FOMITE_TRANSFER_FRACTION (0.01)
```

Surface decay occurs at `SURFACE_DECAY_RATE = 0.05` per epoch.

## Pathway Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `DROPLET_AEROSOL_FRACTION` | 0.05 | Fraction of shedding → room aerosol |
| `AEROSOL_INHALATION_FRACTION` | 0.02 | Fraction of aerosol inhaled per occupant per epoch |
| `FOMITE_PICKUP_PROBABILITY` | 0.10 | Probability of touching contaminated surface |
| `FOMITE_TRANSFER_FRACTION` | 0.01 | Fraction of surface mass transferred on contact |
| `SURFACE_DECAY_RATE` | 0.05 | Per-epoch surface mass decay |
| `SURFACE_DEPOSITION_FRACTION` | 1e-4 | Fraction of shedding deposited on surfaces |

## TransmissionCore Class

The `TransmissionCore` class executes all four pathways per epoch:

```python
tx_core = TransmissionCore(
    rng=np.random.default_rng(seed),
    zone_volumes=zone_volumes,         # dict[str, float]
    pathogen_profiles=pathogen_profiles # list of pathogen dicts
)
tx_core.initialize_zones(zone_names)
```

Key methods:
- `execute_transmission(epoch, agents, zone_pathogen_mass, ...)` — runs all four pathways
- `get_contact_tracing_matrix(epoch)` — returns the `ContactTracingMatrix` for surveillance

## Contact Tracing Matrix

The `ContactTracingMatrix` dataclass tracks all exposure events per epoch across all four pathways:

| Field | Type | Description |
|-------|------|-------------|
| `shared_room_exposures` | `list[dict]` | Pathway 1: Who shared a room |
| `droplet_exposures` | `list[dict]` | Pathway 2: Short-range droplet within rooms |
| `hvac_downstream_exposures` | `list[dict]` | Pathway 3: HVAC downstream air recipients |
| `fomite_trailing_exposures` | `list[dict]` | Pathway 4: Surface contact after shedder departed |
| `transmission_events` | `list[dict]` | Actual infection events across all pathways |

## TransmissionEvent Record

Each actual transmission event is recorded as:

```python
@dataclass
class TransmissionEvent:
    epoch: int
    pathway: str          # "direct_contact" | "droplet" | "hvac_airborne" | "fomite"
    source_agent_id: int | None
    target_agent_id: int
    zone: str
    dose: float
```

## Multi-Pathogen Support

The transmission core runs all four pathways independently for each pathogen in the simulation. Each pathogen maintains:
- Separate airborne and surface mass pools per zone
- Independent dose-response parameters (alpha/beta or k)
- Per-agent susceptibility multipliers for immunocompromised agents

## Protocol Modifier Scalars

Active SOPs can modify transmission pathway intensity via scalars in `[0.0, 1.0]`:
- `direct_contact_scalar` — scales direct contact dose
- `droplet_scalar` — scales droplet aerosol generation
- `hvac_airborne_scalar` — scales HVAC transport efficiency
- `fomite_scalar` — scales fomite pickup probability

---

_Parent: [[Architecture Overview]]_
