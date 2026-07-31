<!-- DeepWiki source=rmems/agoge-forger branch=main locale=en commit=cc020b8b generated_at=2026-07-29T06:07:27.878146 -->

# CLI & Command Reference

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/agoge_forger/cli.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py)

</details>



The `agoge` command-line interface (CLI) is the primary entry point for interacting with the Agoge Forger toolkit. Built using the `typer` library [src/agoge_forger/cli.py:3](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py), it provides a unified interface for environment validation, model inspection, fine-tuning execution, and artifact management.

### Command Hierarchy Overview

The CLI is organized into several functional groups. Most commands that involve model manipulation or training require a Hugging Face model ID or a path to a local YAML configuration file.

#### System & Backend Validation
These commands verify that the local environment is correctly configured for deep learning workloads, specifically checking for GPU availability and backend library integrity.
*   `agoge check-env`: Runs all available backend checks [src/agoge_forger/cli.py:25-29](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py).
*   `agoge check-torch`: Validates PyTorch and CUDA availability [src/agoge_forger/cli.py:32-36](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py).
*   `agoge check-jax`: Validates JAX and accelerator detection [src/agoge_forger/cli.py:38-41](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py).

For details, see [Environment & Hardware Validation Commands](2.1-Environment-Hardware-Validation-Commands).

#### Model Inspection & Discovery
Before starting a training run, these commands allow users to probe model architectures and identify valid layers for Parameter-Efficient Fine-Tuning (PEFT).
*   `agoge inspect-model`: Performs a full inspection, typically requiring weight loading [src/agoge_forger/cli.py:44-50](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py).
*   `agoge model-metadata`: Fetches configuration metadata without loading heavy weight files [src/agoge_forger/cli.py:53-61](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py).
*   `agoge inspect-lora-targets`: Scans the model to suggest valid target modules for LoRA [src/agoge_forger/cli.py:63-70](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py).

For details, see [Model Inspection Commands](2.2-Model-Inspection-Commands).

#### Training, Evaluation & Artifacts
The core workflow commands for executing SFT (Supervised Fine-Tuning) and managing the resulting adapters.
*   `agoge train-qlora` / `train-lora`: Executes the training pipeline based on a YAML config [src/agoge_forger/cli.py:73-84](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py).
*   `agoge smoke-eval`: Runs a standardized inference test on a trained adapter, enforcing safety checks [src/agoge_forger/cli.py:87-112](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py).
*   `agoge merge-adapter`: Fuses a PEFT adapter back into the base model weights [src/agoge_forger/cli.py:115-147](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py).
*   `agoge export-final-model`: Exports a merged model from the latest valid checkpoint or adapter [src/agoge_forger/cli.py:150-180](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py).
*   `agoge dataset-stats`: Analyzes token distributions in a JSONL dataset [src/agoge_forger/cli.py:189-197](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py).
*   `agoge inspect-safetensors`: Views the header and metadata of a `.safetensors` file [src/agoge_forger/cli.py:183-186](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py).

For details, see [Training, Evaluation & Export Commands](2.3-Training-Evaluation-Export-Commands).

### Command Structure & Entry Point

The CLI entry point is defined in `src/agoge_forger/cli.py` where the `typer.Typer` instance is initialized [src/agoge_forger/cli.py:22](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py). It maps natural language commands to internal module functions.

**CLI Mapping Logic**

```mermaid
graph TD
    subgraph "CLI_Entry [src/agoge_forger/cli.py]"
        CLI["typer.Typer"]
    end

    subgraph "Logic_Providers"
        B_Torch["check_torch_env [src/agoge_forger/backends/torch_backend.py]"]
        M_Insp["_inspect_model [src/agoge_forger/models/inspect.py]"]
        M_Meta["get_model_config_metadata [src/agoge_forger/models/metadata.py]"]
        T_QLoRA["_train_qlora [src/agoge_forger/train/qlora.py]"]
        E_Merge["_merge_adapter [src/agoge_forger/export/merge_adapter.py]"]
        A_Safe["inspect_safetensors_file [src/agoge_forger/artifacts/safetensors_io.py]"]
    end

    CLI -- "check-torch" --> B_Torch
    CLI -- "model-metadata" --> M_Meta
    CLI -- "inspect-model" --> M_Insp
    CLI -- "train-qlora" --> T_QLoRA
    CLI -- "merge-adapter" --> E_Merge
    CLI -- "inspect-safetensors" --> A_Safe
```

**Command Execution Flow**

```mermaid
graph LR
    User["User Command"] --> Typer["typer.Typer (cli.py)"]
    Typer --> PathSafety["resolve_existing_path (path_safety.py)"]
    PathSafety --> SafetyCheck["assert_no_unsafe_weight_bins (safetensors_io.py)"]
    SafetyCheck --> Implementation["Internal Logic (train/eval/export)"]
```

Sources: [src/agoge_forger/cli.py:1-197](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py), [src/agoge_forger/path_safety.py:1-20](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/path_safety.py), [src/agoge_forger/artifacts/safetensors_io.py:5-10](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py)

### Global Options and Help
Every command supports the `--help` flag, which provides specific information about required arguments and optional flags. For example, `agoge train-qlora --help` will detail the expected path to the YAML configuration [src/agoge_forger/cli.py:74](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py).

**Common Parameters**
| Parameter | CLI Flag | Purpose |
| :--- | :--- | :--- |
| Model ID | `--model-id` | Hugging Face Hub ID or local path [src/agoge_forger/cli.py:46](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py) |
| Config Path | `--config` | Path to a `.yaml` file for training [src/agoge_forger/cli.py:74](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py) |
| Trust Remote Code | `--trust-remote-code` | Boolean to allow custom model code [src/agoge_forger/cli.py:47](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py) |
| Adapter Path | `--adapter-path` | Path to a saved PEFT adapter directory [src/agoge_forger/cli.py:89](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py) |
| Allow Unsafe | `--allow-unsafe-serialization` | Bypass `.safetensors` enforcement [src/agoge_forger/cli.py:91](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py) |

Sources: [src/agoge_forger/cli.py:22-197](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/cli.py)

---

*Last updated: 2026-07-30*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7c145871` (main @ 0.1.0)*
*DeepWiki commit: `cc020b8b` · generated 2026-07-29T06:07:27.878146*
