# Artificial Lab Notebook

**Module:** `crusher_labs/lab_notebook.py`

The Artificial Lab Notebook is a three-tier fidelity serializer that transforms raw instrument telemetry into structured records suitable for biosurveillance ingest. Each record follows a flat schema designed for CDC/fleet-compatible data pipelines.

## Fidelity Tiers

### HIGH_FIDELITY (Raw Synthetic Instrument)

Raw machine telemetry with maximum detail:
- Cycle-by-cycle amplification curves (40 cycles)
- Raw background fluorescence values
- Pre-normalization read counts
- Dirichlet parameters for metagenomic sampling
- Culture plate colony counts
- Control line intensity measurements
- Full QC validation records

### MID_FIDELITY (Certified Clinical)

CAP-style (College of American Pathologists) certified lab reports:
- Patient/Zone ID
- Assay target identification
- Clean binary outcomes: `DETECTED` / `NOT DETECTED`
- Formal Ct values
- Explicit QC validation flags
- Extraction efficiency records

### LOW_FIDELITY (Command/Strategic)

Stoplight indicators only — no numeric detail:
- `GREEN` — Clear / Baseline
- `AMBER` — Elevated Anomaly
- `RED` — Critical Hazard / Isolate Immediately

This is the tier consumed by the [[Reactive Protocol Engine]] for SOP trigger evaluation.

## Record Schema

Every lab notebook record contains these common fields:

| Field | Type | Description |
|-------|------|-------------|
| `sample_id` | `str` | Unique ID: `CLN-{epoch}-{zone}-{assay}-{hash}` |
| `timestamp_epoch` | `int` | Simulation epoch |
| `collection_point_type` | `str` | Instrument class identifier |
| `collection_zone` | `str` | Zone or agent identifier |
| `assay_type` | `str` | Specific assay (e.g., `"aerosol_pcr"`, `"surface_pcr"`) |
| `fidelity_tier` | `str` | `HIGH_FIDELITY`, `MID_FIDELITY`, or `LOW_FIDELITY` |
| `binary_result` | `str` | `"DETECTED"` or `"NOT DETECTED"` (MID/HIGH only) |
| `inferred_anomaly_score` | `float` | 0.0–1.0 anomaly score |
| `qc_status` | `str` | `"QC_PASS"` or `"QC_FAILURE"` |

## Tier-Specific Fields

### Air Sniffer Records

| Tier | Additional Fields |
|------|------------------|
| LOW | `stoplight` |
| MID | `binary_result`, `ct_value`, `captured_mass`, `concentration_per_m3` |
| HIGH | All MID fields + `amplification_curve` (40 values), `background_fluorescence` |

### Surface Swab Records

| Tier | Additional Fields |
|------|------------------|
| LOW | `stoplight` |
| MID | `binary_result`, `ct_value`, `technique_score`, `collection_efficiency` |
| HIGH | All MID fields + `raw_swab_mass`, `swab_area_cm2` |

### Wastewater Sequencing Records

| Tier | Additional Fields |
|------|------------------|
| LOW | `stoplight` |
| MID | `binary_result`, `anomaly_score`, `dominant_kingdom` |
| HIGH | All MID fields + `read_counts` (per taxon), `dirichlet_params`, `clr_vector` |

### Clinical Records

Similar tiering for RDT, qPCR, and microbiology instruments, with appropriate assay-specific fields at each tier.

## Sample ID Generation

Sample IDs are deterministically generated from epoch, zone, and assay type:

```python
def _sample_id(epoch, zone, assay):
    raw = f"E{epoch:03d}_{zone}_{assay}"
    h = hashlib.sha256(raw.encode()).hexdigest()[:8]
    return f"CLN-{epoch:03d}-{zone[:6].upper()}-{assay[:4].upper()}-{h}"
```

Example: `CLN-005-BRIDGE-AIR_-a3f2b1c9`

## FidelityProfile

The `FidelityProfile` class controls which data elements are logged:

| Flag | Description |
|------|-------------|
| `log_binary_states` | Include DETECTED/NOT DETECTED |
| `log_numeric_outputs` | Include Ct values, scores |
| `log_raw_matrices` | Include amplification curves, read counts |
| `log_host_microflora_variance` | Include microflora shift data |
| `log_contact_tracing` | Include contact trace records |
| `log_raw_instrument_telemetry` | Include raw sensor data |
| `log_qc_validation` | Include QC pass/fail records |

## Configuration

Fidelity tier is selected in `data/config/logging_profile.json`:

```json
{
    "logging_fidelity": "HIGH_FIDELITY",
    "fidelity_levels": {
        "HIGH_FIDELITY": {
            "log_binary_states": true,
            "log_numeric_outputs": true,
            "log_raw_matrices": true,
            "log_host_microflora_variance": true,
            "log_contact_tracing": true,
            "log_raw_instrument_telemetry": true,
            "log_qc_validation": true
        },
        "MID_FIDELITY": { ... },
        "LOW_FIDELITY": { ... }
    }
}
```

## Output

Records are written to `telemetry_buffer/artificial_lab_notebook.json` as a flat array of record objects.

---

_Parent: [[Architecture Overview]]_
