# Agoge Forger

![Anvil-shaped workbench with trays of example cards, a mesh sieve and a checked stack](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/agoge-forger?branch=main)

Local-first, GPU-aware model-training forge: reproducible SFT, LoRA/QLoRA adapters, evaluation, checkpoints, and merged safetensors export — Python/PyTorch core (the Julia and Rust lanes were removed in #113).

| | |
|--|--|
| **Version** | 0.1.0 |
| **Python** | `>=3.14` (install: `uv sync --python 3.14 --frozen --extra dev`) |
| **Tip (main)** | [`6a057f2`](https://github.com/rmems/agoge-forger/commit/6a057f28d357e3aba329add2cadb15ace3291319) (through PR #178) |
| **Refreshed** | 2026-10-14 (by Wiki Keeper (Grok Bot)) |
| **License** | See [repo](https://github.com/rmems/agoge-forger) |
| **Repo** | https://github.com/rmems/agoge-forger |
| **Live wiki** | https://github.com/rmems/agoge-forger/wiki |

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Short hub map of this wiki |
| [Agoge Forger — Project Overview](1-Agoge-Forger-Project-Overview) | Project overview |
| [Getting Started & Quickstart](1.1-Getting-Started-Quickstart) | Setup & quickstart |
| [CLI & Command Reference](2-CLI-Command-Reference) | CLI reference |
| [Configuration System](3-Configuration-System) | Config system |
| [Training Pipeline](4-Training-Pipeline) | Training pipeline |
| [G0 Eval & Experiment Reports](16-G0-Eval-and-Experiment-Reports) | Granite 4.1 G0/G1 results |
| [Glossary](11-Glossary) | Glossary |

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

- [CUDA Extensions](8.1-CUDA-Extensions) — now a stub pointing at blackwell-kernel-lab
- [Rust Tools](8.2-Rust-Tools) — historical (removed in #113)
- [JAX Backend & Future Integrations](8.3-JAX-Backend-Future-Integrations) — historical (removed in #113)

### [Infrastructure & CI/CD](9-Infrastructure-CICD)

- [Cloud Infrastructure (Terraform)](9.1-Cloud-Infrastructure-Terraform) — historical (no Terraform tree in repo)
- [GitHub Actions Workflows](9.2-GitHub-Actions-Workflows)

### [Testing](10-Testing)

- [Unit Tests: Core Subsystems](10.1-Unit-Tests-Core-Subsystems)
- [Unit Tests: Provider & Inference](10.2-Unit-Tests-Provider-Inference)

### Reproducibility, telemetry & experiments (new 2026-10)

- [Reproducibility Bundles](12-Reproducibility-Bundles) — `agoge verify-bundle` (#148)
- [Telemetry & CUDA Profile Windows](13-Telemetry-CUDA-Profile-Windows) — run-id markers, bounded torch.profiler windows (#147)
- [Mixture Composer](14-Mixture-Composer) — `agoge compose-mixture` (#150)
- [Checkpoint Fault Injection](15-Checkpoint-Fault-Injection) — test-only resume fault harness (#149)
- [G0 Eval & Experiment Reports](16-G0-Eval-and-Experiment-Reports) — `agoge g0-held-out-eval`, Granite 4.1 G0/G1 results (#154)

### [Glossary](11-Glossary)

## Sources

- Package source of truth: https://github.com/rmems/agoge-forger @ `6a057f2`
- Conventions: project `llm-wiki-skill` (GitHub flat pages) + `SCHEMA.md`

---

## Latest documentation refresh

- [Offline completion admission](5-Dataset-Ingestion-Preprocessing#offline-completion-admission)
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/agoge-forger?branch=main)
- [Repository revision reviewed](https://github.com/rmems/agoge-forger/tree/67c6df59e6946c7408ec9e20ca9fec6e14248c9c)

*Wiki updates by Codex (OpenAI).*
