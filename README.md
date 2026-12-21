# Arabic NLU Engine

An Arabic Natural Language Understanding (NLU) engine for a **Students & Careers Assistant**. The project aims to identify a user's intent and extract relevant information (slots) from Arabic messages written in Modern Standard Arabic (MSA), Arabic dialects, Arabizi, and mixed Arabic-English text.

## Project Overview

The project compares two approaches to Arabic NLU:

1. **Fine-tuned Arabic BERT:** AraBERT v2 for intent classification and BIO-based slot filling.
2. **Local LLM:** An LLM served locally through Ollama, using zero-shot and few-shot prompting with structured JSON validation.

Both approaches will be evaluated using the same held-out test set.

## Supported Intents

The project defines 10 intents:

- `ask_major_info`
- `ask_university_info`
- `ask_admission_score`
- `ask_tuition_fees`
- `ask_scholarship`
- `ask_study_plan`
- `ask_internship`
- `ask_job_opportunities`
- `ask_job_requirements`
- `out_of_scope`

## Slot Types

The project defines seven slot types:

- `major_name`
- `university_name`
- `city`
- `job_title`
- `degree_level`
- `date`
- `skill`

The schema is available in [`config/schema.json`](config/schema.json). Slot token labels use the BIO scheme (`B-`, `I-`, `O`) during model preparation.

## Dataset

The labelled dataset contains 1,650 examples across three splits:

| Split | Examples | Purpose |
|---|---:|---|
| Train | 1,100 | Model training and eligible few-shot example source |
| Dev | 250 | Validation, tuning, and model selection |
| Test | 300 | Final evaluation only |
| **Total** | **1,650** | |

The examples cover MSA, Arabic dialects, Arabizi, and Arabic-English code-switching.

### Dataset files

- `data/dataset.csv`: Train and Dev examples.
- `data/test.csv`: Separate held-out Test examples.
- `data/dataset_template.csv`: CSV template for adding labelled examples.
- `data/README.md`: Dataset structure, columns, and split policy.

**Test-set policy:** Do not use Test examples for model training, few-shot prompt examples, prompt tuning, or model selection. Use Test only for final evaluation.

## Annotation and Preprocessing

Each message receives exactly one intent. Only explicitly stated slot values are annotated; missing values must not be inferred. Detailed rules are documented in [`docs/annotation_guidelines.md`](docs/annotation_guidelines.md).

Planned Arabic normalization:

- Remove diacritics.
- Remove Tatweel.
- Normalize Alef forms (`أ`, `إ`, `آ`) to `ا`.

Apply normalization consistently to training data, model outputs, and evaluation labels.

## Planned Architecture

1. Data preparation, annotation, normalization, and split validation.
2. Fine-tune AraBERT v2 for intent classification and slot filling.
3. Build a local LLM baseline through Ollama with zero-shot and few-shot prompting.
4. Provide a unified `parse(text, model)` interface.
5. Evaluate and compare both approaches.
6. Build an interactive Gradio demo.

## Evaluation Metrics

The planned evaluation includes:

- Intent Accuracy and Macro-F1.
- Slot F1 on `(type, value)` pairs.
- Full-message accuracy.
- Out-of-scope recall.
- Inference latency (p50 and p95).
- Invented slot value rate for the LLM.
- Error analysis across language styles.

## Repository Structure

```text
arabic-nlu-engine-final/
├── config/
│   └── schema.json
├── data/
│   ├── README.md
│   ├── dataset.csv
│   ├── dataset_template.csv
│   └── test.csv
├── docs/
│   └── annotation_guidelines.md
└── README.md
```

## Project Status

**Milestone 1 – Labelled Dataset:** Dataset preparation and documentation are complete. Model training, evaluation, and the demo are planned for subsequent milestones.

## Project Information

- **Project:** Arabic NLU Engine
- **Domain:** Students & Careers Assistant
- **Level:** Intermediate
- **Duration:** 4 weeks
