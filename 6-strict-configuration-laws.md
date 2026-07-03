# Strict Configuration Laws

> **[[Home]]** › Strict Configuration Laws

---

Crusher-to-the-Bridge is governed by six **inviolable architectural laws**. These constraints ensure that the simulation remains decoupled, scientifically rigorous, and dynamically reactive rather than scripted. These laws are defined in the repository's core rules and are programmatically enforced by the `sanity_checker.py` tool and the `test_law_compliance.py` suite.

## Purpose and Enforcement

The configuration laws prevent the introduction of "simulation magic" or hardcoded shortcuts that would undermine the digital twin's validity. They ensure that every intervention, pathogen, and ship layout is treated as data-driven input rather than logic embedded in the source code.

  * **Enforcement Tool:** `tools/sanity_checker.py` [`tools/sanity_checker.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tools/sanity_checker.py) uses Pydantic models to validate these laws before any simulation run.
  * **Automated Testing:** `tests/test_law_compliance.py` [`tests/test_law_compliance.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tests/test_law_compliance.py) performs AST (Abstract Syntax Tree) and regex analysis on the orchestrator to detect violations.
  * **CI Validation:** The GitHub Actions pipeline [` .github/workflows/ci.yml`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/ .github/workflows/ci.yml) runs the sanity checker as a blocking gate for all pull requests.

* * *

## The Six Laws

### 1\. No Hardcoded Epoch Schedules

The simulation must never use hardcoded lists of epochs to trigger interventions (e.g., "Start SOP-001 at epoch 10"). All operational actions must evaluate dynamically via trigger conditions matching the **LOW_FIDELITY** stoplight signals.

  * **Logic:** `crusher_labs/protocol_engine.py` [`crusher_labs/protocol_engine.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/protocol_engine.py)
  * **Validation:** `tests/test_law_compliance.py` [`tests/test_law_compliance.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tests/test_law_compliance.py) searches for forbidden patterns like `intervention_epochs = <FileRef file-url="https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/` or `sop_schedule = {`.\n\n### 2. No Hardcoded Zone or Pathogen Names\nThe orchestrator and its engines must remain agnostic to the specific ship or disease being simulated. \n* *_Zones#LNaN-LNaN" NaN file-path="`or`sop_schedule = {`.\n\n### 2. No Hardcoded Zone or Pathogen Names\nThe orchestrator and its engines must remain agnostic to the specific ship or disease being simulated. \n_ **Zones">Hii
  * **Pathogens:** IDs must be iterated from `active_profiles.json` [`orchestrator_init.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_init.py)
  * **Forbidden Terms:** Logic cannot assume the existence of "Bridge", "MedBay", or "norovirus" [`tests/test_law_compliance.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tests/test_law_compliance.py)

### 3\. Scalar Bounds as Physical Laws

Parameters representing physical probabilities or efficiencies must reside in the range `[0.0, 1.0]`.

  * **Affected Keys:** Includes `hvac_filter_efficiency_override`, `surface_decontamination_factor`, and all transmission pathway scalars [`tests/test_law_compliance.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tests/test_law_compliance.py)
  * **Validation:** Pydantic `field_validator` and `Field(ge=0, le=1)` constraints in the sanity checker tool.

### 4\. Referential Integrity Mandatory

All cross-references between JSON configuration files must resolve. If a protocol references an instrument, that instrument must exist in the `observation_core`. If an airflow path references a room, that room must exist in the spatial layout.

  * **Check:** `TestLaw5ReferentialIntegrity` [`tests/test_law_compliance.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tests/test_law_compliance.py)
  * **Scope:** Validates `spatial_layout.json` against `air_flow_paths.json` [`tools/sanity_checker.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tools/sanity_checker.py)

### 5\. Native Python Noise Models Only

To maintain portability and speed, the simulation must not depend on external bioinformatics CLI tools (like BLAST or Samtools) for its core loop.

  * **Implementation:** All diagnostic noise (Log-normal, Gaussian, Dirichlet-multinomial) is implemented using `numpy` [`crusher_labs/observation_core.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/crusher_labs/observation_core.py)

### 6\. Sibling Repositories are Read-Only

Crusher-to-the-Bridge is a **bridging package**. It adapts the contracts of its five sibling repositories (e.g., `infection-dynamics`, `py-contam`) without modifying their internal source code.

  * **Constraint:** The `test_law_compliance.py` suite ensures no write-operations or internal modifications are attempted on sibling directories.
  * **For details, see[[6.1-sibling-repositories|Sibling Repositories]].**

* * *

## Law-to-Code Mapping

The following diagram illustrates how these natural language "Laws" are associated with specific Pydantic models and test entities in the codebase.

### Natural Language to Code Entity Space

* * *

## Physical Law Enforcement (Scalar Bounds)

The `sanity_checker.py` enforces Law 3. Any value outside the `[0, 1]` range for physical constants will trigger an error and halt simulation initialization.

Parameter| Law| Code Constraint| File Reference  
---|---|---|---  
`hvac_filter_efficiency`| Law 3| `0.0 <= v <= 1.0`| [`tests/test_law_compliance.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tests/test_law_compliance.py)  
`surface_decontamination_factor`| Law 3| `0.0 <= v <= 1.0`| [`tests/test_law_compliance.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tests/test_law_compliance.py)  
`quarantine_compliance`| Law 3| `0.0 <= v <= 1.0`| [`orchestrator_display.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/orchestrator_display.py)  
`transmission_scalars`| Law 3| `0.0 <= v <= 1.0`| [`tests/test_law_compliance.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tests/test_law_compliance.py)  
  

* * *

## Referential Integrity Graph

Law 4 requires that the various JSON data contracts form a closed, valid graph. The `SanityChecker` validates these connections before the `Orchestrator` begins the first epoch.

### Referential Integrity Requirements

* * *

## Sub-Topics

### [[6.1-sibling-repositories|Sibling Repositories]]

Details on the read-only integration with `infection-dynamics`, `py-contam`, and `GRUMB`.

### [[6.2-picard-framework|Picard Framework]]

Documentation for the object-oriented `ShipSimulation` API which wraps the orchestrator loop while maintaining all configuration laws.

---

**Navigation:** ← [[5.2-golden-regression-tests-and-parity|Golden Regression Tests and Parity]] | [[6.1-sibling-repositories|Sibling Repositories]] →
