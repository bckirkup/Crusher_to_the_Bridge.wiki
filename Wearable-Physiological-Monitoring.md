# Wearable Physiological Monitoring

**Module:** `engines/wearable_monitor.py`

The wearable monitoring system provides continuous physiological surveillance of shipboard agents through consumer-grade wearable devices. Each agent may be assigned one or more devices from a config-driven registry.

## Device Model

Two device types are supported:

| Device | Channels | Typical Assignment |
|--------|----------|--------------------|
| **Oura Ring** | heart_rate, body_temp, hrv, sleep_score, activity_score | All agent classes |
| **Garmin Watch** | heart_rate, respiratory_rate, spo2, body_temp, activity_score | Crew classes |

Device assignments are mapped by agent class in `config.yaml` under `wearable_monitoring.class_device_map`.

## Sensor Channels

Seven sensor channels, each with configurable baselines, noise, and infection response:

| Channel | Default Mean | Std | Unit |
|---------|-------------|-----|------|
| `heart_rate` | 68.0 | 4.0 | bpm |
| `respiratory_rate` | 15.0 | 1.5 | breaths/min |
| `body_temp` | 36.6 | 0.15 | °C |
| `spo2` | 97.5 | 0.5 | % |
| `hrv` | 45.0 | 8.0 | ms |
| `sleep_score` | 80.0 | 5.0 | score |
| `activity_score` | 50.0 | 10.0 | score |

### Class-Specific Baseline Offsets

Baselines are adjusted by agent class (additive offsets):

| Class | Adjusted Channels |
|-------|-------------------|
| `passenger_elderly` | HR +4, SpO2 −1.5, HRV −10, activity −15, sleep −5 |
| `crew_engineering` | activity +10, HR −2 |
| `crew_galley` | activity +8 |
| `crew_medical` | activity +5 |

### Gender-Specific Offsets

| Gender | Adjusted Channels |
|--------|-------------------|
| Female | HR +2, body_temp +0.1 |
| Male | HR −1 |

## Noise Models

Each channel has three noise parameters:

| Parameter | Description | Example (heart_rate) |
|-----------|-------------|---------------------|
| `sigma` | Gaussian noise standard deviation | 2.0 bpm |
| `drift_rate` | Slow baseline drift per epoch | 0.1 bpm/epoch |
| `dropout_prob` | Probability of missing reading | 0.005 |

Noise is applied independently to each hourly reading (24 per epoch).

## Infection Response Profiles

When an agent is infected, channels shift according to pathogen-category-specific profiles, keyed to EMOD shedding phases:

### Enteric Viral (e.g., Norovirus)

| Channel | Early | Peak | Late | Recovery |
|---------|-------|------|------|----------|
| heart_rate | +3 | +10 | +5 | +1 |
| body_temp | +0.3 | +1.5 | +0.8 | +0.1 |
| spo2 | 0 | −0.5 | −0.3 | 0 |
| respiratory_rate | +0.5 | +2 | +1 | +0.2 |
| hrv | −3 | −15 | −8 | −2 |
| sleep_score | −5 | −25 | −15 | −3 |
| activity_score | −5 | −20 | −10 | −2 |

### Respiratory Viral (e.g., SARS-CoV-2)

| Channel | Early | Peak | Late | Recovery |
|---------|-------|------|------|----------|
| heart_rate | +2 | +12 | +6 | +1.5 |
| body_temp | +0.4 | +1.8 | +1.0 | +0.2 |
| spo2 | −0.5 | −3.0 | −1.5 | −0.3 |
| respiratory_rate | +1 | +5 | +2.5 | +0.5 |
| hrv | −4 | −18 | −10 | −3 |
| sleep_score | −5 | −30 | −18 | −5 |
| activity_score | −5 | −25 | −12 | −3 |

## Phase Boundaries

Aligned with EMOD shedding phases configuration:

| Day Post-Infection | Phase |
|-------------------|-------|
| 0–2 | early |
| 3–7 | peak |
| 8–11 | late |
| 12+ | recovery |

## Anomaly Detection

The `WearableMonitor` computes z-scores relative to each agent's personal baseline:

```
z = (observed − baseline_mean) / baseline_std
```

When any channel's z-score exceeds the configured threshold (default: 2.0), an anomaly flag is raised. The anomaly detection feeds into the wearable data stream modality for the observation engine.

## Activity Multipliers

Agent schedule blocks modulate the activity channel:

| Schedule Block | Multiplier |
|---------------|------------|
| Sleep | 0.05 |
| Meal (any) | 0.3 |
| Free | 0.6 |
| Work | 0.9 |

## WearableMonitor Class

The main class manages the full fleet of per-agent devices:

```python
monitor = build_wearable_monitor_from_config(cfg, agents, rng)
epoch_data = monitor.generate_epoch_data(epoch, agents)
```

Output includes fine-grained (24 hourly readings) and daily summary data per agent.

## Observation Layer

The `WearableDataStream` modality in `crusher_labs/modalities/wearable.py` adds an additional observation-noise layer simulating:
- Bluetooth sync lag
- Motion artifacts
- Fleet-level anomaly aggregation for the stoplight system

---

_Parent: [[Architecture Overview]]_
