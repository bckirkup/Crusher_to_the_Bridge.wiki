# Infection Dynamics Bridge

**Module:** `engines/infection_dynamics_bridge.py`

The infection dynamics bridge is the Python adapter for the Korkin Lab Java ABM (`infection-dynamics` repository). It faithfully re-implements the core mathematical structures from the Java source (`NorwalkVirus/Source/CruiseShipModel/`) so the orchestrator can initialize the agent graph at t=0 and advance it each epoch.

## KorkinAgent Dataclass

Each agent in the simulation is represented by a `KorkinAgent` instance mirroring `Person.java`:

| Field | Type | Description |
|-------|------|-------------|
| `agent_id` | `int` | Unique identifier |
| `role` | `str` | `"passenger"` or `"crew"` |
| `infection_status` | `InfectionStatus` | SUSCEPTIBLE, INFECTED, RECOVERED, DEAD, IMMUNE |
| `illness_status` | `IllnessStatus` | NOT_ILL, SYMPTOMATIC, RECOVERED |
| `current_location` | `str` | Current zone name |
| `shedding_rate` | `float` | Log10 copies/g from shedding curve |
| `day_post_infection` | `int` | Days since infection |
| `susceptibility_multiplier` | `float` | Per-agent susceptibility modifier |
| `microflora_disruption_status` | `dict` | Pathogen-induced flora disruption state |
| `agent_class` | `str` | Class taxonomy ID (e.g., `"crew_medical"`) |
| `gender` | `str` | `"male"` or `"female"` |

## SIR State Transitions

```
SUSCEPTIBLE ──[dose-response]──→ INFECTED ──[recovery_day]──→ RECOVERED
     │                                │
     └──[immune_ratio]──→ IMMUNE      └──[illness_prob]──→ SYMPTOMATIC
```

- **Susceptible → Infected**: Governed by dose-response probability function
- **Infected → Recovered**: After `recovery_day` epochs (default: 3, configurable per pathogen)
- **Symptomatic**: Determined by illness probability function at infection time
- **Immune**: Fraction of population starts immune (`IMMUNE_RATIO = 0.2`)

## Dose-Response Models

### Beta-Poisson Model (default)

From *"Norwalk virus: How infectious is it?"* Table III:

```
P(infection) = 1 − (1 + dose/β)^{−α}
```

Default parameters (Norwalk/Norovirus):
- `α = 0.111`
- `β = 32.81`

### Exponential Model

For pathogens with exponential dose-response:

```
P(infection) = 1 − exp(−k · dose)
```

Where `k` is pathogen-specific from `active_profiles.json`.

### Illness Probability

```
P(illness | infection) = 1 − (1 + η · dose)^{−γ}
```

Default parameters:
- `η = 0.508`
- `γ = 0.095`

## Shedding Curves

RT-PCR shedding values (log10 copies/g) indexed by day post-infection, sourced from *"Norwalk Virus Shedding after Experimental Human Infection"* Fig 1C/E:

| Day | Symptomatic | Asymptomatic |
|-----|------------|--------------|
| 0 | 7.75 | 7.75 |
| 1 | 9.0 | 9.5 |
| 2 | 11.0 | 10.5 |
| 3 | 11.0 | 10.0 |
| 4 | 11.0 | 9.0 |
| 5 | 10.0 | 8.0 |
| 6–14 | 10.0 → 8.0 | 7.75 |

Per-pathogen shedding curves are loaded from `active_profiles.json` via the `shedding_curve_log10` and `asymptomatic_shedding_log10` arrays.

## EMOD-Style Clinical Progression

Agents progress through clinical phases aligned with EMOD shedding phases:

| Phase | Day Range | Description |
|-------|-----------|-------------|
| Early | 0–2 | Low shedding, pre-symptomatic |
| Peak | 3–7 | Maximum shedding, symptomatic |
| Late | 8–11 | Declining shedding |
| Recovery | 12+ | Minimal shedding, convalescent |

Phase boundaries are configurable via `emod_progression.shedding_phases` in `config.yaml`.

## FRED-Style Behavioral Compliance

Adapted from `FRED/src/Person.h` vaccine refusal logic:

- `quarantine_compliance`: Probability an agent complies with isolation order (default: 0.85)
- `compliance_delay_epochs`: Epochs before a non-compliant agent eventually isolates (default: 1)
- Non-compliant agents continue their normal schedule, maintaining transmission potential

## Agent Schedules

### Passenger Schedule (from `Passenger.java`)
24-hour cycle: Sleep (9h) → Breakfast → Free → Lunch → Free (4h) → Dinner → Free (4h)

### Crew Schedule (from `StrucCrew.java`)
24-hour cycle: Work (1h) → Sleep (7h) → Breakfast → Work (4h) → Lunch → Work (5h) → Dinner → Work (4h)

### Extended Class Schedules
- **Medical Crew**: On-call overnight, duty station = MedBay
- **Engineering Crew**: 3-section watchbill, heavy work hours
- **Galley Crew**: Split shifts aligned with meal service
- **Officer**: Bridge watch rotations with admin periods

## SEIQR Compartmental Parameters

From `compartmental-models/SEIQR-SCM-diamond.Rmd`:

| Parameter | Value | Description |
|-----------|-------|-------------|
| R₀ | 2.1 | Basic reproduction number |
| β | 0.19 | Transmission rate |
| σ | 0.20 | Exposed → Infectious rate |
| γ | 0.091 | Recovery rate |
| Incubation | 5 days | Exposed period |
| Infectious | 11 days | Infectious period |

## Key Constants

| Constant | Value | Source |
|----------|-------|--------|
| `VSP_THRESHOLD_FRACTION` | 0.03 | Agent.java — 3% illness triggers VSP isolation |
| `SURFACE_DEPOSITION_FRACTION` | 1e-4 | ViralParticle.java — fraction deposited on surfaces |
| `ENV_DECAY_RATE` | 0.5 | Legacy flat daily decay (superseded by CONTAM) |
| `DOSE_ADJUSTMENT` | 4.0 | Dose scaling factor |

---

_Parent: [[Architecture Overview]]_
