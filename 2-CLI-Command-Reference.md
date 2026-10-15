
# CLI & Command Reference

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/agoge_forger/cli.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py)

</details>



The `agoge` command-line interface (CLI) is the primary entry point for interacting with the Agoge Forger toolkit. Built using the `typer` library, it provides a unified interface for environment validation, model inspection, fine-tuning execution, evaluation, serving, and run lifecycle management. Console script: `agoge = "agoge_forger.cli:app"` [pyproject.toml:35-36](https://github.com/rmems/agoge-forger/blob/main/pyproject.toml).

### Command layout (post-#130)

`cli.py` stayed a single 661-line file holding sixteen unrelated commands until
it breached the file-size gate (#130, #126 → reverted → relanded as #130 on
2026-09-09). The commands now live in `_cli_*` modules **grouped by
responsibility**, each decorating the shared `app` in
`src/agoge_forger/_cli_app.py`; no command name or invocation changed
[src/agoge_forger/cli.py:1-40](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py).

| Module | Commands |
| :--- | :--- |
| `_cli_env.py` | `check-torch`, `inspect-model`, `model-metadata`, `inspect-lora-targets`, `inspect-safetensors` |
| `_cli_train.py` | `train-qlora`, `train-lora` |
| `_cli_export.py` | `smoke-eval`, `merge-adapter`, `export-final-model` |
| `_cli_eval.py` | `g0-held-out-eval`, `held-out-eval` |
| `_cli_release.py` | `verify-bundle` |
| `_cli_runs.py` | `run-status`, `cleanup-run` |
| `_cli_data.py` | `dataset-stats`, `freeze-split`, `compose-mixture` |
| `_cli_consumer.py` | `consumer-contract` |
| `_cli_serving.py` | `serve-vllm`, `smoke-vllm` |

#### System & Backend Validation
These commands verify that the local environment is correctly configured for deep learning workloads, specifically checking for GPU availability and backend library integrity.
*   `agoge check-torch`: Validates PyTorch and CUDA availability [_cli_env.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/_cli_env.py).

> Removed 2026-09-02 (#113): `check-jax` and the Rust `agoge-cli` utilities
> were part of the lanes narrowed away with the PyTorch-core scope change.
> `check-env` no longer exists — `check-torch` is the single environment gate.

For details, see [Environment & Hardware Validation Commands](2.1-Environment-Hardware-Validation-Commands).

#### Model Inspection & Discovery
Before starting a training run, these commands allow users to probe model architectures and identify valid layers for Parameter-Efficient Fine-Tuning (PEFT).
*   `agoge inspect-model`: Performs a full inspection, typically requiring weight loading.
*   `agoge model-metadata`: Fetches configuration metadata without loading heavy weight files.
*   `agoge inspect-lora-targets`: Scans the model to suggest valid target modules for LoRA.
*   `agoge inspect-safetensors`: Views the header and metadata of a `.safetensors` file.

For details, see [Model Inspection Commands](2.2-Model-Inspection-Commands).

#### Training, Evaluation & Artifacts
The core workflow commands for executing SFT (Supervised Fine-Tuning) and managing the resulting adapters.
*   `agoge train-qlora` / `train-lora`: Executes the training pipeline based on a YAML config. Both accept `--run-id` and an opt-in `--profile-window` (e.g. `train:1-2`) for bounded torch.profiler windows (#147); see [Telemetry & CUDA Profile Windows](13-Telemetry-CUDA-Profile-Windows).
*   `agoge smoke-eval`: Runs a standardized inference test on a trained adapter, enforcing safety checks.
*   `agoge merge-adapter`: Fuses a PEFT adapter back into the base model weights.
*   `agoge export-final-model`: Exports a merged model from the latest valid checkpoint or adapter.
*   `agoge g0-held-out-eval`: Base-only generation on the frozen held-out split **before** SFT exists, under a pre-registered experiment contract (#154). See [G0 Eval & Experiment Reports](16-G0-Eval-and-Experiment-Reports).
*   `agoge held-out-eval`: Executable base-vs-SFT canary harness against a frozen held-out split (#140).
*   `agoge verify-bundle`: Offline verification of a reproducibility bundle; `--format json|table`, exit 0 only on `pass` (#148). See [Reproducibility Bundles](12-Reproducibility-Bundles).
*   `agoge run-status`: Reports resume/export readiness for a training run directory (#96).
*   `agoge cleanup-run`: Reclaims space from post-export checkpoint artifacts (#124).

For details, see [Training, Evaluation & Export Commands](2.3-Training-Evaluation-Export-Commands).

#### Data & Consumer Contracts
*   `agoge dataset-stats`: Analyzes token distributions in a JSONL dataset.
*   `agoge freeze-split`: Materializes a frozen, reproducible train/eval split with a paired evaluation contract (#123).
*   `agoge compose-mixture`: Composes frozen splits under an exact accepted-token budget into a new immutable mixture snapshot (#150). See [Mixture Composer](14-Mixture-Composer).
*   `agoge consumer-contract`: Parses sample derivatives through the current dataset parser *without training* — a parser gate for operation-prometheus consumers (#151).

For details, see the [Dataset](5-Dataset-Ingestion-Preprocessing) and [Artifacts](6-Artifacts-Safety-Run-Manifests) sections.

#### vLLM Serving
*   `agoge serve-vllm`: Serves a model (base HF ID, merged safetensors dir, or PEFT adapter + base) through vLLM's OpenAI-compatible server (#73).
*   `agoge smoke-vllm`: Compatibility smoke test against a running OpenAI-compatible endpoint, backed by the vLLM model-compatibility matrix (#74). See [docs/vllm_model_compatibility.md](https://github.com/rmems/agoge-forger/blob/main/docs/vllm_model_compatibility.md).

### Command Structure & Entry Point

The shared `typer.Typer` instance lives in `src/agoge_forger/_cli_app.py`;
`cli.py` is a thin registration file importing the nine `_cli_*` modules
(#130; `_cli_release` added in #148) [src/agoge_forger/cli.py:1-40](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py),
[src/agoge_forger/_cli_app.py:1-30](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/_cli_app.py).
A common failure boundary (`exit_on_error`) turns filesystem/path errors into
exit 1 with a logged message rather than a raw traceback
[src/agoge_forger/_cli_app.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/_cli_app.py).

**CLI Mapping Logic**

```mermaid
graph TD
    subgraph "CLI_Entry [cli.py -> _cli_app.py]"
        CLI["typer.Typer (shared app)"]
    end

    subgraph "Command_Modules"
        E["check_torch [_cli_env]"]
        T["train_qlora / train_lora [_cli_train]"]
        X["smoke_eval / merge_adapter / export_final_model [_cli_export]"]
        EV["held_out_eval [_cli_eval]"]
        R["run_status / cleanup_run [_cli_runs]"]
        D["dataset_stats / freeze_split [_cli_data]"]
        C["consumer_contract [_cli_consumer]"]
        S["serve_vllm / smoke_vllm [_cli_serving]"]
    end

    CLI --> E
    CLI --> T
    CLI --> X
    CLI --> EV
    CLI --> R
    CLI --> D
    CLI --> C
    CLI --> S
```

**Command Execution Flow**

```mermaid
graph LR
    User["User Command"] --> Typer["typer.Typer (shared app)"]
    Typer --> PathSafety["resolve_existing_path (path_safety.py)"]
    PathSafety --> SafetyCheck["assert_no_unsafe_weight_bins (safetensors_io.py)"]
    SafetyCheck --> Implementation["Internal Logic (train/eval/export/serve)"]
```

Sources: [src/agoge_forger/cli.py:1-40](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py), [src/agoge_forger/_cli_app.py:1-30](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/_cli_app.py), [src/agoge_forger/path_safety.py:1-20](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/path_safety.py), [src/agoge_forger/artifacts/safetensors_io.py:5-10](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py)

### Global Options and Help
Every command supports the `--help` flag, which provides specific information about required arguments and optional flags. For example, `agoge train-qlora --help` will detail the expected path to the YAML configuration [src/agoge_forger/_cli_train.py:24-32](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/_cli_train.py).

**Common Parameters**
| Parameter | CLI Flag | Purpose |
| :--- | :--- | :--- |
| Model ID | `--model-id` | Hugging Face Hub ID or local path [src/agoge_forger/_cli_env.py:28](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/_cli_env.py) |
| Config Path | `--config` | Path to a `.yaml` file for training [src/agoge_forger/_cli_train.py:24-32](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/_cli_train.py) |
| Trust Remote Code | `--trust-remote-code` | Boolean to allow custom model code [src/agoge_forger/_cli_env.py:29](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/_cli_env.py) |
| Adapter Path | `--adapter-path` | Path to a saved PEFT adapter directory [src/agoge_forger/_cli_export.py:24](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/_cli_export.py) |
| Allow Unsafe | `--allow-unsafe-serialization` | Bypass `.safetensors` enforcement [src/agoge_forger/_cli_export.py:26](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/_cli_export.py) |

Sources: [src/agoge_forger/cli.py:1-40](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py)

---

*Refreshed 2026-10-14 by Wiki Keeper (Grok Bot) from code at `main` @ [`6a057f2`](https://github.com/rmems/agoge-forger/commit/6a057f28d357e3aba329add2cadb15ace3291319) (package `0.1.0`, Python `>=3.14`, through PR #178).*
