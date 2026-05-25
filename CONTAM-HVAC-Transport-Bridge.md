# CONTAM HVAC Transport Bridge

**Module:** `engines/py_contam_bridge.py`

The CONTAM bridge implements a NIST CONTAM-style multi-zone mass-balance airflow model for inter-zone aerosol transport. It replaces the flat 50% daily decay previously used in the infection dynamics bridge with physics-based HVAC transport.

## Mass-Balance Equation

The core transport equation solved per zone per epoch:

```
dM_i/dt = Σ_j Q_ji · C_j · (1−η) − Q_out_i · C_i + S_i − λ · M_i
```

Where:
| Symbol | Description | Units |
|--------|-------------|-------|
| M_i | Pathogen mass in zone i | copies |
| C_j | Concentration in source zone j (M_j / V_j) | copies/m³ |
| Q_ji | Volumetric airflow from zone j → i | m³/h |
| η | HVAC filter efficiency | dimensionless [0, 1] |
| S_i | Source term (shedding deposits) | copies/epoch |
| λ | Natural decay rate (settling + viral inactivation) | 1/epoch |

## Key Classes

### ContamZoneNode

Represents a single airflow node:

| Attribute | Type | Description |
|-----------|------|-------------|
| `zone_id` | `str` | Zone identifier (must match spatial_layout) |
| `volume_m3` | `float` | Zone volume |
| `temperature_k` | `float` | Temperature (default 293.15 K / 20°C) |
| `pressure_pa` | `float` | Reference pressure (default 101325 Pa) |
| `density_kg_m3` | `float` | Air density (default 1.2041 kg/m³) |

Method: `concentration(pathogen_mass)` → copies/m³

### ContamAirflowPath

Represents a single airflow path between zones:

| Attribute | Type | Description |
|-----------|------|-------------|
| `from_zone` | `str` | Source zone |
| `to_zone` | `str` | Destination zone |
| `flow_rate_m3h` | `float` | Volumetric flow rate |
| `path_type` | `str` | `"hvac_duct"`, `"ladder_well"`, `"passageway"` |
| `is_hvac_ducted` | `bool` | Whether filter efficiency applies |

### ContamTransportEngine

The main engine class that:

1. Reads the airflow network from `air_flow_paths.json`
2. Builds zone nodes with volumes from `spatial_layout.json`
3. Computes inter-zone mass transfer each epoch
4. Applies natural aerosol decay

## Three Airflow Path Types

### 1. Intra-Zone HVAC Recirculation

Air is recirculated within a single HVAC zone through the AHU (Air Handling Unit). Filter efficiency applies to recirculated air, reducing pathogen mass:

```
M_filtered = M_zone × ACH × (1 − η)
```

Where ACH (Air Changes per Hour) is specified per HVAC zone in `air_flow_paths.json`.

### 2. Cross-Zone Links

Dedicated connections between zones via ladder wells, ventilation shafts, and ducted connections. Each link specifies:
- `from` / `to` zone IDs
- `flow_rate_m3h` — volumetric flow rate
- `is_hvac_ducted` — whether the HVAC filter applies
- `path` — routing description (e.g., `"main_duct"`, `"shaft_2"`)

### 3. Passive Adjacency

Unfiltered exchange through doors, hatches, and open passageways. Filter efficiency does NOT apply — these represent simple air mixing between adjacent compartments.

Types: `"door"`, `"hatch"`, `"open_passageway"`

## Filter Efficiency Grades

| Filter Type | η Value | Use Case |
|-------------|---------|----------|
| MERV-8 | 0.20 | Residential baseline |
| MERV-13 | 0.50 | Commercial standard |
| MERV-16 | 0.95 | Hospital grade |
| HEPA | 0.999 | Clean room / biocontainment |

Filter efficiency can be overridden by active SOPs via `hvac_filter_efficiency_override` in `protocols.json`.

## Configuration

The airflow network is defined in `data/platforms/<platform>/air_flow_paths.json`:

```json
{
  "hvac_zones": [
    {
      "id": "HVAC_Zone_Forward",
      "rooms": ["Bridge", "CIC", "Officers_Quarters"],
      "ach": 6.0
    }
  ],
  "cross_zone_links": [
    {
      "from": "Engine_Room",
      "to": "Berthing_Crew",
      "flow_rate_m3h": 50.0,
      "is_hvac_ducted": false,
      "path": "ladder_well_aft"
    }
  ],
  "adjacency": [
    {
      "from": "Mess_Hall",
      "to": "Galley",
      "type": "door"
    }
  ]
}
```

**Referential integrity**: All room references in `air_flow_paths.json` MUST exist in the corresponding `spatial_layout.json` (Law 4).

## Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `DEFAULT_AIR_DENSITY` | 1.2041 kg/m³ | At 20°C, 101.325 kPa (STP) |
| `DEFAULT_AIR_TEMP` | 293.15 K | 20°C |
| `HOURS_PER_EPOCH` | 1.0 | Each epoch = 1 hour |

---

_Parent: [[Architecture Overview]]_
