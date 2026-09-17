<!-- DeepWiki source=rmems/agoge-forger branch=main locale=en commit=cc020b8b generated_at=2026-07-29T06:07:27.878146 -->

# Training Pipeline

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/agoge_forger/artifacts/safetensors_io.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py)
- [src/agoge_forger/manifests.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/manifests.py)
- [src/agoge_forger/train/checkpoints.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/checkpoints.py)
- [src/agoge_forger/train/preflight.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py)
- [src/agoge_forger/train/trainer.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py)
- [tests/test_artifacts.py](https://github.com/rmems/agoge-forger/blob/main/tests/test_artifacts.py)
- [tests/test_checkpoints.py](https://github.com/rmems/agoge-forger/blob/main/tests/test_checkpoints.py)

</details>



The `agoge-forger` training pipeline is a structured workflow designed to transition from a Pydantic-validated configuration to a trained LoRA adapter and a comprehensive run manifest. The pipeline emphasizes hardware safety, data integrity, and strict artifact security.

The end-to-end process is primarily orchestrated by the `run_training` function in [src/agoge_forger/train/trainer.py:104-133](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py), which coordinates model loading, dataset normalization, the SFT (Supervised Fine-Tuning) loop, and post-training telemetry.

### Pipeline Architecture

The pipeline operates in four distinct phases. This sequence ensures that expensive GPU resources are only allocated after the environment and configuration have been validated.

1.  **Preflight & Risk Assessment**: Validates CUDA availability via `check_cuda_available` [src/agoge_forger/train/preflight.py:13-20](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py), gathers GPU telemetry, and estimates OOM (Out-of-Memory) risks based on model size and VRAM [src/agoge_forger/train/trainer.py:105-109](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py). It also performs disk pressure checks to ensure sufficient space for checkpoints [src/agoge_forger/train/preflight.py:100-122](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py).
2.  **Model & Peft Initialization**: Loads the base model (with optional 4-bit quantization), prepares it for k-bit training, and injects LoRA adapters into validated target modules [src/agoge_forger/train/trainer.py:113-119](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py).
3.  **Supervised Fine-Tuning (SFT)**: Executes the training loop using the `trl.SFTTrainer`, utilizing gradient checkpointing and mixed-precision (BF16) where configured. It also handles checkpoint resumption via `resolve_resume_checkpoint` [src/agoge_forger/train/trainer.py:126-132](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py).
4.  **Artifact Finalization**: Saves the adapter weights in `safetensors` format, generates a SHA-256 artifact index, and writes a comprehensive `manifest.json` for reproducibility [src/agoge_forger/train/trainer.py:74-101](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py).

#### High-Level Pipeline Flow
The following diagram illustrates the transition from the high-level configuration concepts to the specific code entities that execute the training.

| Component | Code Entity | Responsibility |
| :--- | :--- | :--- |
| **Orchestrator** | `run_training` | Top-level execution loop in [src/agoge_forger/train/trainer.py:104](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py) |
| **Risk Guard** | `estimate_training_risk` | Heuristic OOM prevention in [src/agoge_forger/train/preflight.py:37](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py) |
| **Model Loader** | `load_base_model` | Handles `transformers` and `bitsandbytes` logic in [src/agoge_forger/models/load.py]() |
| **Core Trainer** | `trl.SFTTrainer` | The underlying training engine called at [src/agoge_forger/train/trainer.py:132](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py) |

```mermaid
graph TD
    subgraph "Natural Language Space"
        A["User Config (YAML)"]
        B["Hardware Check"]
        C["Fine-Tuning Loop"]
        D["Result Manifest"]
    end

    subgraph "Code Entity Space"
        A1["ExperimentConfig (Pydantic)"]
        B1["check_cuda_available()"]
        B2["estimate_training_risk()"]
        B3["warn_on_disk_pressure()"]
        C1["run_training()"]
        C2["SFTTrainer.train()"]
        D1["write_run_manifest()"]
        D2["write_artifact_index()"]
    end

    A --> A1
    B --> B1
    B --> B2
    B --> B3
    C --> C1
    C1 --> C2
    D --> D1
    D --> D2

    C1 -- "Calls" --> B1
    C1 -- "Calls" --> B2
    C1 -- "Calls" --> B3
```
**Sources:** [src/agoge_forger/train/trainer.py:104-133](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py), [src/agoge_forger/manifests.py:25-62](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/manifests.py), [src/agoge_forger/train/preflight.py:37-57](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py), [src/agoge_forger/train/preflight.py:100-122](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py)

---

### Preflight Validation & Risk Estimation
Before any weights are loaded into VRAM, the pipeline performs a "Preflight" check. This includes a hardware report via `get_gpu_report()` [src/agoge_forger/train/preflight.py:23-34](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py) and a risk heuristic check in `estimate_training_risk()`. The system specifically checks for a 16.5 GB VRAM threshold to warn users of potential OOMs on consumer hardware [src/agoge_forger/train/preflight.py:43-55](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py). It also validates that the requested LoRA target modules actually exist within the model architecture via `validate_lora_targets_exist()` [src/agoge_forger/train/preflight.py:170-189](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py).

For details, see [Preflight Validation & Risk Estimation](4.1-Preflight-Validation-Risk-Estimation).

**Sources:** [src/agoge_forger/train/trainer.py:105-110](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py), [src/agoge_forger/train/preflight.py:23-34](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py), [src/agoge_forger/train/preflight.py:170-189](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/preflight.py)

### SFT Trainer & Training Loop
The core of the pipeline is the `SFTTrainer` from the `trl` library [src/agoge_forger/train/trainer.py:42-49](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py). The `agoge-forger` wrapper configures this trainer with specific defaults for efficiency:
*   **Gradient Checkpointing**: Enabled via `config.training.gradient_checkpointing` to save VRAM [src/agoge_forger/train/trainer.py:53-54](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py).
*   **Save Strategy**: Configured in `_build_training_args`, typically using `"steps"` with a user-defined limit to manage disk space and prevent storage exhaustion [src/agoge_forger/train/trainer.py:32-34](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py).
*   **Telemetry**: Captures `max_memory_allocated` to report peak VRAM usage upon completion [src/agoge_forger/train/trainer.py:86-87](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py).

For details, see [SFT Trainer & Training Loop](4.2-SFT-Trainer-Training-Loop).

**Sources:** [src/agoge_forger/train/trainer.py:23-49](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py), [src/agoge_forger/train/trainer.py:86-93](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py)

### LoRA and QLoRA Entry Points
The pipeline supports both standard LoRA and 4-bit QLoRA. When `config.quantization.load_in_4bit` is true, the pipeline invokes `prepare_model_for_kbit_training()` [src/agoge_forger/train/trainer.py:56-59](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py) to ensure layers are compatible with gradient checkpointing and quantized backpropagation. The `LoraConfig` is dynamically constructed based on the `ExperimentConfig` parameters such as `lora_r`, `lora_alpha`, and `target_modules` [src/agoge_forger/train/trainer.py:62-68](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py).

For details, see [LoRA and QLoRA Entry Points](4.3-LoRA-and-QLoRA-Entry-Points).

**Sources:** [src/agoge_forger/train/trainer.py:52-71](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py)

### Checkpoint Management & Resume Logic
The pipeline supports resuming interrupted runs by identifying the latest valid checkpoint in the output directory. The `resolve_resume_checkpoint()` function [src/agoge_forger/train/checkpoints.py:100-120](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/checkpoints.py) determines if a checkpoint exists and is valid (e.g., contains required `safetensors` files and `trainer_state.json` [src/agoge_forger/train/checkpoints.py:54-67](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/checkpoints.py)) before passing it to the trainer's `train()` method [src/agoge_forger/train/trainer.py:126-132](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py).

For details, see [Checkpoint Management & Resume Logic](4.4-Checkpoint-Management-Resume-Logic).

**Sources:** [src/agoge_forger/train/checkpoints.py:54-85](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/checkpoints.py), [src/agoge_forger/train/trainer.py:126-132](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py)

### Artifacts & Reproducibility
Post-training, the pipeline enforces strict security and metadata standards:
*   **Safetensors**: Only `safetensors` files are permitted; the pipeline explicitly asserts that no unsafe `.bin` or `.pt` weight files are present if `allow_unsafe_serialization` is false [src/agoge_forger/train/trainer.py:80-81](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py).
*   **Run Manifest**: A `manifest.json` is generated containing the exact Git commit hash, the full Pydantic config dump, environment versions, and training metrics [src/agoge_forger/manifests.py:35-61](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/manifests.py).
*   **Indexing**: A SHA-256 hash is computed for every file in the output directory and recorded in `artifact_index.json` [src/agoge_forger/artifacts/safetensors_io.py:79-98](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py).

```mermaid
flowchart LR
    subgraph "Training Execution"
        T1["run_training()"] --> T2["SFTTrainer.train()"]
    end

    subgraph "Persistence & Security"
        T2 --> S1["model.save_pretrained()"]
        S1 --> S2["assert_no_unsafe_weight_bins()"]
        S2 --> S3["write_artifact_index()"]
        S3 --> S4["write_run_manifest()"]
    end

    subgraph "Output Files"
        S1 --- F1["adapter_model.safetensors"]
        S3 --- F2["artifact_index.json"]
        S4 --- F3["manifest.json"]
    end
```
**Sources:** [src/agoge_forger/train/trainer.py:74-101](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/train/trainer.py), [src/agoge_forger/manifests.py:25-62](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/manifests.py), [src/agoge_forger/artifacts/safetensors_io.py:79-98](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/artifacts/safetensors_io.py)

---

*Last updated: 2026-09-16*
*Updated by: KAI (Muse) — wiki refresh 2026-09-16*
*Package tip reference: `e126142` (main @ 0.1.0)*
*DeepWiki commit: `cc020b8b` · generated 2026-07-29T06:07:27.878146*
