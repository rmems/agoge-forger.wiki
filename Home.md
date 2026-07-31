# Agoge Forger

Local-first, GPU-aware model-training forge: fine-tuning, LoRA/QLoRA adapters, quantization, CUDA/Rust/JAX experiment paths.

| | |
|--|--|
| **Version** | 0.1.0 |
| **Tip (main)** | `7c145871` |
| **DeepWiki (source)** | commit `cc020b8b` · 2026-07-29T06:07:27.878146 |
| **License** | See [repo](https://github.com/rmems/agoge-forger) |
| **Repo** | https://github.com/rmems/agoge-forger |
| **Live wiki** | https://github.com/rmems/agoge-forger/wiki |

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Short hub map of this wiki |
| [Agoge Forger — Project Overview](1-Agoge-Forger-Project-Overview) | DeepWiki §1 |
| [Getting Started & Quickstart](1.1-Getting-Started-Quickstart) | DeepWiki §1.1 |
| [CLI & Command Reference](2-CLI-Command-Reference) | DeepWiki §2 |
| [Configuration System](3-Configuration-System) | DeepWiki §3 |
| [Training Pipeline](4-Training-Pipeline) | DeepWiki §4 |
| [Glossary](11-Glossary) | DeepWiki §11 |

## Quick start

```bash
make setup
agoge check-torch
make train-smoke
make eval-smoke
```

Full guide: [Getting Started & Quickstart](1.1-Getting-Started-Quickstart).

## All pages

### [Agoge Forger — Project Overview](1-Agoge-Forger-Project-Overview)

- [Getting Started & Quickstart](1.1-Getting-Started-Quickstart)
- [Project Configuration & Dependencies](1.2-Project-Configuration-Dependencies)

### [CLI & Command Reference](2-CLI-Command-Reference)

- [Environment & Hardware Validation Commands](2.1-Environment-Hardware-Validation-Commands)
- [Model Inspection Commands](2.2-Model-Inspection-Commands)
- [Training, Evaluation & Export Commands](2.3-Training-Evaluation-Export-Commands)

### [Configuration System](3-Configuration-System)

- [ExperimentConfig Schema](3.1-ExperimentConfig-Schema)
- [Example Configuration Files](3.2-Example-Configuration-Files)

### [Training Pipeline](4-Training-Pipeline)

- [Preflight Validation & Risk Estimation](4.1-Preflight-Validation-Risk-Estimation)
- [SFT Trainer & Training Loop](4.2-SFT-Trainer-Training-Loop)
- [LoRA and QLoRA Entry Points](4.3-LoRA-and-QLoRA-Entry-Points)
- [Checkpoint Management & Resume Logic](4.4-Checkpoint-Management-Resume-Logic)

### [Dataset Ingestion & Preprocessing](5-Dataset-Ingestion-Preprocessing)

- [JSONL Loading & Schema Normalization](5.1-JSONL-Loading-Schema-Normalization)
- [Dataset Statistics & Diagnostics](5.2-Dataset-Statistics-Diagnostics)

### [Artifacts, Safety & Run Manifests](6-Artifacts-Safety-Run-Manifests)

- [Safetensors I/O & Security Enforcement](6.1-Safetensors-IO-Security-Enforcement)
- [Run Manifests & Reproducibility](6.2-Run-Manifests-Reproducibility)
- [Adapter Merging & Export](6.3-Adapter-Merging-Export)

### [Inference Providers](7-Inference-Providers)

- [ChatCompletionsClient & Configuration](7.1-ChatCompletionsClient-Configuration)
- [Smoke Evaluation & Inference Testing](7.2-Smoke-Evaluation-Inference-Testing)

### [Optional Backends & Extensions](8-Optional-Backends-Extensions)

- [CUDA Extensions](8.1-CUDA-Extensions)
- [Rust Tools](8.2-Rust-Tools)
- [JAX Backend & Future Integrations](8.3-JAX-Backend-Future-Integrations)

### [Infrastructure & CI/CD](9-Infrastructure-CICD)

- [Cloud Infrastructure (Terraform)](9.1-Cloud-Infrastructure-Terraform)
- [GitHub Actions Workflows](9.2-GitHub-Actions-Workflows)

### [Testing](10-Testing)

- [Unit Tests: Core Subsystems](10.1-Unit-Tests-Core-Subsystems)
- [Unit Tests: Provider & Inference](10.2-Unit-Tests-Provider-Inference)

### [Glossary](11-Glossary)


## Sources

- Package source of truth: https://github.com/rmems/agoge-forger @ `7c145871`
- Devin DeepWiki export: `rmems/agoge-forger` branch `main`, generated `2026-07-29T06:07:27.878146` from `cc020b8b`
- Conventions: project `llm-wiki-skill` (GitHub flat pages) + `SCHEMA.md`

---

*Last updated: 2026-07-30*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7c145871` (main @ 0.1.0)*
