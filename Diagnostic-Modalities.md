# Diagnostic Modalities

**Directory:** `crusher_labs/modalities/`

The modalities layer sits between the ground-truth simulation state and the observation engine instruments. Each modality interprets raw simulation data through a specific diagnostic lens, applying sensitivity models, noise, and cadence constraints.

## Modality Summary

| Modality | Module | Input | Key Parameters |
|----------|--------|-------|---------------|
| Syndromic Surveillance | `syndromic.py` | Agent symptom states | sick_call_probability, background_noise_rate |
| Clinical RDT | `clinical_rdt.py` | Agent shedding rate | sigmoid sensitivity, EMOD phase gating |
| Targeted PCR | `targeted_pcr.py` | Zone pathogen mass | extraction_efficiency, Ct curve |
| Metagenomic Sequencing | `sequencing.py` | Zone microflora + pathogen | read_depth, CLR anomaly scoring |
| Wearable Data Stream | `wearable.py` | Wearable monitor output | observation noise, z-score anomalies |

## Syndromic Surveillance

**Module:** `crusher_labs/modalities/syndromic.py`  
**Class:** `SyndromicSurveillance`

Models sick-call reporting with FRED-style behavioral noise:

- **Sick call probability**: Probability that truly symptomatic agents self-report (default: 0.70)
- **Background noise**: Healthy agents generate false signals with specific complaint reasons:
  - Seasickness (p = 0.008)
  - Fatigue (p = 0.005)
  - Minor injury (p = 0.002)
- **Quarantine compliance**: When isolation is ordered, agents may stochastically refuse or delay (default compliance: 0.85, delay: 1 epoch)
- Adapted from FRED behavioral failure pattern (`FRED/src/Person.h` vaccine refusal logic)

Output: sick call roster with `true_positive_ids`, `noise_ids`, `noise_reasons`

## Clinical Rapid Diagnostic Test (RDT)

**Module:** `crusher_labs/modalities/clinical_rdt.py`  
**Class:** `ClinicalRDT`

Antigen-based lateral-flow assay with EMOD-style state-dependent sensitivity:

```
S(r) = S_max / (1 + exp(−k · (r − r_mid)))
```

Where:
- `S_max` — base sensitivity (default: 0.95)
- `k` — sigmoid steepness (default: 0.08)
- `r_mid` — sigmoid midpoint shedding rate (default: 50.0)
- `r` — agent's current shedding rate

The sensitivity cap is further modulated by EMOD clinical progression phase:
- **Early phase**: Hard cap on achievable sensitivity (misses low-titer infections)
- **Peak phase**: Full sensitivity available
- **Late phase**: Declining sensitivity as shedding wanes

Specificity: 0.97 (3% false positive rate)

## Targeted PCR

**Module:** `crusher_labs/modalities/targeted_pcr.py`  
**Class:** `TargetedPCR`

RT-qPCR panel for environmental zone or surface wipe samples:

1. **Extraction**: Apply extraction efficiency η to absolute pathogen mass
   ```
   M_recovered = M_input × η  (default η = 0.35)
   ```
2. **Ct computation**: Standard logarithmic curve
   ```
   Ct = ct_slope × log₁₀(M_recovered) + ct_intercept
   ```
   Default: `ct_slope = -3.322`, `ct_intercept = 40.0`
3. **LOD gate**: If `Ct > 38.0`, result is binary Negative; otherwise quantitative Ct

## Metagenomic Sequencing

**Module:** `crusher_labs/modalities/sequencing.py`  
**Class:** `MetagenomicSequencing`

GRUMB-validated compositional math for environmental metagenomic sampling:

1. **Profile representation**: Microbial profiles as relative-abundance vectors across 4 kingdoms (Bacteria, Archaea, Fungi, Virus)
2. **Pathogen blending**: Blend pathogen signal into background using Centered Log-Ratio (CLR) linear arithmetic
3. **Inverse CLR**: Transform back to simplex proportions
4. **Read count sampling**: Draw observed reads via `numpy.random.multinomial` with configurable read depth (default: 100,000)

### Ecological Drift

The marine baseline shifts stochastically over the simulation timeline:
- **Coastal Port Profile**: Near-shore baseline with elevated Vibrio, Pseudoalteromonas (61 taxa)
- **Open Ocean Profile**: Oligotrophic baseline with elevated SAR11, Prochlorococcus (52 taxa)

### Zone-Type Modifiers

Kingdom abundances are scaled by zone type:

| Zone Type | Bacteria | Archaea | Fungi | Virus |
|-----------|----------|---------|-------|-------|
| Dining | 1.3× | 0.7× | 1.6× | 1.0× |
| Room | 1.1× | 0.9× | 1.0× | 1.2× |
| Free | 1.0× | 1.0× | 0.8× | 0.9× |

### Microflora Disruption Detection

When hosts with disrupted microbiomes shed altered native microbial signatures:
1. CLR-space arrays shift in affected rooms and downstream graywater zones
2. Kingdom-level log-ratio anomaly scoring detects shifts
3. Triggers AMBER/RED independently of direct pathogen identification

## Wearable Data Stream

**Module:** `crusher_labs/modalities/wearable.py`  
**Class:** `WearableDataStream`

Wraps raw wearable monitor data with an observation-noise layer:

- **Observation noise**: Gaussian σ = 0.5 (simulates real-world sensor variability)
- **Sync dropout**: Probability 0.02 per reading (Bluetooth sync failures, motion artifacts)
- **Anomaly z-threshold**: 2.0 standard deviations from baseline
- Aggregates fleet-level health indicators for the stoplight system

## Configuration

All modalities are configured via `crusher_labs/config.yaml`:

```yaml
syndromic:
  sick_call_probability: 0.70
  background_noise_rate: 0.015

clinical_rdt:
  base_sensitivity: 0.95
  sigmoid_k: 0.08
  sigmoid_midpoint: 50.0
  specificity: 0.97

targeted_pcr:
  extraction_efficiency: 0.35
  ct_slope: -3.322
  ct_intercept: 40.0
  lod_ct_threshold: 38.0

sequencing:
  read_depth: 100000
  pseudocount: 1.0e-6
```

Modalities are instantiated via `build_modalities(cfg, rng, total_epochs)` in `crusher_labs/__init__.py`.

---

_Parent: [[Observation Engine and Instruments]]_
