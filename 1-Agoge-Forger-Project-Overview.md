<!-- DeepWiki source=rmems/agoge-forger branch=main locale=en commit=cc020b8b generated_at=2026-07-29T06:07:27.878146 -->

# Agoge Forger — Project Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/agoge-forger/blob/main/README.md)
- [pyproject.toml](https://github.com/rmems/agoge-forger/blob/main/pyproject.toml)
- [src/agoge_forger/__init__.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/__init__.py)
- [src/agoge_forger/providers/__init__.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/__init__.py)
- [src/agoge_forger/providers/chat_completions.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py)

</details>



Agoge Forger is a Python/PyTorch training, evaluation, and release project for reproducible SFT, evaluation, checkpoints, experiment manifests, and Hugging Face model releases [README.md:1-4](https://github.com/rmems/agoge-forger/blob/main/README.md), [AGENTS.md:3](https://github.com/rmems/agoge-forger/blob/main/AGENTS.md).

> **Scope change (2026-09-02, #113):** Agoge was **narrowed to the PyTorch
> core**. The Julia lanes and `rust-tools/` were removed (including the
> Julia/Rust smoke-test workflows); the `cuda/` directory is now a stub that
> points at `rmems/blackwell-kernel-lab` (#139). Pages documenting the removed
> lanes are marked historical. Cloud-capable Terraform scaffolds were removed
> with the same narrowing.

## Philosophy & Core Principles

The project is built around the following technical pillars:
*   **Local-First Optimization**: Default configurations are tuned for consumer hardware, specifically targeting the **RTX 5080 16GB** profile using QLoRA (NF4, double quantization) and sequence lengths of 2048 [README.md:10-11](https://github.com/rmems/agoge-forger/blob/main/README.md).
*   **Safety & Security**: The forge enforces strict safety guarantees, including mandatory **Safetensors** usage, blocking unsafe `.bin` or `.pt` files, and validating LoRA target modules against model graphs before execution [README.md:80-84](https://github.com/rmems/agoge-forger/blob/main/README.md).
*   **Reproducibility**: Every training run generates a comprehensive `manifest.json` capturing the exact Git state, environment versions, tokenizer metadata, and GPU telemetry [README.md:86](https://github.com/rmems/agoge-forger/blob/main/README.md).
*   **Transparency**: Users can inspect model architecture metadata and LoRA target candidates without downloading large weight files using `agoge model-metadata` [README.md:87](https://github.com/rmems/agoge-forger/blob/main/README.md).

Sources: [README.md:5-12](https://github.com/rmems/agoge-forger/blob/main/README.md), [README.md:78-89](https://github.com/rmems/agoge-forger/blob/main/README.md)

## Repository Layout

The repository is the **Python/PyTorch core** of the forge (post-#113).

| Directory | Purpose |
| :--- | :--- |
| `src/agoge_forger/` | Python source: CLI (`_cli_*` modules grouped by responsibility), trainers, eval, export, serving, run status, split/frozen-split contracts. |
| `configs/` | Pydantic-validated YAML configuration files for different hardware and models. |
| `cuda/` | **Stub** — agoge-forger owns no first-party CUDA tree; custom kernels and GPU measurement live in `rmems/blackwell-kernel-lab` (#139). |
| `docs/` | Operator docs: artifact contracts, vLLM compatibility matrix, RTX 5080 training notes, frozen-split contracts. |
| `tests/` | Test suite for configuration, datasets, training logic, contracts. |

Sources: [README.md:72-73](https://github.com/rmems/agoge-forger/blob/main/README.md), [pyproject.toml:29-36](https://github.com/rmems/agoge-forger/blob/main/pyproject.toml)

## Major Subsystems Relationship

The following diagram illustrates how the core Python subsystems interact to transform raw data and configurations into trained adapters.

### Training Pipeline Flow
```mermaid
graph TD
    subgraph "Configuration_Space"
        A["YAML Config File"] --> B["ExperimentConfig"]
    end

    subgraph "Data_Space"
        C["JSONL Datasets"] --> D["load_jsonl_dataset()"]
        D --> E["normalize_row()"]
    end

    subgraph "Core_Training_Engine"
        B --> F["preflight_check()"]
        E --> G["SFTTrainer_Loop"]
        F --> G
        G --> H["write_run_manifest()"]
        G --> I["write_artifact_index()"]
    end

    subgraph "Output_Space"
        I --> J[".safetensors Adapters"]
        H --> K["manifest.json"]
    end
```
Sources: [README.md:83-86](https://github.com/rmems/agoge-forger/blob/main/README.md), [pyproject.toml:12-27](https://github.com/rmems/agoge-forger/blob/main/pyproject.toml)

## Code Entity Map: CLI to Implementation

This diagram maps the high-level `agoge` CLI commands defined in the project entry point to the underlying code entities responsible for execution.

### CLI Mapping
```mermaid
graph LR
    subgraph "CLI_Entrypoint"
        CLI["agoge_forger.cli:app"]
    end

    subgraph "Validation_and_Inspection"
        CLI --> |"check-torch"| CT["check_torch_env()"]
        CLI --> |"inspect-model"| IM["inspect_model_architecture()"]
        CLI --> |"model-metadata"| MM["get_model_metadata()"]
    end

    subgraph "Training_Operations"
        CLI --> |"train-qlora"| TQ["train_qlora()"]
        CLI --> |"train-lora"| TL["train_lora()"]
    end

    subgraph "Export_and_Eval"
        CLI --> |"merge-adapter"| MA["merge_adapter()"]
        CLI --> |"smoke-eval"| SE["run_smoke_eval()"]
        CLI --> |"export-final-model"| EF["export_final_model()"]
    end
```
Sources: [pyproject.toml:35-36](https://github.com/rmems/agoge-forger/blob/main/pyproject.toml), [README.md:13-71](https://github.com/rmems/agoge-forger/blob/main/README.md)

## Inference & Evaluation Subsystem

The forge includes a dedicated provider layer for interacting with LLM APIs, used primarily for smoke testing and evaluation of trained adapters.

### Inference Provider Mapping
```mermaid
graph TD
    subgraph "Provider_Logic"
        P1["ChatCompletionsConfig"] --> P2["ChatCompletionsClient"]
        P2 --> |"chat()"| P3["_chat_streaming()"]
        P2 --> |"chat()"| P4["_chat_non_streaming()"]
        P3 --> P5["InferenceResult"]
        P4 --> P5
    end

    subgraph "Data_Entities"
        P5 --> |"to_json()"| D1["InferenceResult_JSON"]
        P2 --> |"save_raw()"| D2["raw_response_path"]
    end
```
Sources: [src/agoge_forger/providers/chat_completions.py:15-183](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py), [src/agoge_forger/providers/__init__.py:1-11](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/__init__.py)

## Detailed Documentation Sections

For deeper technical details on specific subsystems, refer to the following child pages:

### [Getting Started & Quickstart](1.1-Getting-Started-Quickstart)
Step-by-step guide for setting up the environment using `make setup`, validating hardware with `agoge check-torch`, and executing the initial smoke tests [README.md:13-40](https://github.com/rmems/agoge-forger/blob/main/README.md).

### [Project Configuration & Dependencies](1.2-Project-Configuration-Dependencies)
Explains the `pyproject.toml` structure, including optional dependency groups for `jax`, `dev`, and `cuda`, and the project's dependency management strategy using `uv` or `pip` [pyproject.toml:1-33](https://github.com/rmems/agoge-forger/blob/main/pyproject.toml).

### [3. Configuration System](#)
Details the Pydantic-based schema (`ExperimentConfig`) and the YAML loading pipeline that prevents "hallucinated" configurations by validating `target_modules` against model graphs [README.md:81-82](https://github.com/rmems/agoge-forger/blob/main/README.md).

### [4. Training Pipeline](#)
Covers the end-to-end SFT pipeline, including preflight VRAM risk estimation, checkpoint resumption logic (`resume_from_latest_checkpoint`), and the LoRA/QLoRA training entry points [README.md:46-60](https://github.com/rmems/agoge-forger/blob/main/README.md).

### [6. Artifacts & Safety](#)
Technical documentation on the `artifact_index.json` generation, `safetensors` enforcement, and reproducibility manifests containing SHA256 hashes [README.md:83-85](https://github.com/rmems/agoge-forger/blob/main/README.md).

### [7. Inference Providers](#)
Documentation for the `ChatCompletionsClient` and `InferenceResult` used for targeting local vLLM and OpenAI-compatible endpoints during evaluation [src/agoge_forger/providers/chat_completions.py:35-64](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py).

### [8. Optional Backends & Extensions](#)
Details on the C++/CUDA extension loader, Rust workspace utilities (e.g., `agoge-cli` for JSONL validation), and the stubbed JAX backend for future research [README.md:7-9](https://github.com/rmems/agoge-forger/blob/main/README.md).

---

*Last updated: 2026-09-16*
*Updated by: KAI (Muse) — wiki refresh 2026-09-16*
*Package tip reference: `e126142` (main @ 0.1.0)*
*DeepWiki commit: `cc020b8b` · generated 2026-07-29T06:07:27.878146*
