<!-- DeepWiki source=rmems/agoge-forger branch=main locale=en commit=cc020b8b generated_at=2026-07-29T06:07:27.878146 -->

# Testing

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/security_scan.yml](https://github.com/rmems/agoge-forger/blob/main/github/workflows/security_scan.yml)

</details>



The `agoge-forger` test suite is designed to ensure the reliability of the training pipeline, configuration validation, and inference provider integrations. It utilizes `pytest` as the primary test runner and leverages extensive mocking to simulate hardware environments and API interactions.

## Test Suite Architecture

The test suite is divided into functional areas that mirror the core library structure. Tests verify that configuration schemas are respected, datasets are normalized correctly, and artifacts are saved securely using the `safetensors` format.

### Code-to-Test Mapping

The following diagram illustrates how core system components are verified by specific test modules:

**System Verification Map**
```mermaid
graph TD
    subgraph "Core_System_[agoge_forger]"
        A["config.py"]
        B["datasets/normalization.py"]
        C["artifacts/safetensors_io.py"]
        D["train/preflight.py"]
        E["providers/chat_completions.py"]
        F["train/checkpoints.py"]
    end

    subgraph "Test_Suite_[tests/]"
        T1["test_config.py"]
        T2["test_dataset_validation.py"]
        T3["test_artifacts.py"]
        T4["test_preflight.py"]
        T5["test_chat_completions_provider.py"]
        T6["test_checkpoints.py"]
    end

    A --> T1
    B --> T2
    C --> T3
    D --> T4
    E --> T5
    F --> T6
```
**Sources:** [tests/test_config.py:1-16](https://github.com/rmems/agoge-forger/blob/main/tests/test_config.py), [tests/test_dataset_validation.py:1-17](https://github.com/rmems/agoge-forger/blob/main/tests/test_dataset_validation.py), [tests/test_artifacts.py:1-33](https://github.com/rmems/agoge-forger/blob/main/tests/test_artifacts.py), [tests/test_preflight.py:1-30](https://github.com/rmems/agoge-forger/blob/main/tests/test_preflight.py), [tests/test_chat_completions_provider.py:1-205](https://github.com/rmems/agoge-forger/blob/main/tests/test_chat_completions_provider.py), [tests/test_checkpoints.py:4-12](https://github.com/rmems/agoge-forger/blob/main/tests/test_checkpoints.py)

---

## Core Subsystem Testing

The core subsystems are tested for deterministic behavior and strict validation. This includes:

*   **Configuration Loading**: Ensuring that `ExperimentConfig` correctly parses YAML files and applies defaults for runtime and quantization settings.
*   **Dataset Normalization**: Verifying that `normalize_row` handles various input formats (text, messages, instruction-tuning) and raises appropriate `ValueError` exceptions for malformed data.
*   **Checkpoint Management**: Verifying that `find_latest_valid_checkpoint` correctly identifies `checkpoint-N` directories while skipping incomplete or unsafe entries [tests/test_checkpoints.py:33-45](https://github.com/rmems/agoge-forger/blob/main/tests/test_checkpoints.py). It also ensures the system respects the `allow_unsafe_serialization` opt-in when handling legacy `.bin` files [tests/test_checkpoints.py:57-75](https://github.com/rmems/agoge-forger/blob/main/tests/test_checkpoints.py).
*   **Preflight Checks**: Validating that LoRA target modules exist within the model architecture before training begins.
*   **Artifact Security**: Confirming that the system blocks unsafe `.bin` or `.pt` files and correctly generates the `artifact_index.json`.

For details, see [Unit Tests: Core Subsystems](10.1-Unit-Tests-Core-Subsystems).

### Logic Flow: Dataset Validation
The following diagram shows the validation logic exercised in `tests/test_datasets_strict.py`:

**Dataset Validation Logic**
```mermaid
flowchart TD
    Start["normalize_row(row, index)"] --> TypeCheck{"Check_Field_Types"}
    TypeCheck -- "text_is_int" --> Err1["ValueError:_'text'_must_be_string"]
    TypeCheck -- "messages_is_string" --> Err2["ValueError:_'messages'_must_be_list"]
    TypeCheck -- "Valid_types" --> RoleCheck{"Check_Message_Roles"}
    RoleCheck -- "role:_'invalid'" --> Err3["ValueError:_invalid_role"]
    RoleCheck -- "role:_'user'" --> Success["Normalized_Row"]
```
**Sources:** [tests/test_datasets_strict.py:1-16](https://github.com/rmems/agoge-forger/blob/main/tests/test_datasets_strict.py), [tests/test_dataset_validation.py:1-17](https://github.com/rmems/agoge-forger/blob/main/tests/test_dataset_validation.py)

---

## Provider & Inference Testing

The inference layer is tested using `httpx` mocking to simulate Chat Completions API responses. These tests ensure that the `ChatCompletionsClient` can handle:

*   **Streaming and Non-Streaming Responses**: Correctly parsing SSE chunks or full JSON bodies.
*   **Reasoning Content**: Extracting `reasoning_content` fields (e.g., from DeepSeek-style models) separately from the main response text.
*   **Error Resilience**: Handling connection errors and capturing them within the `InferenceResult` object without crashing the evaluation loop.
*   **Security**: Ensuring API keys are passed correctly in headers and prompt hashes are generated deterministically for caching.

For details, see [Unit Tests: Provider & Inference](10.2-Unit-Tests-Provider-Inference).

### Inference Interaction Model
This diagram maps the `ChatCompletionsClient` test entities to their functional roles:

**Inference Provider Mocking**
```mermaid
sequenceDiagram
    participant T as "TestChatCompletionsClient"
    participant C as "ChatCompletionsClient"
    participant M as "httpx_Mock"
    
    T->>C: chat(messages)
    C->>M: POST /chat/completions
    M-->>C: 200 OK (NON_STREAM_BODY)
    C->>C: _hash_prompt(input)
    C->>T: return InferenceResult
    Note over T,C: Verify latency_ms > 0 and raw_response_path exists
```
**Sources:** [tests/test_chat_completions_provider.py:144-205](https://github.com/rmems/agoge-forger/blob/main/tests/test_chat_completions_provider.py), [tests/test_chat_completions_provider.py:79-90](https://github.com/rmems/agoge-forger/blob/main/tests/test_chat_completions_provider.py)

---

## Smoke Testing

Beyond unit tests, the repository includes a `scripts/smoke_test.py` runner used for end-to-end inference validation. It produces artifacts such as `manifest.json`, `usage_delta.json`, and `results.jsonl` to verify model behavior and token consumption.

### Smoke Test Entity Mapping
**Inference Smoke Test Architecture**
```mermaid
graph LR
    subgraph "Runner_[scripts/smoke_test.py]"
        R["_run_inference_request"]
        U["_usage_snapshot"]
        S["_write_summary"]
    end
    
    subgraph "Output_Artifacts"
        M["manifest.json"]
        D["usage_delta.json"]
        RL["results.jsonl"]
    end

    R --> RL
    U --> D
    S --> M
```

---

## Running Tests

Tests are executed via `pytest`. The environment should be configured using the `dev` dependency group. In GitHub Actions, the PR quality gate installs dependencies via `uv pip install -e ".[dev]"` before running `pytest tests/` [.github/workflows/pr_quality_gate.yml:44-45](https://github.com/rmems/agoge-forger/blob/main/.github/workflows/pr_quality_gate.yml).

| Command | Purpose |
| :--- | :--- |
| `pytest tests/` | Run the full Python test suite. |
| `pytest tests/test_config.py` | Run configuration-specific tests. |
| `pytest tests/test_checkpoints.py` | Run checkpoint resolution and validation tests. |
| `pytest tests/test_chat_completions_provider.py` | Run inference provider integration tests. |
| `pytest tests/test_trainer_trl_api.py` | Verify TRL 1.x `SFTConfig` + completion-only masking with a local tiny model (one bounded CPU step, no Hub downloads). |

> Removed 2026-09-02 (#113): the Rust (`rust-tools/`) and Julia test lanes are gone.

**Sources:** [tests/test_config.py:3-16](https://github.com/rmems/agoge-forger/blob/main/tests/test_config.py), [tests/test_chat_completions_provider.py:16-48](https://github.com/rmems/agoge-forger/blob/main/tests/test_chat_completions_provider.py), [tests/test_trainer_trl_api.py](https://github.com/rmems/agoge-forger/blob/main/tests/test_trainer_trl_api.py), [.github/workflows/pr_quality_gate.yml:44-45](https://github.com/rmems/agoge-forger/blob/main/.github/workflows/pr_quality_gate.yml)

---

*Last updated: 2026-09-16*
*Updated by: KAI (Muse) — wiki refresh 2026-09-16*
*Package tip reference: `e126142` (main @ 0.1.0)*
*DeepWiki commit: `cc020b8b` · generated 2026-07-29T06:07:27.878146*
