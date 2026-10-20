# G0 Held-Out Eval & Published Experiment Reports

Added in PR #154 ("Record Granite 4.1 G0 vs G1 (RM-760 and R2EGym)").

## Pre-registered experiment contract

`src/agoge_forger/eval/experiment_contract.py` defines
`agoge.experiment-contract.v1`: a freeze written **before** any training, pinning
the split digests, base model/tokenizer revisions (40–64 hex), decoding contract
and scoring, so knobs cannot change after G0 is seen.

## `agoge g0-held-out-eval`

Base-only generation on the frozen held-out membership **before** an SFT artifact exists.

```bash
uv run agoge g0-held-out-eval \
  --split-manifest <split>/split_manifest.json \
  --output-dir <new g0/<run_name> dir> \
  --experiment-id <pre-registered id> \
  --base-model-id <hub id or snapshot> --base-revision <40-64 hex> \
  --context-window <tokens> --max-new-tokens <n> \
  [--tokenizer-id ...] [--tokenizer-revision ...] [--seed 17] \
  [--truncation-policy mark_unsupported|reject] [--device-map auto] [--trust-remote-code]
```

Publishes atomically (`eval/g0_bundle.py`): `g0-contract.json`,
`g0-base/generations.jsonl`, `g0-base/metrics.json`. The later paired
`agoge held-out-eval` (base vs SFT) regenerates the base arm under the same
decoding contract. Scoring is `exact-match-v1`.

Related training changes in the same PR: `role_text.last_assistant_completion_start_char`
(last `Assistant: ` turn, header included, for `role-capitalize-v1` dumps) and
`TrainingConfig.loss_type` / `activation_offloading`. Since PR #178 a YAML
`loss_type: chunked_nll` is accepted but sent to TRL as `nll` (TRL 1.15 treats it
as a deprecated alias), and CPU steps score tokens with PyTorch log-softmax.

## Checked-in reports (`reports/`)

| Report | Result (as recorded in the report) |
|--------|-------------------------------------|
| `granite-4.1-first-sft/rm760-code-repair-v1-rm760-20260914` | **improved** — G0 base 0/16; G1 (one QLoRA epoch, 129 rows, peak 5.57 GiB) SFT 10/16 exact-match; 10 improved, 0 regressed, 6 tied |
| `granite-4.1-r2egym-sft/r2egym-cap512-last-assistant-v1` | **G1 did not complete** — G0 0/24 scored (31/55 invalid at context 8192); QLoRA OOM at step 0 on RTX 5080 |
| `.../r2egym-cap512-last-assistant-v2-chunked8192` | **null** — base 0/24, SFT 0/24 (chunked NLL + activation offload, peak 7.30 GiB) |
| `.../r2egym-cap512-last-assistant-v2-seq4096` | **not run** — only 1/411 train rows and 1/55 prompts fit 4096 |
| `model-compatibility/2026-09-11` | Compatibility / plumbing qualification (MiniCPM5, Granite 4.1), not a measured SFT |

Each experiment folder carries `report.md`, `reproduction.md`, the frozen
`experiment-contract.json`, and a `pinned-split/` copy. Adapters themselves are
local, not in git.

---

*Refreshed 2026-10-20 by Wiki Keeper (Grok Bot) from code at `main` @ [`d2f7e46`](https://github.com/rmems/agoge-forger/commit/d2f7e4651b00d8ff376f7e32cade3c92fd9fb7ee) (package `0.1.0`, Python `>=3.14`, through PRs #173, #174, and #179).*
