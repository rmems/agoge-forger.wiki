<!-- DeepWiki source=rmems/agoge-forger branch=main locale=en commit=cc020b8b generated_at=2026-07-29T06:07:27.878146 -->

# Infrastructure & CI/CD

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [infra/README.md](https://github.com/rmems/agoge-forger/blob/main/infra/README.md)
- [infra/terraform/README.md](https://github.com/rmems/agoge-forger/blob/main/infra/terraform/README.md)

</details>



The `agoge-forger` project includes comprehensive infrastructure-as-code (IaC) and automated CI/CD pipelines to support GPU-accelerated training and cross-language development. The infrastructure layer is built on **Terraform**, providing scaffolds for major cloud providers, while the automation layer utilizes **GitHub Actions** to validate Python, Rust, and Julia components.

### Cloud Infrastructure Overview

The `infra/` directory contains optional HCL/Terraform scaffolds designed to deploy GPU-equipped compute nodes for training workloads [infra/README.md:1-7](https://github.com/rmems/agoge-forger/blob/main/infra/README.md). These configurations automate the provisioning of hardware and the initialization of the software stack required for LLM fine-tuning.

The infrastructure is organized into reusable components and environment-specific configurations:
*   **Modules**: Reusable Terraform components located in `infra/terraform/modules/` [infra/terraform/README.md:3-3](https://github.com/rmems/agoge-forger/blob/main/infra/terraform/README.md).
*   **Environments**: Provider-specific configurations for AWS, Azure, DigitalOcean, and IBM Cloud located in `infra/terraform/environments/` [infra/terraform/README.md:4-4](https://github.com/rmems/agoge-forger/blob/main/infra/terraform/README.md).
*   **State Management**: Uses local state by default, with a roadmap to migrate to HCP Terraform remote state [infra/terraform/README.md:6-7](https://github.com/rmems/agoge-forger/blob/main/infra/terraform/README.md).
*   **Cloud-Init Scripts**: Shell scripts that handle NVIDIA driver installation and container runtime setup (e.g., `setup-nvidia-container.sh`, `setup-python-gpu.sh`).

For details on provisioning GPU nodes and using the `make tf-validate` command, see [Cloud Infrastructure (Terraform)](9.1-Cloud-Infrastructure-Terraform).

**Sources:** [infra/README.md:1-7](https://github.com/rmems/agoge-forger/blob/main/infra/README.md), [infra/terraform/README.md:1-8](https://github.com/rmems/agoge-forger/blob/main/infra/terraform/README.md)

### CI/CD Workflows

The repository uses GitHub Actions to maintain code quality and verify functionality across its multi-language codebase. These workflows are triggered on push, pull request, or manual dispatch. A primary component is the `python_smoke_test.yml`, which allows for manual triggering with configurable model IDs and workload types (inference, eval, or inspect).

| Workflow | Purpose | Key Actions |
| :--- | :--- | :--- |
| **Python Smoke Test** | Validates core training/eval logic. | Runs `scripts/smoke_test.py` with `uv`, executes model inspection, and performs a "smoke" run with artifact uploads. |
| **Rust Smoke Test** | Ensures safety of Rust tools. | Runs `cargo check`, `clippy`, `fmt`, and `test` within the `rust-tools/` workspace. |
| **Julia Smoke Test** | Validates Julia integrations. | Verifies environment for future SpikenautDistill.jl integrations. |
| **Security Scan** | Identifies vulnerabilities. | Runs Snyk SCA, `pytest`, and `cargo clippy`. |

For details on workflow triggers, artifact retention (set to 14 days for smoke tests), and dispatch inputs, see [GitHub Actions Workflows](9.2-GitHub-Actions-Workflows).

**Sources:** [infra/README.md:1-7](https://github.com/rmems/agoge-forger/blob/main/infra/README.md), [infra/terraform/README.md:1-8](https://github.com/rmems/agoge-forger/blob/main/infra/terraform/README.md)

### System Mapping: Infrastructure to Code

The following diagram illustrates how the Infrastructure and CI/CD components interact with the codebase and external cloud providers.

**Infrastructure & Pipeline Architecture**
```mermaid
graph TD
    subgraph "Cloud_Infrastructure_Space"
        TF["Terraform_HCL"] -- "provisions" --> GPU_NODE["GPU_Instance"]
        SH["setup-training-node.sh"] -- "configures" --> GPU_NODE
    end

    subgraph "Code_Entity_Space"
        MAKE["Makefile"] -- "executes" --> TF_VAL["make tf-validate"]
        GHA["python_smoke_test.yml"] -- "runs" --> SMOKE["scripts/smoke_test.py"]
        SMOKE -- "calls" --> TRAIN["agoge train-qlora"]
        SMOKE -- "calls" --> EVAL["agoge smoke-eval"]
    end

    subgraph "Artifact_Space"
        GHA -- "uploads" --> ARTS["smoke-test-artifacts"]
        SMOKE -- "generates" --> MANIFEST["manifest.json"]
    end

    TF_VAL -.-> TF
    GPU_NODE -.-> TRAIN
    MANIFEST -.-> ARTS
```
**Sources:** [infra/README.md:1-7](https://github.com/rmems/agoge-forger/blob/main/infra/README.md), [infra/terraform/README.md:1-8](https://github.com/rmems/agoge-forger/blob/main/infra/terraform/README.md)

### Infrastructure Integration Map

This diagram bridges the high-level cloud concepts to the specific file entities that manage them within the repository.

**Entity Mapping: IaC and Automation**
```mermaid
graph LR
    subgraph "Natural_Language_Space"
        direction TB
        "Provisioning"
        "Environment_Setup"
        "CI_Validation"
    end

    subgraph "Code_Entity_Space"
        direction TB
        "Provisioning" --> INFRA_DIR["infra/terraform/environments/"]
        "Environment_Setup" --> MODULES["infra/terraform/modules/"]
        "CI_Validation" --> WORKFLOWS[".github/workflows/"]
    end
```
**Sources:** [infra/README.md:1-7](https://github.com/rmems/agoge-forger/blob/main/infra/README.md), [infra/terraform/README.md:1-8](https://github.com/rmems/agoge-forger/blob/main/infra/terraform/README.md)

---

### Sub-pages
*   **[Cloud Infrastructure (Terraform)](9.1-Cloud-Infrastructure-Terraform)**: Detailed documentation of the Terraform modules, cloud-init scripts for NVIDIA/GPU setup, and provider-specific environment configurations.
*   **[GitHub Actions Workflows](9.2-GitHub-Actions-Workflows)**: Deep dive into the CI pipelines, including Python smoke tests (inference/eval/inspect), Rust workspace validation (cargo clippy/test), Julia integration tests, and security scanning.

---

*Last updated: 2026-07-30*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7c145871` (main @ 0.1.0)*
*DeepWiki commit: `cc020b8b` · generated 2026-07-29T06:07:27.878146*
