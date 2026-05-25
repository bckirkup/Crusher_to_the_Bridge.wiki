# Microbiome Profiles

**Directory:** `data/microbiome_profiles/`

The GRUMB (Genome-Resolved Urban Microbiome Biosurveillance) integration provides 4-kingdom microbial baseline profiles that enable detection of pathogen-induced microflora shifts independently of direct pathogen identification.

## Profile Files

| File | Description | Taxa Count |
|------|-------------|------------|
| `coastal_port_profile.json` | Near-shore 4-kingdom baseline | 61 taxa |
| `open_ocean_profile.json` | Off-shore oligotrophic baseline | 52 taxa |
| `zone_type_modifiers.json` | Per-zone-type kingdom abundance modifiers | — |

## Four Kingdoms

The system tracks microbial communities across four kingdoms:

| Kingdom | Representative Taxa | Base Abundance |
|---------|-------------------|----------------|
| **Bacteria** | Vibrio spp., Pseudoalteromonas, Enterobacter, Acinetobacter, Shewanella, Bacillus subtilis, Staphylococcus epi | ~40% |
| **Archaea** | Nitrosopumilus, Halobacterium, Methanobrevibacter | ~6% |
| **Fungi** | Aspergillus spp., Cladosporium, Candida spp. | ~5% |
| **Virus** | Phage community, ssRNA marine | ~6% |

## Ecological Drift

The baseline microbial profile shifts stochastically over the simulation timeline between two reference states:

### Coastal Port Profile
Near-shore waters with elevated:
- Vibrio spp. (0.18)
- Pseudoalteromonas (0.12)
- Enterobacter (0.08)
- Higher overall microbial diversity

### Open Ocean Profile
Oligotrophic waters with elevated:
- SAR11 (0.15)
- Prochlorococcus (0.12)
- Reduced Vibrio presence
- Lower overall diversity

The drift provides a realistic non-stationary baseline that the anomaly detection must distinguish from infection-induced shifts.

## Zone-Type Modifiers

Kingdom abundances are scaled by zone type to reflect realistic spatial variation:

| Zone Type | Bacteria | Archaea | Fungi | Virus |
|-----------|----------|---------|-------|-------|
| **Dining** | 1.3× | 0.7× | 1.6× | 1.0× |
| **Room** | 1.1× | 0.9× | 1.0× | 1.2× |
| **Free** | 1.0× | 1.0× | 0.8× | 0.9× |

Rationale:
- **Dining zones**: Elevated Bacteria and Fungi from food-borne communities
- **Room zones**: Slightly elevated Virus from close-quarters respiratory shedding
- **Free zones**: Near-baseline (open, well-ventilated spaces)

## Dual-Signal Shedding

The critical concept enabling microflora-based detection:

1. **Pathogen shedding**: Infected agents shed pathogen particles (detected by air sniffer, surface swab, PCR)
2. **Microflora shedding**: Agents with `microflora_disruption.causes_disruption == true` simultaneously shed altered native microbial signatures

The altered signatures accumulate in:
- The room where the agent is located
- Downstream graywater zones (configured via `microflora.graywater_zones`)

## CLR-Space Anomaly Detection

The Centered Log-Ratio (CLR) transform is used for compositional analysis:

```
CLR(x_i) = ln(x_i) − mean(ln(x_1, ..., x_n))
```

Where x_i is the relative abundance of taxon i.

### Detection Pipeline

1. **Baseline**: Each zone starts with a CLR vector derived from the kingdom baseline + zone modifier
2. **Perturbation**: Disrupted microflora shifts specific kingdoms (defined per pathogen)
3. **Scaling**: Shift magnitude controlled by `microflora.clr_shift_scale` (default: 0.15)
4. **Sampling**: Wastewater sequencing draws reads via Dirichlet-multinomial
5. **Scoring**: CLR-space distance from baseline → anomaly score (0.0–1.0)
6. **Stoplight**: Score ≥ 0.3 → AMBER, ≥ 0.7 → RED

### Independence from Pathogen Detection

Microflora shift detection provides an **orthogonal signal** — it can trigger AMBER/RED even when:
- Pathogen mass is below direct detection limits
- Air sniffer and surface swab show GREEN
- No symptomatic agents have reported to sick call

This is especially valuable for:
- Early detection of enteric pathogens that disrupt gut microbiome
- Low-shedding asymptomatic carriers
- Pre-symptomatic detection window

## Configuration

```yaml
microflora:
  enable_dual_signal: true         # activate microflora shedding
  disrupted_shed_mass: 50.0        # mass units per shedding agent per epoch
  clr_shift_scale: 0.15           # kingdom-level CLR perturbation magnitude
  graywater_zones: ["Engine_Room"] # zones accumulating downstream signatures

grumb_seeding:
  kingdoms: ["Bacteria", "Archaea", "Fungi", "Virus"]
  pseudocount: 1.0e-6             # CLR zero-handling
```

---

_Parent: [[Configuration Reference]]_
