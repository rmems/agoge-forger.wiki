
# Dataset Ingestion & Preprocessing

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/agoge_forger/datasets.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py)

</details>

The `agoge-forger` data pipeline is designed to transform raw JSONL files into standardized Hugging Face `Dataset` objects suitable for Supervised Fine-Tuning (SFT). The pipeline handles schema normalization, chat template application, and tokenization diagnostics to ensure data consistency before training begins.

## Pipeline Overview

The ingestion process revolves around a streaming generator that validates and transforms each row of input data. By utilizing `Dataset.from_generator`, the system maintains a low memory footprint even when processing large datasets [src/agoge_forger/datasets.py:47-62](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py).

### Data Flow Diagram

The following diagram illustrates the transition from raw "Natural Language Space" (JSONL files) into the "Code Entity Space" managed by the `agoge_forger.datasets` module.

**Dataset Ingestion Flow**
```mermaid
graph TD
    subgraph "Natural Language Space (Input)"
        A["JSONL File"] --> B["Line 1: {'text': ...}"]
        A --> C["Line 2: {'messages': ...}"]
        A --> D["Line 3: {'instruction': ...}"]
    end

    subgraph "Code Entity Space (agoge_forger.datasets)"
        E["load_jsonl_dataset()"] --> F["gen() Generator"]
        F --> G["json.loads()"]
        G --> H["normalize_row()"]
        
        subgraph "Normalization Logic"
            H --> I{"Schema Check"}
            I -- "text" --> J["Raw String"]
            I -- "messages" --> K["apply_chat_template()"]
            I -- "instruction" --> L["Instruction/Input/Output Format"]
        end
        
        J & K & L --> M["Dataset.from_generator()"]
    end

    M --> N["Hugging Face Dataset Object"]
```
Sources: [src/agoge_forger/datasets.py:11-44](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py), [src/agoge_forger/datasets.py:47-62](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py)

## Schema Normalization

The core of the ingestion logic resides in `normalize_row()`. This function acts as a polymorphic handler for three distinct data formats, ensuring that regardless of the input structure, the output is a uniform dictionary containing a `"text"` key [src/agoge_forger/datasets.py:11-12](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py).

| Supported Format | Key Fields | Processing Logic |
| :--- | :--- | :--- |
| **Raw Text** | `text` | Passed through directly after string type validation [src/agoge_forger/datasets.py:12-15](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py). |
| **Chat/Messages** | `messages` | Validates roles (`user`, `assistant`, `system`, `tool`). Applies `tokenizer.apply_chat_template` if available; otherwise, falls back to basic string concatenation [src/agoge_forger/datasets.py:16-32](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py). |
| **Instruction** | `instruction`, `input`, `output` | Formats fields into a structured "Instruction/Input/Output" string [src/agoge_forger/datasets.py:33-40](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py). |

For a deep dive into role validation, template application, and specific error handling for these schemas, see **[JSONL Loading & Schema Normalization](5.1-JSONL-Loading-Schema-Normalization)**.

Sources: [src/agoge_forger/datasets.py:11-44](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py)

## Dataset Diagnostics

Before initiating a training run, it is critical to understand the token distribution of the training data to configure `max_seq_length` correctly. The `dataset_stats()` function provides these insights by loading only the model's tokenizer (no model weights, since #174) and calculating sequence lengths across the entire dataset [src/agoge_forger/datasets.py:121-159](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py).

**Token Analysis Flow**
```mermaid
graph LR
    subgraph "transformers"
        A["AutoTokenizer.from_pretrained()"]
    end

    subgraph "agoge_forger.datasets"
        B["dataset_stats()"]
        C["load_jsonl_dataset()"]
        D["tokenizer()"]
    end

    A -- "Returns Tokenizer" --> B
    C -- "Yields Normalized Rows" --> B
    B --> D
    D -- "input_ids" --> E["numpy statistics (Max/Mean/Min)"]
```
Sources: [src/agoge_forger/datasets.py:121-159](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py)

