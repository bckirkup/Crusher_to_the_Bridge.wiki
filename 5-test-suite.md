# Test Suite

> **[[Home]]** › Test Suite

---

The Crusher-to-the-Bridge test suite is a comprehensive validation framework designed to ensure the integrity of the simulation's mathematical bridges, data contracts, and architectural invariants. The suite consists of over 655 tests [`.agents/skills/run-full-test-suite/SKILL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/.agents/skills/run-full-test-suite/SKILL.md?plain=1) that cover everything from individual engine logic to the enforcement of the "Strict Configuration Laws."

## Testing Philosophy

The testing strategy follows a tiered approach to maintain the decoupled architecture of the system:

  1. **Structural Validation** : Ensuring JSON configuration files match the expected schema and maintain referential integrity.
  2. **Engine Verification** : Testing the mathematical correctness of the five simulation domains (e.g., dose-response, HVAC transport).
  3. **Architectural Compliance** : Enforcing the six inviolable configuration laws via automated checks.
  4. **Integration Smoke Tests** : Running full 24-epoch simulations to verify the telemetry seam and output serialization.

### Core Test Modules

Module| Purpose| Key File  
---|---|---  
**Data Contracts**|  Validates JSON files against schemas in `schemas/`.| [`tests/test_data_contracts.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tests/test_data_contracts.py)  
**Law Compliance**|  Enforces the 6 strict configuration laws.| [`tests/test_law_compliance.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tests/test_law_compliance.py)  
**Sanity Checker**|  Pydantic-based validation of physical bounds and links.| [`tests/test_sanity_checker.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tests/test_sanity_checker.py)  
**Orchestrator**|  Tests the main loop, quarantine, and zone closures.| [`tests/test_orchestrator.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tests/test_orchestrator.py)  
**Protocol Engine**|  Verifies stoplight-triggered SOP activation logic.| [`tests/test_protocol_engine.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tests/test_protocol_engine.py)  
**Cost Ledger**|  Validates financial, material, and labor accounting.| [`tests/test_cost_ledger.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tests/test_cost_ledger.py)  
**Telemetry Seams**|  Ensures ground truth data is correctly serialized.| [`tests/test_telemetry_seams.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tests/test_telemetry_seams.py)  
**Schema Module**|  Validates ground-truth payload construction and IO helpers.| [`tests/test_schema_module.py`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/tests/test_schema_module.py)  
  

## Execution and CI/CD

The test suite is built on `pytest` and is integrated into the GitHub Actions CI pipeline. It is required to pass before any pull request is merged to `main`.

### Running Tests Locally

To run the full suite with short traceback formatting: `python3 -m pytest tests/ -v --tb=short` [`.agents/skills/run-full-test-suite/SKILL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/.agents/skills/run-full-test-suite/SKILL.md?plain=1)

To run with coverage reporting: `python3 -m pytest tests/ -v --tb=short --cov --cov-report=term-missing` [`.agents/skills/run-full-test-suite/SKILL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/.agents/skills/run-full-test-suite/SKILL.md?plain=1)

### CI Pipeline Workflow

The CI pipeline executes the following sequence:

  1. **Sanity Check** : `python3 tools/sanity_checker.py --from-config` [`.agents/skills/run-full-test-suite/SKILL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/.agents/skills/run-full-test-suite/SKILL.md?plain=1)
  2. **JSON Schema Validation** : `pytest tests/test_json_schema_validation.py` [`.agents/skills/run-full-test-suite/SKILL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/.agents/skills/run-full-test-suite/SKILL.md?plain=1)
  3. **Unit Tests** : Full `pytest` execution of ~655 tests [`.agents/skills/run-full-test-suite/SKILL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/.agents/skills/run-full-test-suite/SKILL.md?plain=1)
  4. **Orchestrator Smoke** : 24-epoch full simulation run [`.agents/skills/run-full-test-suite/SKILL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/.agents/skills/run-full-test-suite/SKILL.md?plain=1)
  5. **Diagnostic Cascade** : Verifies tier progression and smoke tests [`.agents/skills/run-full-test-suite/SKILL.md`](https://github.com/bckirkup/Crusher_to_the_Bridge/blob/main/.agents/skills/run-full-test-suite/SKILL.md?plain=1)

## Data Contract and Schema Validation

A significant portion of the test suite is dedicated to the `data/` directory. These tests ensure that pathogens, platforms, and protocols are correctly defined and cross-referenced.

### Validation Logic Mapping

The following diagram illustrates how the test suite bridges the gap between raw JSON data and the Pydantic/Schema validation code.

**Data Validation Bridge**

## Engine and Logic Verification

Tests in `test_protocol_engine.py` and `test_stoplight.py` verify the reactive feedback loop. They ensure that an `AMBER` or `RED` signal from an instrument correctly triggers the corresponding `protocol_id` defined in `protocols.json`.

**Reactive Feedback Verification**

## Related Pages

  * [[5.1-cicd-and-agent-skills|CI/CD and Agent Skills]] — Details on the GitHub Actions workflows and development "skills" for running specific test slices.
  * [[5.2-golden-regression-tests-and-parity|Golden Regression Tests and Parity]] — Documentation for the regression framework ensuring parity between the legacy CLI and the OO API.

---

**Navigation:** ← [[4.1-spatial-and-fleet-visualization|Spatial and Fleet Visualization]] | [[5.1-cicd-and-agent-skills|CI/CD and Agent Skills]] →
