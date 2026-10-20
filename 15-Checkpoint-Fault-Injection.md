# Checkpoint Fault Injection

Added in PR #149 (`src/agoge_forger/train/fault_harness*.py`,
`train/checkpoint_publish.py`, `train/resume_state.py`).
Doc: [`docs/checkpoint_fault_injection.md`](https://github.com/rmems/agoge-forger/blob/main/docs/checkpoint_fault_injection.md).

A bounded **fake** single-process trainer proves checkpoint recovery on CPU. It
downloads no models, allocates no CUDA memory and starts no distributed job; CI
runs only this path.

## What it proves

- `checkpoint-N` trees are written through the same atomic no-replace directory
  publish used by eval bundles and split snapshots
  (`train/checkpoint_publish.py`: staging dir → refusal checks → no-replace rename → fsync).
- Incomplete trees are moved under `.agoge-quarantine/` with `quarantine_reason.json`.
- Resume selects the last complete checkpoint and reports `equivalent=true` only when
  optimizer, scheduler, global step, sampler position, RNG and usable adapter
  weights are all present. Sampler position comes from `agoge_resume.json`, not
  from `global_step * train_batch_size`.
- Injected faults: OOM, SIGINT/SIGTERM-equivalent interruption, short weight write,
  rename failure, final-adapter export failure. Cleanup keeps the last complete
  checkpoint plus the quarantine record and does not call `cleanup-run`.

```bash
uv run pytest tests/test_checkpoint_fault_harness.py -q
```

## Limits

Live `train-qlora` still lets Transformers write `checkpoint-N` in place; wiring the
atomic publisher into `SFTTrainer` is separate work. Multi-GPU is out of scope.

## Optional GPU evidence (never in CI)

On a trusted local GPU (see `docs/rtx5080_local_training.md`): start a canary QLoRA
job, interrupt it (SIGINT/SIGTERM or OOM) without retuning, then inspect with
`uv run agoge run-status adapters/<run_name> --format table`. `resume_ready` must be
`yes` only for a snapshot with usable trainer state. Keep the tree, `run-status`
JSON and quarantine reasons as the evidence pack.

Related: [Checkpoint Management & Resume Logic](4.4-Checkpoint-Management-Resume-Logic).

---

*Refreshed 2026-10-20 by Wiki Keeper (Grok Bot) from code at `main` @ [`d2f7e46`](https://github.com/rmems/agoge-forger/commit/d2f7e4651b00d8ff376f7e32cade3c92fd9fb7ee) (package `0.1.0`, Python `>=3.14`, through PRs #173, #174, and #179).*
