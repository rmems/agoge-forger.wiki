<!-- DeepWiki source=rmems/agoge-forger branch=main locale=en commit=cc020b8b generated_at=2026-07-29T06:07:27.878146 -->

# Optional Backends & Extensions

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/agoge_forger/backends/jax_backend.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/backends/jax_backend.py)
- [src/agoge_forger/backends/torch_backend.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/backends/torch_backend.py)

</details>



Agoge Forger is designed with a modular architecture that supports multiple computation backends and specialized extensions. While the primary training pipeline is built on PyTorch, the system includes optional support for JAX, custom CUDA kernels for performance optimization, and a high-performance Rust toolchain for data validation and CLI operations.

These components are managed through optional dependency groups in `pyproject.toml` and separate build processes for native code.

### Backend and Extension Architecture

The following diagram illustrates how the various backends and extension layers interface with the core Python library.

**System Backend Interoperability**
```mermaid
graph TD
    subgraph "Python_Space" ["Python Space"]
        A["agoge_forger.cli"] --> B["agoge_forger.backends"]
        B --> C["torch_backend.py"]
        B --> D["jax_backend.py"]
        E["extension_loader.py"] --> F["CUDA_Extensions"]
    end

    subgraph "Native_Space" ["Native Space"]
        F --> G["agoge_dummy_kernel.cu"]
        H["rust-tools/"] --> I["agoge-cli_Binary"]
        H --> J["agoge-jsonl_Lib"]
    end

    subgraph "Future_Integrations" ["Future Integrations"]
        K["Limen-Neural"] --> L["SpikenautDistill.jl"]
        K --> M["axon-encoder"]
    end

    C ---|"Primary Engine"| N["PyTorch/CUDA"]
    D ---|"Stubbed Engine"| O["JAX/XLA"]
```
Sources: [src/agoge_forger/backends/jax_backend.py:1-14](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/backends/jax_backend.py), [src/agoge_forger/backends/torch_backend.py:1-14](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/backends/torch_backend.py)

---

### PyTorch Backend
The PyTorch backend is the default engine for all training and inference tasks. It provides the foundation for the SFT Trainer and PEFT integrations. The system includes utility functions to validate the environment and report hardware capabilities.

*   **Key Function**: `check_torch_env()` [src/agoge_forger/backends/torch_backend.py:6-14](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/backends/torch_backend.py)
*   **Role**: Validates `torch.cuda.is_available()` [src/agoge_forger/backends/torch_backend.py:8](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/backends/torch_backend.py), reports the `Device Name` [src/agoge_forger/backends/torch_backend.py:10](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/backends/torch_backend.py), and calculates total VRAM in GB [src/agoge_forger/backends/torch_backend.py:11](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/backends/torch_backend.py).

### JAX Backend
The JAX backend is currently provided as a stub for future algorithmic research and cross-platform compatibility. It can be enabled via the `jax` optional dependency group.

*   **Key Function**: `check_jax_env()` [src/agoge_forger/backends/jax_backend.py:4-14](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/backends/jax_backend.py)
*   **Role**: Detects JAX installation, reports the version [src/agoge_forger/backends/jax_backend.py:8](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/backends/jax_backend.py), and lists available XLA devices [src/agoge_forger/backends/jax_backend.py:9-10](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/backends/jax_backend.py). If missing, it logs a warning regarding the `[jax]` extra [src/agoge_forger/backends/jax_backend.py:13](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/backends/jax_backend.py).

For details, see [JAX Backend & Future Integrations](8.3-JAX-Backend-Future-Integrations).

---

### CUDA Extensions
To support high-performance operations that exceed standard library capabilities, Agoge Forger includes a C++/CUDA extension system. This allows for the compilation and loading of custom kernels directly into the Python environment.

| Component | File | Purpose |
| :--- | :--- | :--- |
| **Extension Loader** | `extension_loader.py` | Dynamically loads compiled `.so` files into Python. |
| **Dummy Kernel** | `agoge_dummy_kernel.cu` | Reference implementation for CUDA kernel integration. |
| **Build System** | `cuda/setup.py` | Manages `nvcc` compilation for the extension. |

For details, see [CUDA Extensions](8.1-CUDA-Extensions).

---

### Rust Tools
The `rust-tools/` workspace contains high-performance utilities written in Rust. These tools are decoupled from the Python runtime to ensure maximum speed for data-heavy tasks like JSONL validation and GGUF inspection.

**Rust Workspace Mapping**
```mermaid
graph LR
    subgraph "rust-tools_workspace" ["rust-tools/ workspace"]
        direction TB
        CLI["agoge-cli"] -->|"Uses"| LIB["agoge-jsonl"]
        STUB["agoge-gguf"]
    end

    JSONL["Dataset_Files_.jsonl"] --> CLI
    CLI -->|"Validation_Result"| OUT["Exit_Code_/_Logs"]
```

*   **agoge-cli**: A standalone binary for validating large datasets before training.
*   **agoge-jsonl**: A library for fast schema validation (`validate_file`).
*   **agoge-gguf**: A stub for inspecting GGUF model metadata.

For details, see [Rust Tools](8.2-Rust-Tools).

---

### Future Integrations (Limen-Neural)
Agoge Forger is part of a broader ecosystem including the Limen-Neural research suite. Planned integrations include:
*   **SpikenautDistill.jl**: Julia-based distillation workflows.
*   **axon-encoder**: Specialized encoding layers.
*   **corpus-ipc**: Inter-process communication for large-scale corpus handling.

For details, see [JAX Backend & Future Integrations](8.3-JAX-Backend-Future-Integrations).

---
Sources: [src/agoge_forger/backends/jax_backend.py:1-14](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/backends/jax_backend.py), [src/agoge_forger/backends/torch_backend.py:1-14](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/backends/torch_backend.py)

---

*Last updated: 2026-07-30*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7c145871` (main @ 0.1.0)*
*DeepWiki commit: `cc020b8b` · generated 2026-07-29T06:07:27.878146*
