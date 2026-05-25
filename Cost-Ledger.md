# Cost Ledger

**Module:** `crusher_labs/cost_ledger.py`

The Cost Ledger tracks three resource dimensions across a simulation run: financial spend, material inventory, and labor hours. It produces a `FINANCIAL_AUDIT` block for inclusion in the Artificial Lab Notebook.

## Design Philosophy

**Budget is a tracker, not a limiter.** The cost ledger records all spending but never blocks actions due to exhausted funds, labor, or materials. Starting values are reference baselines for spend-to-date reporting. Negative balances simply indicate overspend relative to the initial allocation.

## Three Resource Dimensions

### 1. Financial Spend ($USD)

Cumulative surveillance and intervention costs tracked separately:
- **Surveillance costs**: Per-test costs, routine sampling labor
- **Intervention costs**: SOP activation costs, per-epoch maintenance

### 2. Material Inventory

Item counts decremented as consumed:
- Test kits, swab kits, PCR reagent sets
- PPE (N95 masks, gloves pairs, gowns)
- HVAC filters, sanitizer units
- Culture plates, sequencing cartridges

### 3. Labor Hours

Crew person-hours consumed per epoch for surveillance and intervention activities.

## LedgerEntry

Each cost event is recorded as a `LedgerEntry`:

| Field | Type | Description |
|-------|------|-------------|
| `epoch` | `int` | When the cost was incurred |
| `source` | `str` | Which SOP or instrument caused it |
| `category` | `str` | `"surveillance"` or `"intervention"` |
| `financial_usd` | `float` | Dollar amount |
| `materials` | `dict[str, int]` | Items consumed |
| `labor_hours` | `float` | Person-hours spent |
| `description` | `str` | Human-readable note |

## CostLedger Class

```python
ledger = CostLedger(
    starting_financial_usd=50_000.0,
    starting_labor_hours=480.0,
    starting_inventory={"test_kits": 500, "n95_masks": 200, ...},
    material_unit_costs={"test_kits": 25.0, "n95_masks": 3.50, ...}
)
```

### Core Method: `debit()`

```python
entry = ledger.debit(
    epoch=5,
    source="SOP-003",
    category="intervention",
    financial_usd=200.0,
    materials={"sanitizer_units": 5, "gloves_pairs": 10},
    labor_hours=2.0,
    description="Surface decontamination protocol"
)
```

Updates:
- `financial_balance` (decremented)
- `labor_remaining` (decremented)
- `inventory` counts (decremented, floored at 0)
- Running totals by category

## Cost Categories

| Category | Tracked Totals |
|----------|---------------|
| `surveillance` | `_total_surveillance_usd`, `_total_surveillance_labor` |
| `intervention` | `_total_intervention_usd`, `_total_intervention_labor` |

Materials consumed are tracked separately per category in `_materials_consumed`.

## FINANCIAL_AUDIT Block

At simulation end, the ledger produces a comprehensive audit:

- Starting vs. remaining balances (financial, labor)
- Total surveillance spend vs. total intervention spend
- Materials consumed by category
- Per-SOP cost breakdown
- Overspend alerts (negative balances)

## Configuration

Costs are configured in `data/config/resource_costs.json`:

```json
{
    "starting_balance": 50000.0,
    "starting_capacity": 480.0,
    "material_inventory": {
        "test_kits": {"starting_count": 500, "unit_cost_usd": 25.0},
        "n95_masks": {"starting_count": 200, "unit_cost_usd": 3.50},
        "hvac_filters": {"starting_count": 20, "unit_cost_usd": 85.0},
        ...
    },
    "per_test_costs": { ... }
}
```

An expanded configuration is available in `edison_resource_costs.json` with additional sequencing and culture pricing.

## Constraints (Law 3)

All cost values must be non-negative:
- `starting_balance` ≥ 0
- `starting_capacity` ≥ 0
- `starting_count` ≥ 0
- `financial_usd` ≥ 0
- `labor_person_hours` ≥ 0

---

_Parent: [[Architecture Overview]]_
