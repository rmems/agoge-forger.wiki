# Mixture Composer (token-budget mixtures)

Added in PR #150 (`src/agoge_forger/mixture_*.py`, `_mixture_report.py`, `_cli_data.py`).
Doc: [`docs/frozen_split_and_eval_contracts.md` § Compose a matched-budget mixture](https://github.com/rmems/agoge-forger/blob/main/docs/frozen_split_and_eval_contracts.md).

`compose_mixture` builds a deterministic training mixture from **already-frozen**
split snapshots (see `freeze-split`) and tokenizer-revision token sidecars, under
an exact accepted-token budget.

## Rules

- Per-source quotas always sum to the budget (largest-remainder rounding).
- Lineage / group / content components stay atomic.
- No silent oversampling: an underfilled source is recorded as a shortfall and
  never topped up from another source, so the mixture can hold fewer tokens than the budget.
- Inputs pin immutable source revisions and SHA-256 digests. All token statistics
  and ledgers in one composition must share model, tokenizer, serializer and
  `context_limit` pins.
- Lineage, canonical, group and content identities may not cross
  `train` / `validation` / `held_out` or experiment arms (including reserved
  identities from previously materialized arms).
- Re-running with identical inputs is byte-identical.

## CLI

```bash
uv run agoge compose-mixture \
  --spec /path/to/mixture-spec.json \
  --output-dir /path/to/new-mixture    # must not exist
```

Writes `mixture.jsonl`, `mixture_manifest.json`, `mixture_report.md` and logs the
experiment arm plus `source_id=examples/accepted_tokens` per source.

## Python API (`agoge_forger.mixture_contract`)

```python
from agoge_forger.mixture_contract import (
    MixtureCompositionSpec, MixturePolicy, MixtureSourceSpec, compose_mixture,
)
manifest = compose_mixture(
    MixtureCompositionSpec(
        policy=MixturePolicy(seed=20260915, salt="matched-budget-v1",
                             accepted_token_budget=1000, experiment_arm="F"),
        sources=(MixtureSourceSpec(
            source_id="synthetic", provenance_class="SYNTHETIC_FACTORY", weight=1,
            split_manifest="synthetic/split_manifest.json",
            token_statistics="synthetic/token_stats.json",
            token_ledger="synthetic/token_ledger.json"),),
    ),
    "/path/to/new-mixture",
    spec_dir="/path/to",
)
```

`load_mixture_spec(path)` reads the JSON spec used by the CLI.

## Modules

`mixture_schema.py` / `mixture_result_schema.py` / `mixture_ledger_schema.py`
(schemas), `mixture_load.py` (inputs), `mixture_allocate.py` (quotas),
`mixture_compose.py` (selection), `mixture_identity.py` (cross-split identity
guards), `mixture_ledger.py`, `_mixture_report.py` (report).

Tests: `tests/test_mixture_composer.py`, `tests/test_mixture_composer_cli.py`.

---

*Refreshed 2026-10-20 by Wiki Keeper (Grok Bot) from code at `main` @ [`d2f7e46`](https://github.com/rmems/agoge-forger/commit/d2f7e4651b00d8ff376f7e32cade3c92fd9fb7ee) (package `0.1.0`, Python `>=3.14`, through PRs #173, #174, and #179).*
