# Dataset Documentation

This directory contains the labelled Arabic dataset for the Students & Careers Assistant NLU engine.

## Dataset overview

The dataset contains 1,650 labelled messages:

| Split | Examples | Purpose |
|---|---:|---|
| Train | 1,100 | Model training and eligible few-shot example source |
| Dev | 250 | Validation, tuning, and model selection |
| Test | 300 | Final evaluation only |
| **Total** | **1,650** | |

The examples cover Modern Standard Arabic (MSA), Arabic dialects, Arabizi, and Arabic-English code-switching.

## Files

- `dataset.csv`: Contains Train and Dev examples.
- `test.csv`: Contains the held-out Test examples.
- `dataset_template.csv`: Header-only template for adding labelled examples.

## CSV columns

| Column | Description |
|---|---|
| `id` | Unique example identifier. |
| `text` | Original user message. |
| `intent` | One intent label from the project schema. |
| `slots_json` | Explicitly extracted slot values in JSON format. |
| `language_style` | MSA, Dialect, Arabizi, or Mixed. |
| `source` | Example source, such as LLM-generated or Manual. |
| `split` | Train, Dev, or Test. |
| `review_status` | Annotation review status. |

## Annotation schema

The project uses 10 intent labels and seven slot types. The canonical labels are defined in [`../config/schema.json`](../config/schema.json).

Slot types:

- `major_name`
- `university_name`
- `city`
- `job_title`
- `degree_level`
- `date`
- `skill`

For token-level slot labelling, the project uses BIO tags: `B-{slot}`, `I-{slot}`, and `O`.

## Annotation guidelines

- Assign exactly one intent to each message.
- Extract only slot values explicitly present in the message.
- Do not infer missing slot values.
- Preserve the original wording of extracted values.
- Apply consistent Arabic normalization during model preparation and evaluation.

See [`../docs/annotation_guidelines.md`](../docs/annotation_guidelines.md) for the complete rules.

## Normalization

The agreed normalization rules are:

- Remove Arabic diacritics.
- Remove Tatweel (`ـ`).
- Normalize Alef forms (`أ`, `إ`, `آ`) to `ا`.

Apply the same rules to the input text and evaluation labels.

## Split policy and data leakage prevention

- **Train:** May be used for model training and as the source of few-shot examples.
- **Dev:** May be used for validation, tuning, and model selection.
- **Test:** Must remain isolated and must not be used for training, few-shot examples, prompt tuning, or model selection. Use it only for final evaluation.

## Quality checks

Before training and final evaluation, check CSV parsing, JSON validity, unique IDs, allowed intent and slot labels, duplicates, split assignments, and possible Train/Dev/Test overlap. All labels must receive human verification.
