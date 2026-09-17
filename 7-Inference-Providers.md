<!-- DeepWiki source=rmems/agoge-forger branch=main locale=en commit=cc020b8b generated_at=2026-07-29T06:07:27.878146 -->

# Inference Providers

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/chat_completions_providers.md](https://github.com/rmems/agoge-forger/blob/main/docs/chat_completions_providers.md)
- [pyproject.toml](https://github.com/rmems/agoge-forger/blob/main/pyproject.toml)
- [src/agoge_forger/providers/__init__.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/__init__.py)
- [src/agoge_forger/providers/chat_completions.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py)

</details>



The `agoge-forger` codebase provides a provider-neutral abstraction layer for interacting with Large Language Models via Chat Completions APIs. This system is primarily designed to target local vLLM instances or any OpenAI-compatible endpoint, ensuring that inference logic remains decoupled from specific model hosting implementations.

### Provider Abstraction Overview

The inference system is built around three core components defined in `src/agoge_forger/providers/chat_completions.py`:
1.  **`ChatCompletionsConfig`**: A Pydantic configuration object defining endpoints, model identifiers, and sampling parameters [src/agoge_forger/providers/chat_completions.py:15-32](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py).
2.  **`ChatCompletionsClient`**: The operational engine that manages HTTP communication via `httpx`, Server-Sent Events (SSE) parsing for streaming, and response archiving [src/agoge_forger/providers/chat_completions.py:64-153](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py).
3.  **`InferenceResult`**: A standardized dataclass that captures generated text, reasoning content, token usage, and performance telemetry [src/agoge_forger/providers/chat_completions.py:36-58](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py).

For detailed implementation details, see [ChatCompletionsClient & Configuration](7.1-ChatCompletionsClient-Configuration).

### Logical Architecture

The following diagram illustrates how the natural language request flows through the code entities to produce a structured result.

**Inference Flow and Entity Mapping**
```mermaid
graph TD
    subgraph "Natural Language Space"
        UserPrompt["User Message"]
        SystemPrompt["System Instructions"]
        Response["Generated Text"]
    end

    subgraph "Code Entity Space"
        Client["ChatCompletionsClient"]
        Config["ChatCompletionsConfig"]
        Result["InferenceResult"]
        RawLog["Raw Response JSON"]
    end

    UserPrompt --> Client
    SystemPrompt --> Client
    Config --> Client
    Client -- "POST /v1/chat/completions" --> RemoteAPI["OpenAI-Compatible API (vLLM)"]
    RemoteAPI -- "SSE Chunks / JSON" --> Client
    Client --> Result
    Client --> RawLog
    Result --> Response
```
Sources: [src/agoge_forger/providers/chat_completions.py:64-153](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py), [src/agoge_forger/providers/chat_completions.py:36-58](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py)

### Key Capabilities

The provider layer is optimized for research and evaluation workflows, offering features beyond simple text generation:

*   **Telemetry Tracking**: Automatically calculates `latency_ms` for all requests and `time_to_first_token_ms` (TTFT) for both streaming and non-streaming modes [src/agoge_forger/providers/chat_completions.py:151-166](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py).
*   **Response Archiving**: Every interaction is persisted to disk in `runs/<run_name>/raw/<request_id>.json` via the `_save_raw` method for auditability and debugging [src/agoge_forger/providers/chat_completions.py:94-98](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py).
*   **Reasoning Support**: The `_parse_choice` method extracts `reasoning_content` or `reasoning` from models that support Chain-of-Thought [src/agoge_forger/providers/chat_completions.py:109-114](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py).
*   **Streaming & Non-Streaming**: Supports both modes transparently via the `stream` toggle in `ChatCompletionsConfig`, with streaming including `stream_options` for usage reporting [src/agoge_forger/providers/chat_completions.py:80-92](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py).
*   **Prompt Determinism**: Uses `_hash_prompt` (SHA-256) to generate unique identifiers for input messages, facilitating result tracking and caching [src/agoge_forger/providers/chat_completions.py:60-61](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py).

### Configuration and Setup

The system is configured using a Pydantic-based schema. A typical setup targets a local vLLM instance.

**Provider Configuration Mapping**
```mermaid
graph LR
    subgraph "System Names"
        Endpoint["vLLM Endpoint"]
        ModelID["Model Name"]
        Sec["Security"]
    end

    subgraph "Code Entities (ChatCompletionsConfig)"
        base_url["base_url: str"]
        model_field["model: str"]
        api_key["api_key: str"]
    end

    Endpoint --- base_url
    ModelID --- model_field
    Sec --- api_key
```
Sources: [src/agoge_forger/providers/chat_completions.py:15-23](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py)

### Integration Points

The inference providers are utilized across the repository for various tasks:
*   **Smoke Evaluation**: Used by `run_smoke_eval()` to verify model performance after training. For details, see [Smoke Evaluation & Inference Testing](7.2-Smoke-Evaluation-Inference-Testing).
*   **CLI Tools**: Exposed via `agoge` commands for quick model testing and interaction [src/agoge_forger/cli.py]().
*   **Automated Testing**: Validated through `test_chat_completions_provider.py` which mocks API interactions to ensure reliability of SSE parsing and error handling.

### Child Pages

*   **[ChatCompletionsClient & Configuration](7.1-ChatCompletionsClient-Configuration)**: Detailed documentation on the client internals, SSE parsing, prompt hashing, and the `InferenceResult` schema.
*   **[Smoke Evaluation & Inference Testing](7.2-Smoke-Evaluation-Inference-Testing)**: Coverage of the `smoke-eval` pipeline, the CI runner, and how inference is used to validate training success.

Sources: [src/agoge_forger/providers/__init__.py:1-11](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/__init__.py), [src/agoge_forger/providers/chat_completions.py:1-153](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/providers/chat_completions.py), [pyproject.toml:26-26](https://github.com/rmems/agoge-forger/blob/main/pyproject.toml)

---

*Last updated: 2026-09-16*
*Updated by: KAI (Muse) — wiki refresh 2026-09-16*
*Package tip reference: `e126142` (main @ 0.1.0)*
*DeepWiki commit: `cc020b8b` · generated 2026-07-29T06:07:27.878146*
