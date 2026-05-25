# Configuration Reference

**File:** `crusher_labs/config.yaml`

The master configuration file drives all simulation parameters. It is loaded at startup by `crusher_labs.load_config()` and consumed by every subsystem.

## Global Settings

```yaml
random_seed: 42                    # RNG seed for reproducibility
num_epochs: 24                     # Total simulation epochs (override via --epochs CLI)
```

## Ship Graph

Defines population structure, agent classes, and spatial layout:

```yaml
ship_graph:
  num_agents: 20
  agent_roles:
    passenger_fraction: 0.70
    crew_fraction: 0.30
  spatial_layout: "data/platforms/destroyer_baseline/spatial_layout.json"
  air_flow_paths: "data/platforms/destroyer_baseline/air_flow_paths.json"
```

### Agent Class Taxonomy

Each class specifies a fraction of total agents, role group, schedule profile, and duty station. Fractions must sum to 1.0:

| Class ID | Role | Fraction | Duty Zone |
|----------|------|----------|-----------|
| `passenger_general` | passenger | 0.50 | — |
| `passenger_family` | passenger | 0.10 | — |
| `passenger_elderly` | passenger | 0.10 | — |
| `crew_general` | crew | 0.10 | — |
| `crew_medical` | crew | 0.05 | MedBay |
| `crew_engineering` | crew | 0.10 | Engine |
| `crew_galley` | crew | 0.05 | Galley |

### Gender Distribution

Orthogonal to agent class, assigned randomly at startup:

```yaml
gender_distribution:
  male: 0.50
  female: 0.50
```

## HVAC / CONTAM Transport

```yaml
hvac:
  filter_efficiency: 0.50          # MERV-13 commercial standard
  natural_decay_rate: 0.10         # per-epoch settling + inactivation
  filter_type: "MERV-13"          # human-readable label
```

See [[CONTAM HVAC Transport Bridge]] for filter efficiency grades.

## EMOD-Style Clinical Progression

```yaml
emod_progression:
  incubation_epochs: 2
  shedding_phases:
    - {name: "early",  max_rate: 20.0, sensitivity_cap: 0.30}
    - {name: "peak",   max_rate: 80.0, sensitivity_cap: 0.95}
    - {name: "late",   max_rate: 40.0, sensitivity_cap: 0.80}
  phase_durations: [3, 5, 4]       # epochs per phase
```

## FRED-Style Behavioral Compliance

```yaml
fred_behavior:
  quarantine_compliance: 0.85      # P(agent complies with isolation order)
  compliance_delay_epochs: 1       # delay before non-compliant eventual isolation
  healthy_noise_categories:        # background sick-call reasons
    - {reason: "seasickness",  probability: 0.008}
    - {reason: "fatigue",      probability: 0.005}
    - {reason: "minor_injury", probability: 0.002}
```

## Escalation Thresholds

```yaml
escalation:
  syndromic_suspect_threshold: 3   # daily sick-call count → SUSPECTED
  pcr_confirm_ct_threshold: 35.0   # Ct ≤ threshold → CONFIRMED
```

## Diagnostic Modalities

### Syndromic Surveillance
```yaml
syndromic:
  sick_call_probability: 0.70
  background_noise_rate: 0.015
  cadence: 1
```

### Clinical RDT
```yaml
clinical_rdt:
  base_sensitivity: 0.95
  sigmoid_k: 0.08
  sigmoid_midpoint: 50.0
  specificity: 0.97
  cadence: 1
```

### Targeted PCR
```yaml
targeted_pcr:
  extraction_efficiency: 0.35
  ct_slope: -3.322
  ct_intercept: 40.0
  lod_ct_threshold: 38.0
  cadence: 4
```

### Metagenomic Sequencing
```yaml
sequencing:
  read_depth: 100000
  pseudocount: 1.0e-6
  cadence: 8
```

## Multi-Pathogen Configuration

```yaml
multi_pathogen:
  profiles_path: "data/pathogens/active_profiles.json"
  enable_coinfection: true
  immunocompromised_fraction: 0.05
  immunocompromised_multiplier: 2.0
```

## Microflora Disruption

```yaml
microflora:
  enable_dual_signal: true
  disrupted_shed_mass: 50.0
  clr_shift_scale: 0.15
  graywater_zones: ["Engine_Room"]
```

## GRUMB Multi-Kingdom Seeding

```yaml
grumb_seeding:
  kingdoms: ["Bacteria", "Archaea", "Fungi", "Virus"]
  pseudocount: 1.0e-6
```

## Wearable Monitoring

See [[Wearable Physiological Monitoring]] for full device configuration including:
- Device registry (Oura Ring, Garmin Watch)
- Per-channel noise models
- Infection response profiles by pathogen category
- Class-to-device deployment map

## Child Pages

- [[Vessel Platforms]]
- [[Pathogen Profiles]]
- [[Protocols and SOPs]]
- [[Microbiome Profiles]]
