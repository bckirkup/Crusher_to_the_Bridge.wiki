# Vessel Platforms

**Directory:** `data/platforms/`

Six pre-built vessel platforms are included, each with a `spatial_layout.json` and `air_flow_paths.json`. Platforms range from small military vessels to mega cruise ships, providing diverse simulation environments.

## Available Platforms

| Platform | Directory | Zones | Era/Type | Key Characteristics |
|----------|-----------|-------|----------|-------------------|
| Destroyer Baseline | `destroyer_baseline/` | 11 | Modern DDG | Default platform, moderate HVAC |
| Fletcher-Class DD | `fletcher_class_destroyer/` | 20 | WWII DD | Poor ventilation, tight compartments |
| Legend-Class NSC | `legend_class_nsc/` | 18 | USCG Cutter | NBC filtration capability |
| San Antonio-Class LPD | `san_antonio_class_lpd/` | 22 | Troop Transport | High density, well-deck, troop berthing |
| Expedition Cruise 300 | `expedition_cruise_300/` | 25 | Small Cruise | Mixed passenger/crew zones |
| Mega Cruise 5000 | `mega_cruise_5000/` | 67 | Mega Cruise | Complex HVAC, multi-deck, high population |

## Spatial Layout Schema

Each platform defines zones in `spatial_layout.json`:

```json
{
  "zones": [
    {
      "id": "Bridge",
      "type": "Free",
      "traffic": "low",
      "volume_m3": 150.0,
      "deck": "03",
      "display": {"x": 0.85, "y": 0.15}
    }
  ]
}
```

### Zone Fields

| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| `id` | `str` | Unique zone identifier | Must be unique within platform |
| `type` | `str` | Zone type (`Room`, `Dining`, `Free`, `Boarding`) | Maps to agent schedule activities |
| `traffic` | `str` | Traffic level (`low`, `medium`, `high`) | Affects contact density |
| `volume_m3` | `float` | Zone volume in cubic meters | Must be > 0 (Law 3) |
| `deck` | `str` | Deck identifier | For display grouping |
| `display` | `{x, y}` | Normalized display coordinates | For dashboard visualization |

### Zone Types

| Type | Description | Schedule Mapping |
|------|-------------|-----------------|
| `Room` | Berthing, cabins, quarters | Sleep schedule blocks |
| `Dining` | Mess halls, galleys, restaurants | Meal schedule blocks |
| `Free` | Common areas, rec rooms, bridge | Free schedule blocks |
| `Boarding` | Embarkation points | Initial agent placement |

## Air Flow Paths Schema

Each platform defines its airflow network in `air_flow_paths.json`:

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

### HVAC Zones

| Field | Type | Description |
|-------|------|-------------|
| `id` | `str` | HVAC zone identifier |
| `rooms` | `list[str]` | Zones served by this AHU |
| `ach` | `float` | Air Changes per Hour |

### Cross-Zone Links

| Field | Type | Description |
|-------|------|-------------|
| `from` | `str` | Source zone (must exist in spatial_layout) |
| `to` | `str` | Destination zone (must exist in spatial_layout) |
| `flow_rate_m3h` | `float` | Volumetric flow rate (must be ≥ 0) |
| `is_hvac_ducted` | `bool` | Whether HVAC filter efficiency applies |
| `path` | `str` | Physical path description |

### Adjacency

| Field | Type | Description |
|-------|------|-------------|
| `from` | `str` | First zone |
| `to` | `str` | Second zone |
| `type` | `str` | `"door"`, `"hatch"`, `"open_passageway"` |

## Referential Integrity (Law 4)

- Every room in `hvac_zones[].rooms` MUST exist in `spatial_layout.json`
- Every `from`/`to` in `cross_zone_links` MUST exist in `spatial_layout.json`
- Every `from`/`to` in `adjacency` MUST exist in `spatial_layout.json`

Run `python tools/sanity_checker.py` to validate.

## Selecting a Platform

Set the platform in `config.yaml`:

```yaml
ship_graph:
  spatial_layout: "data/platforms/mega_cruise_5000/spatial_layout.json"
  air_flow_paths: "data/platforms/mega_cruise_5000/air_flow_paths.json"
```

## Adding a New Platform

See the project's SKILL file for adding new platforms, which covers:
1. Creating `spatial_layout.json` with zone definitions
2. Creating `air_flow_paths.json` with HVAC zones, cross-zone links, and adjacency
3. Validating referential integrity
4. Running the sanity checker

---

_Parent: [[Configuration Reference]]_
