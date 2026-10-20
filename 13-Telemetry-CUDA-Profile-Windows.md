# Telemetry & CUDA Profile Windows

Added in PR #147 (`src/agoge_forger/telemetry/`, `src/agoge_forger/profile_window.py`).
Docs: [`docs/cuda_profiling_windows.md`](https://github.com/rmems/agoge-forger/blob/main/docs/cuda_profiling_windows.md),
[`docs/contracts/f0_correlation_markers.md`](https://github.com/rmems/agoge-forger/blob/main/docs/contracts/f0_correlation_markers.md).

Profiling is **opt-in**. Ordinary training never starts a profiler. Custom CUDA
kernels, Nsight recipes and CUPTI collectors belong to
[rmems/blackwell-kernel-lab](https://github.com/rmems/blackwell-kernel-lab) (BKL);
Agoge only emits markers, accepts a window request, and optionally runs
`torch.profiler` for that window.

## Flow

```mermaid
flowchart LR
    CFG["ExperimentConfig.telemetry<br/>run_id · emit_markers · profile_window"] --> OV["overlay_cli_telemetry()<br/>--run-id / --profile-window"]
    ENV["AGOGE_RUN_ID<br/>AGOGE_PROFILE_WINDOW=train:1-1<br/>AGOGE_PROFILE_BACKEND"] --> OV
    OV --> SESS["telemetry session + trainer callback"]
    SESS --> MK["runs/&lt;run&gt;/telemetry/agoge-markers.jsonl"]
    SESS --> REQ["profile-window-request.json (every run)"]
    SESS -->|window enabled| TP["torch.profiler for steps start..end"]
    TP --> PW["profile-window.json<br/>kernel families, p50/p95, overhead"]
    MK --> JOIN["join with BKL GPU JSONL<br/>agoge_run_id + profile_window_id"]
    PW --> JOIN
```

## Configuration

`TelemetryConfig` (in `config.py`): `run_id: str | None`, `emit_markers: bool = True`,
`profile_window: ProfileWindowConfig`.

`ProfileWindowConfig` (`extra="forbid"`): `enabled=False`, `phase="train"` (only
`train` is accepted), `start_step=1`, `end_step=2` (both >= 1, end >= start),
`backend="torch"`.

CLI: `agoge train-qlora` / `train-lora` take `--run-id` and `--profile-window` (e.g. `train:1-2`); env vars `AGOGE_RUN_ID`, `AGOGE_PROFILE_WINDOW`,
`AGOGE_PROFILE_BACKEND` are also read (`telemetry/window.py`).

```bash
export AGOGE_RUN_ID=run_minicpm5_profile_$(date -u +%Y%m%dT%H%M%SZ)
export AGOGE_PROFILE_WINDOW=train:1-1
uv run agoge train-qlora --config configs/minicpm5_canary.yaml
```

## Artifacts (under gitignored `runs/<run_name>/telemetry/`)

| File | When |
|------|------|
| `agoge-markers.jsonl` | Marker emission on (`schema_version: bkl.f0_correlation.v1`, `agoge_run_id`, host, GPU identity or nulls, `timestamp_utc`, `monotonic_ns`) |
| `profile-window-request.json` | Every run; records the request and unsupported backends |
| `profile-window.json` | Only when a window is enabled; compact summary, no chrome traces |

Marker write failures are logged and never abort training. `manifest.json`
`metrics.telemetry` only points at artifacts the session actually published.

## Backends

| Backend | Agoge behavior |
|---------|----------------|
| `torch` | Used when a window is requested (default) |
| `nsight_systems`, `nsight_compute`, `cupti` | Recorded as `unsupported`; never invoked from this repo |

`profile-window.json` keeps kernel names/families (attention, GEMM, transfer,
sync, allocator, other), duration p50/p95/sum, sync and H2D/D2H evidence, and an
`overhead` block: profiled vs unprofiled step means and ratio when both exist,
otherwise `status: unavailable` (never a ratio of 0).
`telemetry.overhead.measure_torch_profiler_overhead` is a CPU microbenchmark for CI only.

Tests: `tests/test_telemetry_*.py` (8 files) and fixtures in `tests/fixtures/f0-correlation/`.

---

*Refreshed 2026-10-20 by Wiki Keeper (Grok Bot) from code at `main` @ [`d2f7e46`](https://github.com/rmems/agoge-forger/commit/d2f7e4651b00d8ff376f7e32cade3c92fd9fb7ee) (package `0.1.0`, Python `>=3.14`, through PRs #173, #174, and #179).*