The diagnostics pipeline reports:
*   **Total Rows:** Count of valid JSONL entries [src/agoge_forger/datasets.py:79](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py).
*   **Max/Mean/Min Tokens:** Statistics derived from the actual tokenizer associated with the `model_id` using `numpy` [src/agoge_forger/datasets.py:78-82](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py).

For details on executing these checks via the CLI and interpreting the output, see **[Dataset Statistics & Diagnostics](5.2-Dataset-Statistics-Diagnostics)**.

## Related Components

*   **Training Entry Point:** The `load_jsonl_dataset` function is a primary dependency for the SFT training loop, ensuring data is prepared as a generator for `Dataset.from_generator` [src/agoge_forger/datasets.py:47-62](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py).

## Frozen Splits & Paired Evaluation (#123)

For reproducible evaluation, agoge **freezes source-level task identity before
any model-specific rendering or tokenization**. The authoritative runtime schema
is `SplitManifest` in `agoge_forger.split_contract`, version
`agoge.split-manifest.v1`
[docs/frozen_split_and_eval_contracts.md:1-6](https://github.com/rmems/agoge-forger/blob/main/docs/frozen_split_and_eval_contracts.md).

*   **Curated sources**: every source record must carry `canonical_id`,
    `lineage_id`, and pre-rendered `text` (exact model-independent content).
    New frozen sources *reject* `messages` and `instruction`/`output` rows —
    downstream tokenizer templates and serializers render them differently —
    so canonical identity and split membership stay independent of model,
    tokenizer, and serializer [docs/frozen_split_and_eval_contracts.md:14-24](https://github.com/rmems/agoge-forger/blob/main/docs/frozen_split_and_eval_contracts.md).
*   **CLI**: `agoge freeze-split` materializes one frozen snapshot
    (added #123, 2026-09-05) and `agoge held-out-eval` runs the paired
    base-vs-SFT canary against it (added #140, 2026-09-11).

## Consumer Contract Gate (#151)

`agoge consumer-contract` parses sample derivatives through the current dataset
parser **without training** — a parser gate for operation-prometheus consumers
that proves the consumer contract holds for artifacts operation-prometheus will
ingest (added #151, 2026-09-12) [src/agoge_forger/_cli_consumer.py](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/_cli_consumer.py).
*   **Path Resolution:** Uses `resolve_existing_path` from `path_safety.py` to ensure dataset files exist before attempting to stream [src/agoge_forger/datasets.py:8](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py), [src/agoge_forger/datasets.py:48](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py).
*   **Tokenizer Integration:** Statistics generation loads just the tokenizer with `AutoTokenizer.from_pretrained` (optionally pinned with `--revision`) instead of `load_base_model`, so counting tokens never loads causal-LM weights (#174) [src/agoge_forger/datasets.py:121-143](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py).

Sources: [src/agoge_forger/datasets.py:8](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py), [src/agoge_forger/datasets.py:47-48](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py), [src/agoge_forger/datasets.py:65-69](https://github.com/rmems/agoge-forger/blob/main/src/agoge_forger/datasets.py)

---

*Last updated: 2026-09-16*
*Updated by: KAI (Muse) — wiki refresh 2026-09-16*
*Package tip reference: `e126142` (main @ 0.1.0)*

## Offline completion admission

The offline completion-admission gate measures each row with the trainer's tokenizer and special-token configuration, including terminal EOS. The inclusive limit admits exact-budget rows. Frozen-text mode preserves accepted source lines, and emits the admitted shard, a per-line decision log, and a report with token lengths and input/output/tokenizer hashes. The opt-in compact lane handles SEARCH/REPLACE completion records under its separate validation contract. Run admission before materializing a new frozen split. Evaluation contracts support v1 and v2 through version dispatch.

[docs/completion-admission.md](https://github.com/rmems/agoge-forger/blob/67c6df59e6946c7408ec9e20ca9fec6e14248c9c/docs/completion-admission.md) | [docs/frozen_split_and_eval_contracts.md](https://github.com/rmems/agoge-forger/blob/67c6df59e6946c7408ec9e20ca9fec6e14248c9c/docs/frozen_split_and_eval_contracts.md)
