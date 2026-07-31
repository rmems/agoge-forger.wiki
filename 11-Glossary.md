<!-- DeepWiki source=rmems/agoge-forger branch=main locale=en commit=cc020b8b generated_at=2026-07-29T06:07:27.878146 -->

# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/agoge-forger/blob/main/README.md)
- [pyproject.toml](https://github.com/rmems/agoge-forger/blob/main/pyproject.toml)
- [rust-tools/Cargo.lock](https://github.com/rmems/agoge-forger/blob/main/rust-tools/Cargo.lock)
- [src/agoge_forger/artifacts/safetensors_io.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py)
- [src/agoge_forger/config.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py)
- [src/agoge_forger/manifests.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/manifests.py)
- [src/agoge_forger/providers/__init__.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/__init__.py)
- [src/agoge_forger/providers/chat_completions.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py)
- [src/agoge_forger/train/checkpoints.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/checkpoints.py)
- [src/agoge_forger/train/preflight.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py)
- [src/agoge_forger/train/trainer.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py)
- [tests/test_artifacts.py](https://github.com/rmems/agoge-forger/blob/main/tests/test_artifacts.py)
- [tests/test_checkpoints.py](https://github.com/rmems/agoge-forger/blob/main/tests/test_checkpoints.py)

</details>



This page provides definitions for codebase-specific terms, abbreviations, and domain concepts used throughout the `agoge-forger` project. It serves as a bridge between the high-level fine-tuning concepts and their specific implementations in the Python and Rust source code.

## Core Training Concepts

### LoRA (Low-Rank Adaptation)
A parameter-efficient fine-tuning (PEFT) technique that freezes the pre-trained model weights and injects trainable rank-decomposition matrices into each layer of the Transformer architecture.
*   **Implementation**: Configured via `LoraConfigModel` [src/agoge_forger/config.py:29-35](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py) and instantiated using the `peft` library [src/agoge_forger/train/trainer.py:62-69](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py).
*   **Key Parameters**: `lora_r` (rank), `lora_alpha` (scaling factor), and `target_modules` [src/agoge_forger/config.py:30-33](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py).

### QLoRA (Quantized LoRA)
An extension of LoRA that quantizes the pre-trained model to 4-bit precision (typically using the NormalFloat data type) to significantly reduce VRAM requirements while maintaining performance.
*   **Implementation**: Triggered by `load_in_4bit` which utilizes `QuantizationConfig` [src/agoge_forger/config.py:22-26](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py).
*   **Optimization**: Uses `prepare_model_for_kbit_training` to enable gradient checkpointing on quantized weights [src/agoge_forger/train/trainer.py:56-59](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py).

### Target Module Discovery
The process of identifying which internal layers of a model (e.g., `q_proj`, `v_proj`) should receive LoRA adapters.
*   **Modes**:
    *   `auto_common`: Automatically selects standard projection layers defined in `COMMON_LORA_TARGETS` if they exist in the model [src/agoge_forger/train/preflight.py:10, 149-156]().
    *   `discover_required`: Forces the user to provide targets but validates them against the model architecture [src/agoge_forger/train/preflight.py:174-177](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py).
    *   `explicit`: Strictly requires that every listed module exists in the model, or training will fail [src/agoge_forger/train/preflight.py:165-167](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py).

### Preflight Validation
A set of heuristic checks performed before model loading to prevent common failure modes like Out-Of-Memory (OOM) errors or disk exhaustion.
*   **Implementation**: Found in `src/agoge_forger/train/preflight.py` [src/agoge_forger/train/preflight.py:1-190](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py).
*   **Risk Heuristics**: Warns if training on $\le$ 16.5GB VRAM without 4-bit quantization or if `max_seq_length` is too high [src/agoge_forger/train/preflight.py:41-56](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py).
*   **Disk Pressure**: Monitors output directories and cache roots (HF/Unsloth) to ensure sufficient space for checkpoints [src/agoge_forger/train/preflight.py:70-97](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py).

### Concept to Code Map: Training Pipeline
The following diagram illustrates how natural language training concepts map to specific classes and functions in the codebase.

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["Fine-tuning Config"]
        B["Hardware Check"]
        C["Model Quantization"]
        D["LoRA Adaptation"]
        E["Training Loop"]
    end

    subgraph "CodeEntitySpace"
        A -->|"Parsed by"| A1["load_config()"]
        B -->|"Executed by"| B1["check_cuda_available()"]
        B1 --> B2["get_gpu_report()"]
        B1 --> B3["estimate_training_risk()"]
        C -->|"Configured via"| C1["QuantizationConfig"]
        C1 --> C2["load_base_model()"]
        D -->|"Targets found by"| D1["validate_lora_targets_exist()"]
        D1 --> D2["LoraConfig"]
        E -->|"Managed by"| E1["SFTTrainer"]
    end

    A1["load_config (config.py)"]
    B1["check_cuda_available (preflight.py)"]
    B2["get_gpu_report (preflight.py)"]
    B3["estimate_training_risk (preflight.py)"]
    C1["QuantizationConfig (config.py)"]
    C2["load_base_model (models/load.py)"]
    D1["validate_lora_targets_exist (preflight.py)"]
    D2["LoraConfig (peft)"]
    E1["SFTTrainer (trl)"]
```
Sources: [src/agoge_forger/config.py:59-126](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py), [src/agoge_forger/train/preflight.py:13-57, 170-190](), [src/agoge_forger/train/trainer.py:41-49, 104-134]()

---

## Data & Artifacts

### Checkpoint Hygiene
The logic for managing trainer snapshots (`checkpoint-N` directories) to allow resuming and limiting disk growth.
*   **Validation**: `is_valid_checkpoint` checks for the presence of `trainer_state.json` and a valid adapter [src/agoge_forger/train/checkpoints.py:54-68](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/checkpoints.py).
*   **Resumption**: `resolve_resume_checkpoint` finds the latest valid snapshot if `resume_from_latest_checkpoint` is enabled [src/agoge_forger/train/checkpoints.py:100-121](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/checkpoints.py).

### Safetensors
A modern, secure format for storing tensors that prevents arbitrary code execution and allows for faster loading via memory mapping.
*   **Enforcement**: The system blocks legacy `.bin` or `.pt` files (defined in `UNSAFE_WEIGHT_PATTERNS`) by default [src/agoge_forger/artifacts/safetensors_io.py:15-19, 50-65]().
*   **Inspection**: The `inspect_safetensors_file` function extracts metadata and tensor shapes without loading full weights [src/agoge_forger/artifacts/safetensors_io.py:22-39](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py).

### Artifact Index
A manifest file (`artifact_index.json`) generated after every run to track output files, their sizes, and SHA256 checksums.
*   **Implementation**: `write_artifact_index` [src/agoge_forger/artifacts/safetensors_io.py:79-98](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py).

### Run Manifest
A comprehensive JSON file containing the full experiment state, including git commit hash, hardware report, configuration, and dataset metrics.
*   **Implementation**: `write_run_manifest` [src/agoge_forger/manifests.py:25-62](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/manifests.py).

### Concept to Code Map: Data Flow
The following diagram shows the transition of data from raw files to trained artifacts.

```mermaid
graph LR
    subgraph "NaturalLanguageSpace"
        Data["Raw JSONL Data"]
        Model["Base Model"]
        Output["Trained Adapter"]
    end

    subgraph "CodeEntitySpace"
        Data -->|"Processed by"| P1["load_jsonl_dataset()"]
        Model -->|"Loaded by"| M1["load_base_model()"]
        M1 -->|"Trained via"| T1["run_training()"]
        T1 -->|"Saves"| O1["trainer.model.save_pretrained()"]
        O1 -->|"Indexed by"| O2["write_artifact_index()"]
        T1 -->|"Manifest"| O3["write_run_manifest()"]
    end

    P1["load_jsonl_dataset (datasets.py)"]
    M1["load_base_model (models/load.py)"]
    T1["run_training (train/trainer.py)"]
    O1["save_pretrained (peft/transformers)"]
    O2["write_artifact_index (safetensors_io.py)"]
    O3["write_run_manifest (manifests.py)"]
```
Sources: [src/agoge_forger/train/trainer.py:74-134](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py), [src/agoge_forger/artifacts/safetensors_io.py:79-98](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py), [src/agoge_forger/manifests.py:25-62](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/manifests.py)

---

## Inference & Evaluation

### ChatCompletionsClient
A standardized interface for interacting with LLM providers (local or remote) using the OpenAI-compatible Chat Completions API.
*   **Implementation**: Defined in `ChatCompletionsClient` within the provider subsystem [src/agoge_forger/providers/chat_completions.py:64-153](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py).
*   **Contracts**: Uses `InferenceResult` to capture results including latency, tokens, and reasoning text [src/agoge_forger/providers/chat_completions.py:36-58](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py).

## Abbreviations Table

| Abbreviation | Full Term | Context in Agoge-Forger |
| :--- | :--- | :--- |
| **BF16** | BFloat16 | 16-bit floating point format optimized for deep learning; checked via `torch.cuda.is_bf16_supported()` [src/agoge_forger/train/preflight.py:32](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py). |
| **NF4** | NormalFloat 4-bit | The default quantization type for QLoRA [src/agoge_forger/config.py:24](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py). |
| **PEFT** | Parameter-Efficient Fine-Tuning | The underlying library and methodology used for LoRA/QLoRA [src/agoge_forger/train/trainer.py:4, 69](). |
| **SFT** | Supervised Fine-Tuning | The primary training method used by the `SFTTrainer` [src/agoge_forger/train/trainer.py:6, 42](). |
| **TTFT** | Time To First Token | A latency metric measured in streaming inference responses [src/agoge_forger/providers/chat_completions.py:49](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py). |
| **VRAM** | Video RAM | GPU memory monitored during training and reported in preflight [src/agoge_forger/train/preflight.py:30-31](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py), [src/agoge_forger/train/trainer.py:86-87](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py). |

Sources: [src/agoge_forger/config.py:24](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py), [src/agoge_forger/train/preflight.py:30-32](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py), [src/agoge_forger/train/trainer.py:4-6, 42, 69, 86-87](), [src/agoge_forger/providers/chat_completions.py:36-58](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py)

---

*Last updated: 2026-07-30*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7c145871` (main @ 0.1.0)*
*DeepWiki commit: `cc020b8b` · generated 2026-07-29T06:07:27.878146*
