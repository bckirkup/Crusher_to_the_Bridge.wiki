# Streamlit Dashboard

> **[[Home]]** › Streamlit Dashboard

---

The **LCARS Tactical Command Deck** is a Streamlit-based visualization suite designed to provide real-time and post-simulation analysis of biodefense scenarios. It transforms raw telemetry from `simulation_history.json` and `artificial_lab_notebook.json` into a high-fidelity, Star Trek-inspired interface for monitoring vessel health, pathogen spread, and protocol effectiveness.

The dashboard is primarily implemented in the `dashboard/` package, with `dashboard.py` serving as the entry point [`dashboard.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/dashboard.py)

## System Architecture

The dashboard operates as a decoupled consumer of simulation telemetry. It uses a specialized loading system to handle large history files and resolve platform-specific assets.

### Data Flow and Entities

The following diagram illustrates how simulation outputs and configuration data are transformed into dashboard visualizations.

**Natural Language to Code Entity Mapping: Data Pipeline**

## Dashboard Stations (Tabs)

The interface is divided into five primary stations (tabs), each focusing on a specific dimension of the simulation state [`dashboard/app.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/dashboard/app.py)

### 1\. Bridge Status Display

Displays the high-level operational state of the vessel.

  * **Ship Status:** Real-time metrics for crew complement, infected, symptomatic, and quarantined personnel [`dashboard/charts.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/dashboard/charts.py)
  * **Alert Condition:** A dynamic banner showing "CONDITION GREEN", "YELLOW ALERT", or "RED ALERT" based on the simulation's `trigger_status` [`dashboard/charts.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/dashboard/charts.py)
  * **Resource Allocation:** Visualizes financial expenditures and labor hours consumed by surveillance and interventions [`dashboard/charts.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/dashboard/charts.py)

### 2\. Tactical Sensor Grid

A spatial visualization station that maps contamination and agent locations onto the vessel's deck plan.

  * **Heatmaps:** Supports toggling between "Airborne Aerosol Mass", "Surface Fomite Contamination", and "Symptomatic Agent Count" [`dashboard/deck_geometry.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/dashboard/deck_geometry.py)
  * **Visualization Engines:**
    * **Plotly:** Standard 2D vector overlay with blueprint underlays [`dashboard/spatial_viz.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/dashboard/spatial_viz.py)
    * **Pydeck:** 3D-capable Cartesian visualization for complex spatial layouts [`dashboard/spatial_viz.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/dashboard/spatial_viz.py)

### 3\. Sickbay Diagnostic Console

Provides deep-dive clinical and diagnostic data.

  * **Epidemic Curves:** Visualizes the progression of SIR states over time.
  * **Wearable Monitoring:** Displays anomaly counts and physiological drift consumed from the `WearableDataStream` [`crusher_labs/modalities/wearable.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/modalities/wearable.py)
  * **Long-Read Escalation:** Monitors requests for Nanopore verification triggered by discordant or mixed signals [`crusher_labs/long_read_escalation.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/long_read_escalation.py)

### 4\. Standing Orders & Threat Profiles

Displays the active `protocols.json` and `pathogen_profiles.json` used in the run [`dashboard/app.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/dashboard/app.py) This provides transparency into the "rules of engagement" for the simulation.

### 5\. Fleet Operations

Designed for the **Presidio** fleet-level simulation, this tab allows comparing multiple cruises (e.g., `cruise_001`, `cruise_002`) to analyze variance in infection pressure [`dashboard/fleet_viz.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/dashboard/fleet_viz.py)

## Spatial Visualization and Assets

The dashboard uses a sophisticated geometry pipeline to render ship layouts in a local Cartesian space (meters) [`dashboard/deck_geometry.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/dashboard/deck_geometry.py)

**Spatial Data Structure**

Feature| Description| File  
---|---|---  
**PlatformBundle**|  Container for spatial layout, airflow paths, and precomputed graphics.| [`dashboard/loaders.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/dashboard/loaders.py)  
**Deck Geometry**|  Logic for iterating over hull rings, compartment polygons, and HVAC paths.| [`dashboard/deck_geometry.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/dashboard/deck_geometry.py)  
**Blueprint Underlays**|  Optional historic or fictional schematics rendered behind the vector data.| [`dashboard/spatial_viz.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/dashboard/spatial_viz.py)  
  
For details on spatial rendering and fleet comparison, see [[4.1-spatial-and-fleet-visualization|Spatial and Fleet Visualization]].

## Launch Instructions

The dashboard requires `simulation_history.json` and `artificial_lab_notebook.json` to be present in the `telemetry_buffer/` directory [`dashboard/app.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/dashboard/app.py)

### Commands

  * **Standard:** `streamlit run dashboard.py`
  * **Windows:** `run_dashboard.bat`
  * **Linux/macOS:** `bash run_dashboard.sh`

### Configuration

The dashboard respects the paths defined in `dashboard/paths.py`. It automatically detects the vessel platform by reading the telemetry files or checking the `CTTB_PLATFORM_OVERRIDE` environment variable [`dashboard/app.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/dashboard/app.py)

---

**Navigation:** ← [[3.2-deck-asset-pipeline|Deck Asset Pipeline]] | [[4.1-spatial-and-fleet-visualization|Spatial and Fleet Visualization]] →
