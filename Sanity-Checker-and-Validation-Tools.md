# Sanity Checker and Validation Tools

**Directory:** `tools/`

## Sanity Checker

**File:** `tools/sanity_checker.py`

The sanity checker is a Pydantic-based configuration validator that scans all Crusher Labs configuration files prior to an orchestrator run and throws explicit errors for logical or physical contradictions.

### Usage

```bash
# Validate using config.yaml paths (recommended)
python tools/sanity_checker.py --from-config

# Validate specific directories
python tools/sanity_checker.py \
    --config-dir data/config \
    --platform-dir data/platforms/destroyer_baseline \
    --pathogen-dir data/pathogens
```

### Validation Categories

#### 1. Mathematical Bound Violations

Checks scalar constraints defined by Law 3:

**Must be in [0.0, 1.0]:**
- `hvac_filter_efficiency_override`
- `surface_decontamination_factor`
- `surface_decay_rate_override`
- `ppe_transmission_reduction`
- `direct_contact_scalar`, `droplet_scalar`, `hvac_airborne_scalar`, `fomite_scalar`
- `vsp_isolation_threshold_fraction`
- `surface_deposition_fraction`
- Probabilities: `eta`, `gamma`, compliance rates

**Must be non-negative (≥ 0):**
- `volume_m3`, `ach`, `flow_rate_m3h`, `recovery_day`
- `starting_balance`, `starting_capacity`, `starting_count`
- All `financial_usd`, `labor_person_hours` cost values

#### 2. Graph Referential Integrity

Checks cross-references defined by Law 4:

- Every room in `air_flow_paths.json` HVAC zones exists in `spatial_layout.json`
- Every `from`/`to` in cross-zone links exists in `spatial_layout.json`
- Every `from`/`to` in adjacency exists in `spatial_layout.json`
- Every `close_zones` target in `protocols.json` exists in `spatial_layout.json`
- Material references in protocol costs exist in material inventory

#### 3. Logical Contradictions

- Transmission routes must be from the valid set
- Agent class fractions must sum to 1.0
- Shedding curves must have exactly 15 entries
- Dose-response models must specify required parameters (alpha/beta for beta_poisson, k for exponential)
- HVAC zone rooms must not overlap

### Pydantic Models

The checker uses strict Pydantic models for structural validation:

```python
class SpatialZone(BaseModel):
    id: str
    type: str
    traffic: str = "medium"
    volume_m3: float = 100.0    # validated > 0
    deck: str = "main"
    display: ZoneDisplay
```

### Report Output

The checker produces a structured report with:
- **ERROR**: Violations that will produce incorrect simulation results (blocks run)
- **WARN**: Potential issues that may affect results (allows run)

```
╔══════════════════════════════════════════════════════════════╗
║  SANITY CHECK REPORT                                         ║
╠══════════════════════════════════════════════════════════════╣
║  ✓  Spatial Layout: 11 zones validated                       ║
║  ✓  Air Flow Paths: referential integrity OK                 ║
║  ✓  Pathogen Profiles: 2 profiles validated                  ║
║  ✓  Protocols: 7 SOPs validated                              ║
║  ✓  Resource Costs: material inventory OK                    ║
╚══════════════════════════════════════════════════════════════╝
```

## GIS Spatial Bridge

**File:** `tools/gis_spatial_bridge.py`

Converts GIS Shapefiles and GeoJSON data into Crusher-compatible `spatial_layout.json` format.

### Usage

```bash
python tools/gis_spatial_bridge.py \
    --input data/shp/test_destroyer_deck.geojson \
    --output data/platforms/new_vessel/spatial_layout.json
```

### Conversion Process

1. **Read GIS data**: Load Shapefile (.shp) or GeoJSON (.geojson) using GeoPandas
2. **Extract zones**: Map GIS features to zone definitions:
   - Feature name/ID → `id`
   - Feature type attribute → `type`
   - Area calculation → `volume_m3` (with height multiplier)
   - Centroid → `display` coordinates (normalized)
3. **Write JSON**: Output spatial_layout.json with proper schema

### Input Requirements

GIS features must include:
- Unique identifier field (name or ID)
- Zone type classification
- Polygon geometry for area/volume estimation

### Test Data

A test GeoJSON file is provided at `data/shp/test_destroyer_deck.geojson` for validation.

## Schema Validation with check-jsonschema

For formal JSON Schema validation (separate from the Pydantic sanity checker):

```bash
# Install
pip install check-jsonschema

# Validate
check-jsonschema --schemafile schemas/spatial_layout.schema.json \
    data/platforms/destroyer_baseline/spatial_layout.json
```

See [[JSON Schemas and Data Contracts]] for the complete list of schemas.

## Recommended Validation Workflow

1. **Before committing config changes**: `python tools/sanity_checker.py --from-config`
2. **Before running simulation**: Sanity checker runs automatically in CI
3. **After adding a new platform**: Validate both spatial layout and air flow paths
4. **After adding a new pathogen**: Validate pathogen profiles
5. **After modifying protocols**: Validate referential integrity of zone closures and material references
