# Observation Engine and Instruments

**Module:** `crusher_labs/observation_core.py`

The Observation Engine operates six diagnostic instrument classes — three environmental and three clinical — each with native Python noise models and integrated QC pipelines.

## Instrument Summary

| # | Category | Instrument | Class | Input | Output |
|---|----------|-----------|-------|-------|--------|
| 1 | ENV | Continuous Air Sniffer | `ContinuousAirSniffer` | Zone airborne mass | Ct values, amplification curves |
| 2 | ENV | Targeted Surface Swab | `TargetedSurfaceSwab` | Zone surface mass + compliance | Ct values, technique variance |
| 3 | ENV | Wastewater Sequencing Grid | `WastewaterSequencingGrid` | Pooled mass + microflora shifts | Dirichlet-multinomial kingdom reads |
| 4 | CLN | Clinical RDT | `ClinicalRapidDiagnostic` | Agent shedding rate | Binary DETECTED/NOT DETECTED |
| 5 | CLN | Clinical qPCR | `ClinicalQPCR` | Agent specimen mass | Patient viral load Ct |
| 6 | CLN | Clinical Microbiology | `ClinicalMicrobiology` | Agent microflora status | Culture/staining, flora shift flags |

## Environmental Instruments

### ContinuousAirSniffer

Real-time aerosol PCR sampling from zone airborne mass pools:

- Samples a fraction of zone air volume (`AIR_SNIFFER_VOLUME_FRACTION = 0.05`)
- Applies filter capture efficiency (`AIR_SNIFFER_FILTER_EFF = 0.85`)
- Converts captured mass to Ct via standard log-linear curve:
  ```
  Ct = ct_slope × log₁₀(captured_mass) + ct_intercept
  ```
- Default parameters: `ct_slope = -3.322`, `ct_intercept = 40.0`, `LOD_CT = 38.0`
- Simulates 40-cycle sigmoid amplification curves for HIGH_FIDELITY output

### TargetedSurfaceSwab

Fomite PCR with compliance-driven technique variance:

- Nominal collection efficiency: `SWAB_NOMINAL_EFF = 0.35`
- Good technique variance: `σ = 0.05` (trained personnel)
- Poor technique variance: `σ = 0.20` (untrained)
- Swab area: `100 cm²`
- Converts recovered mass to Ct using same log-linear curve
- Compliance fraction determines technique quality distribution

### WastewaterSequencingGrid

Dirichlet-multinomial metagenomic sampling:

- Read depth: `WW_READ_DEPTH = 50,000` reads
- Dirichlet concentration: `WW_DIRICHLET_CONCENTRATION = 100.0`
- Pseudocount for CLR zero-handling: `WW_PSEUDOCOUNT = 1e-6`
- Samples from 4-kingdom (Bacteria, Archaea, Fungi, Virus) abundance profiles
- Computes CLR-space anomaly scores for microflora shift detection
- Operates on pooled graywater from all zones

## Clinical Instruments

### ClinicalRapidDiagnostic

Lateral-flow antigen test with sigmoid sensitivity:

- Sensitivity: `RDT_SENSITIVITY = 0.80` (at peak shedding)
- Specificity: `RDT_SPECIFICITY = 0.97`
- Produces binary DETECTED/NOT DETECTED result
- Sensitivity modulated by EMOD shedding phase (early < peak < late)

### ClinicalQPCR

High-sensitivity patient viral load quantification:

- Extraction efficiency: `CLINICAL_PCR_EXTRACTION_EFF = 0.55`
- LOD threshold: `CLINICAL_PCR_LOD_CT = 40.0`
- Returns quantitative Ct values for positive specimens
- Gold standard for confirmation testing

### ClinicalMicrobiology

Culture and staining for host flora shifts:

- Culture sensitivity: `MICROBIO_CULTURE_SENSITIVITY = 0.70`
- Detects microflora disruption caused by active infections
- Returns disruption level (0.0–1.0) for stoplight conversion
- Independent of direct pathogen identification

## Multi-Kingdom Taxa

The wastewater sequencing instrument uses a 4-kingdom baseline:

| Kingdom | Representative Taxa | Total Abundance |
|---------|-------------------|-----------------|
| Bacteria | Vibrio, Pseudoalteromonas, Enterobacter, Acinetobacter, Shewanella, Bacillus, Staphylococcus | ~40% |
| Archaea | Nitrosopumilus, Halobacterium, Methanobrevibacter | ~6% |
| Fungi | Aspergillus, Cladosporium, Candida | ~5% |
| Virus | Phage community, ssRNA marine | ~6% |

## InstrumentQC — Quality Control

All instruments share the `InstrumentQC` engine for cross-contamination tracking:

- **Cross-contamination rate**: `0.0001` (0.01% mass carryover between samples)
- **Negative control frequency**: configurable as low (every 12), medium (every 6), or high (every 3) samples
- **QC workflow**:
  1. Each sample adds carryover mass to the next sample
  2. Periodically, a blank negative control is run
  3. If measured carryover exceeds threshold (0.01), `QC_FAILURE` is flagged
  4. Carryover is reset after each control run

```python
qc = InstrumentQC(
    cross_contamination_rate=0.0001,
    control_intensity="medium",  # "low" | "medium" | "high"
    rng=rng
)
effective_mass, carryover = qc.process_sample(input_mass)
if qc.should_run_control():
    result = qc.run_negative_control()  # returns QC_PASS or QC_FAILURE
```

## Noise Models

All noise models are implemented natively in Python (Law 5):

| Model | Application | Library |
|-------|-------------|---------|
| Log-normal multiplicative | Captured mass variance | `numpy` |
| Gaussian additive | Collection efficiency, technique | `numpy` |
| Sigmoid (40-cycle) | PCR amplification curves | Native Python |
| Dirichlet-multinomial | Metagenomic read count sampling | `numpy` |

## Stoplight Conversion

Instrument results are converted to GREEN/AMBER/RED stoplights via `crusher_labs/stoplight.py`:

| Function | Input | GREEN | AMBER | RED |
|----------|-------|-------|-------|-----|
| `stoplight_from_ct` | Ct value | Ct > 35 or not detected | 30 < Ct ≤ 35 | Ct ≤ 30 |
| `stoplight_from_anomaly` | Anomaly score | < 0.3 | 0.3–0.7 | ≥ 0.7 |
| `stoplight_from_rdt` | Boolean positive | Not positive | — | Positive |
| `stoplight_from_disruption` | Disruption level | < 0.3 | 0.3–0.6 | ≥ 0.6 |

## Child Pages

- [[Diagnostic Modalities]]

---

_Parent: [[Architecture Overview]]_
