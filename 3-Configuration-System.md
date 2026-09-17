<!-- DeepWiki source=rmems/agoge-forger branch=main locale=en commit=cc020b8b generated_at=2026-07-29T06:07:27.878146 -->

# Configuration System

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/agoge_forger/config.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py)
- [tests/test_config.py](https://github.com/rmems/agoge-forger/blob/main/tests/test_config.py)

</details>



The configuration system in `agoge-forger` is designed to provide a strictly validated, type-safe interface for defining fine-tuning experiments. It leverages **Pydantic** for schema enforcement and **YAML** for human-readable experiment definitions. By centralizing all training, quantization, and architectural parameters into a single structured object, the system ensures that every run is reproducible and validated before any heavy compute resources are allocated.

### High-Level Architecture

The system follows a "Load-and-Flatten" pattern. While the internal Python representation uses nested Pydantic models for logical grouping, the YAML interface allows for a flatter structure that `load_config` maps into the nested models. A key feature is path portability: `load_config` resolves relative `dataset_path` entries against the directory of the config file itself, rather than the current working directory [src/agoge_forger/config.py:74-82](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py).

#### Configuration Loading Pipeline
The following diagram illustrates how a YAML file on disk is transformed into a validated `ExperimentConfig` object used by the training pipeline.

**Diagram: Configuration Loading Pipeline**
```mermaid
graph TD
    subgraph "Natural Language Space (YAML)"
        ["smoke_test.yaml"]
        ["local_rtx5080_16gb.yaml"]
        ["gka_hqwen3_reasoner_qlora.yaml"]
    end

    subgraph "Code Entity Space (agoge_forger/config.py)"
        ["load_config()"]
        ["ExperimentConfig (Pydantic)"]
        
        subgraph "Internal Schema Models"
            ["TrainingConfig"]
            ["QuantizationConfig"]
            ["LoraConfigModel"]
            ["RuntimeConfig"]
        end
    end

    ["smoke_test.yaml"] --> ["load_config()"]
    ["local_rtx5080_16gb.yaml"] --> ["load_config()"]
    ["gka_hqwen3_reasoner_qlora.yaml"] --> ["load_config()"]
    
    ["load_config()"] --> ["ExperimentConfig (Pydantic)"]
    ["ExperimentConfig (Pydantic)"] --> ["TrainingConfig"]
    ["ExperimentConfig (Pydantic)"] --> ["QuantizationConfig"]
    ["ExperimentConfig (Pydantic)"] --> ["LoraConfigModel"]
    ["ExperimentConfig (Pydantic)"] --> ["RuntimeConfig"]
```
**Sources:** [src/agoge_forger/config.py:7-56](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py), [src/agoge_forger/config.py:59-126](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py)

---

### Core Components

The configuration is divided into four primary sub-models, all encapsulated within the root `ExperimentConfig` class [src/agoge_forger/config.py:45-56](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py).

| Component | Class Name | Responsibility |
| :--- | :--- | :--- |
| **Training** | `TrainingConfig` | Defines hyper-parameters like learning rate, batch size, and checkpoint resume logic [src/agoge_forger/config.py:7-19](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py). |
| **Quantization** | `QuantizationConfig` | Controls 4-bit loading parameters and BitsAndBytes `nf4`/`double_quant` settings [src/agoge_forger/config.py:22-26](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py). |
| **LoRA** | `LoraConfigModel` | Manages adapter rank (r), alpha, and target module discovery modes [src/agoge_forger/config.py:29-34](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py). |
| **Runtime** | `RuntimeConfig` | Handles I/O safety, safetensors enforcement, and disk space warnings [src/agoge_forger/config.py:37-42](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py). |

For a comprehensive breakdown of every field and its default value, see **[ExperimentConfig Schema](3.1-ExperimentConfig-Schema)**.

---

### YAML Loading Logic

The `load_config` function serves as the primary entry point [src/agoge_forger/config.py:59](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py). It validates that the file exists using `resolve_existing_path` [src/agoge_forger/config.py:60](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py), ensures required keys like `model_id` and `dataset_path` are present [src/agoge_forger/config.py:69-72](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py), and performs the mapping to Pydantic objects [src/agoge_forger/config.py:85-126](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py).

**Key Logic Entities:**
*   **`ExperimentConfig`**: The top-level container [src/agoge_forger/config.py:45](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py).
*   **`load_config(yaml_path)`**: The utility that reads from disk, resolves relative paths, and returns a validated instance [src/agoge_forger/config.py:59](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py).

**Diagram: Configuration Entity Mapping**
```mermaid
graph LR
    subgraph "YAML Keys"
        ["model_id"]
        ["learning_rate"]
        ["load_in_4bit"]
        ["save_safetensors"]
        ["target_modules"]
    end

    subgraph "Code Entities (config.py)"
        ["ExperimentConfig.model_id"]
        ["TrainingConfig.learning_rate"]
        ["QuantizationConfig.load_in_4bit"]
        ["RuntimeConfig.save_safetensors"]
        ["LoraConfigModel.target_modules"]
    end

    ["model_id"] -.-> ["ExperimentConfig.model_id"]
    ["learning_rate"] -.-> ["TrainingConfig.learning_rate"]
    ["load_in_4bit"] -.-> ["QuantizationConfig.load_in_4bit"]
    ["save_safetensors"] -.-> ["RuntimeConfig.save_safetensors"]
    ["target_modules"] -.-> ["LoraConfigModel.target_modules"]
```
**Sources:** [src/agoge_forger/config.py:7-42](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py), [src/agoge_forger/config.py:85-126](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py)

---

### Validation and Safety

The configuration system enforces strict security and operational constraints:
1.  **Safetensors Enforcement**: By default, `save_safetensors` is enabled and `allow_unsafe_serialization` is disabled to prevent the creation of vulnerable `.bin` or `.pt` files [src/agoge_forger/config.py:38-39](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py).
2.  **Resource Guardrails**: `RuntimeConfig` includes `disk_free_warning_gb` and `checkpoint_disk_buffer_gb` to prevent crashes during long training runs due to exhausted storage [src/agoge_forger/config.py:41-42](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py).
3.  **LoRA Target Discovery**: The `target_modules_mode` field (defaulting to `auto_common`) allows the system to dynamically identify relevant layers for the LoRA adapter based on the model architecture [src/agoge_forger/config.py:34](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py).
4.  **Path Portability**: The `load_config` function resolves `dataset_path` relative to the configuration file's location [src/agoge_forger/config.py:79-82](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py), ensuring that shared configs work across different local environments. This behavior is verified by automated tests [tests/test_config.py:43-68](https://github.com/rmems/agoge-forger/blob/main/tests/test_config.py).

For practical examples of how these configurations are applied to real-world models, see **[Example Configuration Files](3.2-Example-Configuration-Files)**.

---

### Child Pages

*   **[ExperimentConfig Schema](3.1-ExperimentConfig-Schema)**: Deep dive into the Pydantic models: `ExperimentConfig`, `TrainingConfig`, `QuantizationConfig`, `LoraConfigModel`, and `RuntimeConfig`. Documents every field, its default, and its effect on training.
*   **[Example Configuration Files](3.2-Example-Configuration-Files)**: Annotated walkthrough of the bundled YAML configs: `smoke_test.yaml`, `local_rtx5080_16gb.yaml`, `nemotron_3_nano_4b_qlora.yaml`, and `gka_hqwen3_reasoner_qlora.yaml`.

**Sources:** [src/agoge_forger/config.py:1-126](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/config.py), [tests/test_config.py:1-68](https://github.com/rmems/agoge-forger/blob/main/tests/test_config.py)

---

*Last updated: 2026-09-16*
*Updated by: KAI (Muse) — wiki refresh 2026-09-16*
*Package tip reference: `e126142` (main @ 0.1.0)*
*DeepWiki commit: `cc020b8b` · generated 2026-07-29T06:07:27.878146*
