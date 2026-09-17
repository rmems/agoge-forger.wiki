<!-- DeepWiki source=rmems/agoge-forger branch=main locale=en commit=cc020b8b generated_at=2026-07-29T06:07:27.878146 -->

# Optional Backends & Extensions

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/agoge_forger/backends/torch_backend.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/backends/torch_backend.py)

</details>



Agoge Forger is a Python/PyTorch training, evaluation, and release project. This section covers the optional extensions that remain, plus the historical pages for lanes removed with the 2026-09-02 PyTorch-core scope change (#113).

- [CUDA Extensions](8.1-CUDA-Extensions): now a stub — kernel work lives in `rmems/blackwell-kernel-lab` (#139).
- [Rust Tools](8.2-Rust-Tools): **historical** — `rust-tools/` was removed in #113.
- [JAX Backend & Future Integrations](8.3-JAX-Backend-Future-Integrations): **historical** — the JAX stub and Julia lane were removed in #113.

### Backend and Extension Architecture

> **Historical:** the multi-backend architecture below (JAX stub, native
> CUDA tree, Rust workspace, Julia integrations) describes the repo before
> #113/#139. At tip, agoge-forger is PyTorch-only; kernel work lives in
> `rmems/blackwell-kernel-lab`. The diagram is kept for provenance.

**System Backend Interoperability (historical)**
```mermaid
graph TD
    subgraph "Python_Space" ["Python Space"]
        A["agoge_forger.cli"] --> B["agoge_forger.backends"]
        B --> C["torch_backend.py"]
        B --> D["jax_backend.py (removed)"]
    end

    subgraph "Native_Space" ["Native Space (removed)"]
        F --> G["agoge_dummy_kernel.cu"]
        H["rust-tools/"] --> I["agoge-cli_Binary"]
        H --> J["agoge-jsonl_Lib"]
    end

    subgraph "Future_Integrations" ["Future Integrations (removed)"]
        K["Limen-Neural"] --> L["SpikenautDistill.jl"]
        K --> M["axon-encoder"]
    end

    C ---|"Primary Engine"| N["PyTorch/CUDA"]
    D ---|"Removed #113"| O["JAX/XLA"]
```

### PyTorch Backend
The PyTorch backend is the default engine for all training and inference tasks. It provides the foundation for the SFT Trainer and PEFT integrations. The system includes utility functions to validate the environment and report hardware capabilities.

*   **Key Function**: `check_torch_env()` [src/agoge_forger/backends/torch_backend.py:6-14](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/backends/torch_backend.py)
*   **Role**: Validates `torch.cuda.is_available()`, reports the device name, and calculates total VRAM in **GiB** (1024^3), matching the disk-preflight unit [src/agoge_forger/backends/torch_backend.py:14-16](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/backends/torch_backend.py).

> **Historical:** the JAX backend stub, the C++/CUDA extension tree, and the
> Rust workspace sections below describe removed code (see #113, #139). Kept
> for provenance — the current sub-pages are [CUDA Extensions](8.1-CUDA-Extensions)
> (stub page), [Rust Tools](8.2-Rust-Tools) (historical), and
> [JAX Backend & Future Integrations](8.3-JAX-Backend-Future-Integrations)
> (historical).

### JAX Backend — historical (removed #113)
The JAX backend was provided as a stub for future algorithmic research. It was removed with the PyTorch-core scope change.

### CUDA Extensions
Custom CUDA/CUTLASS kernels now live in `rmems/blackwell-kernel-lab`; the local `cuda/` directory is a stub (#139).

For details, see [CUDA Extensions](8.1-CUDA-Extensions).

### Rust Tools — historical (removed #113)
The `rust-tools/` workspace (agoge-cli JSONL validator, agoge-jsonl, agoge-gguf crates) was removed with the PyTorch-core scope change.

For details, see [Rust Tools](8.2-Rust-Tools).

---

*Last updated: 2026-09-16*
*Updated by: KAI (Muse) — wiki refresh 2026-09-16*
*Package tip reference: `e126142` (main @ 0.1.0)*
*DeepWiki commit: `cc020b8b` · generated 2026-07-29T06:07:27.878146*
