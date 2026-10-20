
# Infrastructure & CI/CD

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [infra/README.md](https://github.com/rmems/agoge-forger/blob/main/infra/README.md)
- [infra/terraform/README.md](https://github.com/rmems/agoge-forger/blob/main/infra/terraform/README.md)

</details>



The `agoge-forger` project automates validation of its Python/PyTorch core with
GitHub Actions: contract gates (`config_contract_gate.yml`,
`consumer_contract.yml`), the PR quality gate (`pr_quality_gate.yml`: ruff,
mypy, pytest), the Python smoke test, Qodana (`qodana_code_quality.yml`, Python Community linter), and static analysis via **DeepSource**
(Python + secrets analyzers, `.deepsource.toml`). For details, see
[GitHub Actions Workflows](9.2-GitHub-Actions-Workflows).

> **Historical:** the Terraform cloud-infrastructure scaffolds described in
> [Cloud Infrastructure (Terraform)](9.1-Cloud-Infrastructure-Terraform) were
> removed — there is no `infra/` directory at tip. The page is kept for
> provenance.

**Sources:** [.github/workflows/pr_quality_gate.yml:35-46](https://github.com/rmems/agoge-forger/blob/main/.github/workflows/pr_quality_gate.yml), [.deepsource.toml:1-10](https://github.com/rmems/agoge-forger/blob/main/.deepsource.toml)

### CI/CD Workflows

The repository uses GitHub Actions to maintain code quality and verify the Python/PyTorch core. These workflows are triggered on push, pull request, or manual dispatch. A primary component is the `python_smoke_test.yml`, which allows for manual triggering with configurable model IDs and workload types (inference, eval, or inspect).

| Workflow | Purpose | Key Actions |
| :--- | :--- | :--- |
| **Python Smoke Test** | Validates core training/eval logic. | Runs `scripts/smoke_test.py` with `uv`, executes model inspection, and performs a "smoke" run with artifact uploads. |
> **Removed 2026-09-02 (#113):** the Rust and Julia smoke workflows are gone with the PyTorch-core scope change.
| **Static Analysis** | Flags issues and secrets. | DeepSource Python + secrets analyzers (`.deepsource.toml`). |

For details on workflow triggers, artifact retention (set to 14 days for smoke tests), and dispatch inputs, see [GitHub Actions Workflows](9.2-GitHub-Actions-Workflows).

**Sources:** [.github/workflows/pr_quality_gate.yml:35-46](https://github.com/rmems/agoge-forger/blob/main/.github/workflows/pr_quality_gate.yml), [.deepsource.toml:1-10](https://github.com/rmems/agoge-forger/blob/main/.deepsource.toml)

### System Mapping: Infrastructure to Code

The following diagram illustrates how the Infrastructure and CI/CD components interact with the codebase and external cloud providers.

**Infrastructure & Pipeline Architecture**
> **Historical:** the Terraform/IaC nodes in the diagrams below no longer exist
> at tip (no `infra/` directory). They are kept for provenance alongside the
> live CI automation path.

```mermaid
graph TD
    subgraph "Code_Entity_Space"
        GHA["python_smoke_test.yml"] -- "runs" --> SMOKE["scripts/smoke_test.py"]
        SMOKE -- "calls" --> TRAIN["agoge train-qlora"]
        SMOKE -- "calls" --> EVAL["agoge smoke-eval"]
        PRGATE["pr_quality_gate.yml"] -- "runs" --> RUFF["ruff / mypy / pytest"]
    end

    subgraph "Artifact_Space"
        GHA -- "uploads" --> ARTS["smoke-test-artifacts"]
        SMOKE -- "generates" --> MANIFEST["manifest.json"]
    end

    MANIFEST -.-> ARTS
```
**Sources:** [.github/workflows/pr_quality_gate.yml:35-46](https://github.com/rmems/agoge-forger/blob/main/.github/workflows/pr_quality_gate.yml), [.deepsource.toml:1-10](https://github.com/rmems/agoge-forger/blob/main/.deepsource.toml)

### Infrastructure Integration Map

> **Historical:** the IaC entities below were removed (no `infra/` directory at
> tip). Kept for provenance.

This diagram bridges the high-level cloud concepts to the specific file entities that manage them within the repository.

**Entity Mapping: IaC and Automation**
```mermaid
graph LR
    subgraph "Natural_Language_Space"
        direction TB
        n89c3bc["Provisioning"]
        n3ece45["Environment_Setup"]
        nb45bb5["CI_Validation"]
    end

    subgraph "Code_Entity_Space"
        direction TB
        n89c3bc["Provisioning"] --> INFRA_DIR["infra/terraform/environments/"]
        n3ece45["Environment_Setup"] --> MODULES["infra/terraform/modules/"]
        nb45bb5["CI_Validation"] --> WORKFLOWS[".github/workflows/"]
    end
```
**Sources:** [.github/workflows/pr_quality_gate.yml:35-46](https://github.com/rmems/agoge-forger/blob/main/.github/workflows/pr_quality_gate.yml), [.deepsource.toml:1-10](https://github.com/rmems/agoge-forger/blob/main/.deepsource.toml)

---

### Sub-pages
*   **[Cloud Infrastructure (Terraform)](9.1-Cloud-Infrastructure-Terraform)**: Detailed documentation of the Terraform modules, cloud-init scripts for NVIDIA/GPU setup, and provider-specific environment configurations.
*   **[GitHub Actions Workflows](9.2-GitHub-Actions-Workflows)**: Deep dive into the CI pipelines, including Python smoke tests (inference/eval/inspect), Rust workspace validation (cargo clippy/test), Julia integration tests, and security scanning.

---

*Refreshed 2026-10-20 by Wiki Keeper (Grok Bot) from code at `main` @ [`d2f7e46`](https://github.com/rmems/agoge-forger/commit/d2f7e4651b00d8ff376f7e32cade3c92fd9fb7ee) (package `0.1.0`, Python `>=3.14`, through PRs #173, #174, and #179).*
