<!-- DeepWiki source=rmems/agoge-forger branch=main locale=en commit=cc020b8b generated_at=2026-07-29T06:07:27.878146 -->

# Artifacts, Safety & Run Manifests

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/artifacts_and_safetensors.md](https://github.com/rmems/agoge-forger/blob/main/docs/artifacts_and_safetensors.md)
- [docs/lora_target_discovery.md](https://github.com/rmems/agoge-forger/blob/main/docs/lora_target_discovery.md)
- [docs/model_config_validation.md](https://github.com/rmems/agoge-forger/blob/main/docs/model_config_validation.md)
- [docs/rtx5080_local_training.md](https://github.com/rmems/agoge-forger/blob/main/docs/rtx5080_local_training.md)
- [src/agoge_forger/artifacts/safetensors_io.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py)
- [src/agoge_forger/manifests.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/manifests.py)
- [src/agoge_forger/train/trainer.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py)
- [tests/test_artifacts.py](https://github.com/rmems/agoge-forger/blob/main/tests/test_artifacts.py)

</details>



This page provides a high-level overview of the artifact lifecycle in `agoge-forger`. To ensure reproducibility and security, the system enforces strict serialization standards, generates comprehensive run manifests, and indexes all output files with cryptographic checksums.

### Artifact Lifecycle Overview

The artifact lifecycle begins at the conclusion of a training or merging operation. The system transitions from in-memory model states to persisted files on disk, applying security checks and metadata generation at each step.

1.  **Serialization**: Models and adapters are saved exclusively in `safetensors` format by default [src/agoge_forger/train/trainer.py:75-78](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py).
2.  **Safety Enforcement**: The system scans the output directory to ensure no unsafe pickle-based binaries (e.g., `.bin`, `.pt`, `.ckpt`) were created [src/agoge_forger/train/trainer.py:80-81](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py).
3.  **Manifest Generation**: A `manifest.json` is produced, capturing the environment, git state, and configuration [src/agoge_forger/manifests.py:25-62](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/manifests.py).
4.  **Indexing**: An `artifact_index.json` is generated, listing every file with its size and SHA-256 hash [src/agoge_forger/artifacts/safetensors_io.py:79-98](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py).

#### Artifact Generation Flow
The following diagram illustrates how the codebase manages the transition from training/merging to finalized artifacts.

**Model Serialization & Safety Flow**
```mermaid
graph TD
    subgraph "Training Logic [src/agoge_forger/train/trainer.py]"
        RT["run_training()"] --> FT["_finalize_training_run()"]
        FT --> STP["trainer.model.save_pretrained()"]
    end

    subgraph "Safety & Indexing [src/agoge_forger/artifacts/safetensors_io.py]"
        FT --> ANS["assert_no_unsafe_weight_bins()"]
        FT --> WAI["write_artifact_index()"]
        WAI --> S256["sha256_file()"]
    end

    subgraph "Manifesting [src/agoge_forger/manifests.py]"
        FT --> WRM["write_run_manifest()"]
        WRM --> GGI["get_git_info()"]
    end

    S256 --> DIR[("Artifact Directory")]
    GGI --> DIR
    DIR --> IDX["artifact_index.json"]
    DIR --> MAN["manifest.json"]
    DIR --> SF["*.safetensors"]
```
Sources: [src/agoge_forger/train/trainer.py:74-101](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py), [src/agoge_forger/artifacts/safetensors_io.py:79-98](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py), [src/agoge_forger/manifests.py:25-62](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/manifests.py)

---

### Safetensors & Security Enforcement

`agoge-forger` prioritizes security by mandating the use of the `safetensors` format. Unlike traditional PyTorch checkpoints which use `pickle`, `safetensors` prevents arbitrary code execution during model loading [docs/artifacts_and_safetensors.md:3-9](https://github.com/rmems/agoge-forger/blob/main/docs/artifacts_and_safetensors.md).

The system utilizes `assert_no_unsafe_weight_bins()` [src/agoge_forger/artifacts/safetensors_io.py:50-65](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py) to verify that no legacy files like `pytorch_model.bin`, `adapter_model.bin`, or `*.ckpt` exist in the output directory [src/agoge_forger/artifacts/safetensors_io.py:15-19](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py). This check is triggered in the finalization phase of training unless explicitly allowed by config [src/agoge_forger/train/trainer.py:80-81](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py).

For details on file inspection and checksumming, see [Safetensors I/O & Security Enforcement](6.1-Safetensors-IO-Security-Enforcement).

**Sources:** [src/agoge_forger/artifacts/safetensors_io.py:15-19](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py), [src/agoge_forger/artifacts/safetensors_io.py:50-65](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py), [src/agoge_forger/train/trainer.py:80-81](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py)

---

### Run Manifests & Reproducibility

Reproducibility is managed via `write_run_manifest()` [src/agoge_forger/manifests.py:25-62](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/manifests.py). This function aggregates the exact state of the system at the time of the run, including:

*   **Git State**: Current commit hash, branch, and "dirty" status (uncommitted changes) via `get_git_info()` [src/agoge_forger/manifests.py:11-22](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/manifests.py).
*   **Environment**: Python version, PyTorch version, and CUDA version [src/agoge_forger/manifests.py:40-44](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/manifests.py).
*   **Model/Data Metadata**: Model dtypes, parameter counts, tokenizer vocabulary size, and dataset row counts [src/agoge_forger/manifests.py:47-58](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/manifests.py).

**Entity Mapping: Natural Language to Code**
```mermaid
graph LR
    subgraph "Natural Language Concept"
        RL["Run Lifecycle"]
        REP["Reproducibility"]
        SEC["Security Enforcement"]
    end

    subgraph "Code Entity Space"
        RL --- TR["src/agoge_forger/train/trainer.py:run_training"]
        REP --- MN["src/agoge_forger/manifests.py:write_run_manifest"]
        SEC --- SF["src/agoge_forger/artifacts/safetensors_io.py:assert_no_unsafe_weight_bins"]
    end
```
Sources: [src/agoge_forger/train/trainer.py:104-134](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py), [src/agoge_forger/manifests.py:25-62](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/manifests.py), [src/agoge_forger/artifacts/safetensors_io.py:50-65](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py)

For details on the manifest schema and how it supports experiment tracking, see [Run Manifests & Reproducibility](6.2-Run-Manifests-Reproducibility).

**Sources:** [src/agoge_forger/manifests.py:1-62](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/manifests.py)

---

### Artifact Indexing

Every run produces an `artifact_index.json` via `write_artifact_index()` [src/agoge_forger/artifacts/safetensors_io.py:79-98](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py). This index serves as a manifest of all files generated in the output directory, calculated during the `_finalize_training_run` step [src/agoge_forger/train/trainer.py:83](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py).

| Key | Description |
| :--- | :--- |
| `file` | Relative path to the artifact from the output root [src/agoge_forger/artifacts/safetensors_io.py:88](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py). |
| `size_bytes` | Exact file size on disk [src/agoge_forger/artifacts/safetensors_io.py:89](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py). |
| `sha256` | Cryptographic hash generated by `sha256_file()` [src/agoge_forger/artifacts/safetensors_io.py:90-91](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py). |

This index is critical for verifying artifact integrity when transferring models between environments or uploading to model hubs.

**Sources:** [src/agoge_forger/artifacts/safetensors_io.py:79-98](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py), [src/agoge_forger/train/trainer.py:83-84](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py)

---

### Adapter Merging & Export

When a LoRA/QLoRA training run completes, the resulting adapter can be merged back into the base model. The export process utilizes the same safety and indexing infrastructure described above to ensure the merged model is secure and documented. This includes ensuring safe serialization is enforced during the merge and unload process.

For details on the merging process and GGUF export stubs, see [Adapter Merging & Export](6.3-Adapter-Merging-Export).

**Sources:** [src/agoge_forger/artifacts/safetensors_io.py:50-65](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py), [docs/artifacts_and_safetensors.md:11-15](https://github.com/rmems/agoge-forger/blob/main/docs/artifacts_and_safetensors.md)

---

*Last updated: 2026-09-16*
*Updated by: KAI (Muse) — wiki refresh 2026-09-16*
*Package tip reference: `e126142` (main @ 0.1.0)*
*DeepWiki commit: `cc020b8b` · generated 2026-07-29T06:07:27.878146*
