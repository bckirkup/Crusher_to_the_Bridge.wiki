# Pathogen Profiles

**Directory:** `data/pathogens/`

Pathogen profiles define the complete biological and epidemiological parameters for each simulated pathogen. The system supports concurrent multi-pathogen simulation with independent dose-response curves, shedding dynamics, and microflora disruption effects.

## Profile Files

| File | Description |
|------|-------------|
| `active_profiles.json` | Default 2-pathogen configuration (Norovirus + SARS-CoV-2) |
| `edison_10pathogen_profiles.json` | Extended 10-pathogen QMRA-sourced profiles (Edison Science) |

## Profile Schema

Each pathogen profile contains:

```json
{
  "pathogen_id": "norovirus_GII",
  "name": "Norovirus GII.4",
  "category": "enteric_viral",
  "transmission_routes": ["direct_contact", "fomite", "droplet", "hvac_airborne"],
  "shedding_curve_log10": [7.75, 9.0, 11.0, 11.0, 11.0, 10.0, 10.0, 9.5, 9.0, 9.0, 8.0, 8.0, 8.0, 8.0, 8.0],
  "asymptomatic_shedding_log10": [7.75, 9.5, 10.5, 10.0, 9.0, 8.0, 7.75, 7.75, 7.75, 7.75, 7.75, 7.75, 7.75, 7.75, 7.75],
  "dose_adjustment": 4.0,
  "dose_response": {
    "model": "beta_poisson",
    "alpha": 0.111,
    "beta": 32.81
  },
  "illness_probability": {
    "eta": 0.508,
    "gamma": 0.095
  },
  "recovery_day": 3,
  "surface_deposition_fraction": 0.0001,
  "base_susceptibility": 1.0,
  "microflora_disruption": {
    "causes_disruption": true,
    "disruption_type": "gi_microbiome_shift",
    "disruption_magnitude": 0.6,
    "affected_kingdoms": ["Bacteria", "Virus"]
  },
  "introduction_epoch": 0,
  "initial_infected": 2
}
```

## Field Reference

### Identity

| Field | Type | Description |
|-------|------|-------------|
| `pathogen_id` | `str` | Unique identifier |
| `name` | `str` | Human-readable name |
| `category` | `str` | Pathogen category (see below) |

### Categories

| Category | Examples |
|----------|----------|
| `enteric_viral` | Norovirus, Rotavirus, Hepatitis A |
| `respiratory_viral` | SARS-CoV-2, Influenza A |
| `bacterial` | MRSA |
| `fungal` | Aspergillus |
| `bacterial_waterborne` | Legionella |
| `enteric_bacterial` | Salmonella, Campylobacter |
| `filovirus` | Ebola |

### Transmission Routes

Must be a subset of the valid routes:

| Route | Description |
|-------|-------------|
| `direct_contact` | Person-to-person in shared room |
| `fomite` | Surface contamination pickup |
| `droplet` | Short-range aerosol in shared room |
| `hvac_airborne` | Long-range HVAC-transported aerosol |
| `water_aerosol` | Water system aerosolization |
| `food` | Foodborne transmission |
| `water` | Waterborne transmission |
| `bodily_fluids` | Direct fluid contact |

### Shedding Dynamics

| Field | Type | Description |
|-------|------|-------------|
| `shedding_curve_log10` | `list[float]` | 15 entries, day-by-day symptomatic shedding (log10 copies/g) |
| `asymptomatic_shedding_log10` | `list[float]` | 15 entries, asymptomatic shedding |
| `dose_adjustment` | `float` | Dose scaling factor |

### Dose-Response Models

**Beta-Poisson** (used for most pathogens):
```
P(infection) = 1 − (1 + dose/β)^{−α}
```

| Parameter | Description | Constraint |
|-----------|-------------|------------|
| `alpha` | Shape parameter | > 0 |
| `beta` | Scale parameter | > 0 |

**Exponential** (simplified single-hit model):
```
P(infection) = 1 − exp(−k · dose)
```

| Parameter | Description | Constraint |
|-----------|-------------|------------|
| `k` | Rate parameter | > 0 |

### Illness and Recovery

| Field | Type | Constraint | Description |
|-------|------|------------|-------------|
| `illness_probability.eta` | `float` | [0, 1] | Illness probability parameter |
| `illness_probability.gamma` | `float` | [0, 1] | Illness probability parameter |
| `recovery_day` | `int` | ≥ 0 | Day post-infection when recovery occurs |
| `surface_deposition_fraction` | `float` | [0, 1] | Fraction deposited on surfaces |
| `base_susceptibility` | `float` | > 0 | Population-level susceptibility |

### Microflora Disruption

| Field | Type | Description |
|-------|------|-------------|
| `causes_disruption` | `bool` | Whether infection disrupts host microflora |
| `disruption_type` | `str` | Type of disruption (e.g., `"gi_microbiome_shift"`) |
| `disruption_magnitude` | `float` | Strength of CLR-space perturbation |
| `affected_kingdoms` | `list[str]` | Which kingdoms are shifted |

### Introduction Schedule

| Field | Type | Description |
|-------|------|-------------|
| `introduction_epoch` | `int` | Epoch when pathogen is introduced (0 = simulation start) |
| `initial_infected` | `int` | Number of initially infected agents |

## Multi-Pathogen Support

- Each pathogen runs through all four transmission pathways independently
- Agents can carry multiple pathogens simultaneously (`enable_coinfection: true`)
- Immunocompromised agents have elevated susceptibility (`immunocompromised_multiplier: 2.0`)
- Cross-pathogen microflora disruption compounds detection signals

## Validation

Profiles are validated by `tools/sanity_checker.py`:
- Transmission routes must be from the valid set
- Scalar bounds: probabilities in [0, 1], counts non-negative
- Shedding curves must have 15 entries
- Dose-response model must specify required parameters

---

_Parent: [[Configuration Reference]]_
