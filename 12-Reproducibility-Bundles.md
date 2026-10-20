# Reproducibility Bundles

Added in PR #148 (`src/agoge_forger/release/`, `src/agoge_forger/_cli_release.py`).
Contract doc: [`docs/contracts/reproducibility_bundle.md`](https://github.com/rmems/agoge-forger/blob/main/docs/contracts/reproducibility_bundle.md).

A reproducibility bundle is a local directory that binds one experiment's run
manifest, locked training config, frozen split identity, adapter (and optional
merged) artifact indexes, and the paired evaluation contract. Verification is
**fully offline**: it hashes files and parses JSON. It never loads model weights,
never deserializes safetensors tensors or pickle files, and never touches the network.

## Layout

```text
<bundle>/
  reproducibility-bundle.json      # schema agoge.reproducibility-bundle.v1
  run/manifest.json
  config/locked.json
  split_manifest.json
  splits/{train,validation,held_out}.jsonl
  adapter/artifact_index.json
  adapter/adapter_config.json
  adapter/adapter_model.safetensors
  contract.json
```

`reproducibility-bundle.json` lists every other file with `path`, `size_bytes`
and `sha256`, plus pointers (`run_manifest_path`, `locked_config_path`,
`split_manifest_path`, `adapter_artifact_index_path`,
`merged_artifact_index_path` or null, `evaluation_contract_path`). Paths are
canonical POSIX and relative; absolute paths, drive prefixes, backslashes,
`.`/`..` traversal, duplicates, and a self-listing are rejected.

## CLI

```bash
agoge verify-bundle /path/to/bundle                 # JSON (default)
agoge verify-bundle /path/to/bundle --format table  # human table
```

- JSON output is an `agoge.bundle-verification.v1` report (`verdict`,
  `bundle_schema_version`, sorted failures).
- Exit code `0` only when `verdict == "pass"`; path errors in JSON mode print
  `{"error": ..., "verdict": "fail"}` and exit 1.

## What the verifier checks (`release/verify_*.py`)

| Module | Check |
|--------|-------|
| `verify_layout.py`, `verify_inventory.py` | Inventory vs tree: missing, extra, modified; symlinks refused |
| `verify_io.py` | Descriptor-safe reads; refuses descriptor-unsafe platforms |
| `verify_config.py` | Locked `ExperimentConfig` |
| `verify_split.py` | Frozen split identity |
| `verify_artifacts.py` | Adapter / merged artifact indexes |
| `verify_evaluation.py` | Both evaluation arms of the contract |
| `verify_errors.py`, `report.py` | Failure taxonomy, deterministic report and table |

Unknown schema versions and truncated JSON fail clearly.
Python API: `write_reproducibility_bundle` (writer) and
`verify_reproducibility_bundle(bundle_dir)` (reader).

Tests: `tests/test_verify_bundle.py`, `tests/test_verify_bundle_cli.py`,
`tests/reproducibility_bundle_cases.py`.

---

*Refreshed 2026-10-20 by Wiki Keeper (Grok Bot) from code at `main` @ [`d2f7e46`](https://github.com/rmems/agoge-forger/commit/d2f7e4651b00d8ff376f7e32cade3c92fd9fb7ee) (package `0.1.0`, Python `>=3.14`, through PRs #173, #174, and #179).*
