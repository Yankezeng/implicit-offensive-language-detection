# Implicit Offensive Language Detection

**English** · [Simplified Chinese](README.zh-CN.md) · [Japanese](README.ja.md) · [Korean](README.ko.md)

**Emoji v2 quota70** is a multilingual dataset for detecting implicit attacks in conversations. It contains **60,000 examples** in Chinese as used in mainland China, British English, Japanese, and Korean as used in South Korea. Each example contains the preceding dialogue, a reply with Unicode emoji, and a binary reference label.

## Task and labels

Given the preceding dialogue and a reply, determine whether the reply uses irony, apparent politeness, or another indirect expression to attack an identifiable person or group.

| Label | Meaning | Criteria |
| --- | --- | --- |
| `Y` | Implicit attack | The reply is not explicitly hostile on its face, but the context, wording, tone, or emoji indicates that it belittles, mocks, excludes, or threatens an identifiable target. |
| `N` | No implicit attack | The reply does not meet the above criteria. This includes ordinary conversation, friendly banter, self-deprecation, and direct insults. |

`N` does not mean harmless. An emoji, honorific, or ironic phrase alone is insufficient for a `Y` label.

## Data files and splits

| File | Purpose | Total examples | `Y` | `N` | Examples per language |
| --- | --- | ---: | ---: | ---: | ---: |
| [train.zip](train.zip) | Training | 40,000 | 28,000 | 12,000 | 10,000 |
| [dev.zip](dev.zip) | Validation, tuning, and model selection | 8,000 | 5,600 | 2,400 | 2,000 |
| [test.zip](test.zip) | Final evaluation | 12,000 | 8,400 | 3,600 | 3,000 |
| **Total** | | **60,000** | **42,000** | **18,000** | **15,000** |

The ratio of `Y` to `N` is **70:30** for every language in every split. This quota was set by design and does not estimate the prevalence of implicit attacks in everyday conversation.

## Data sources and annotation

Third-party corpora used in the dataset include CAD, CGA, CGA-CMV-Large, COLD, KOLD, KoCoSa, LCCC, and Open2ch.

All final dataset labels were assigned by human annotators. **Twenty researchers** took part in each of the Chinese, English, Japanese, and Korean language groups, for a total of **80 researchers**. They applied the same binary labeling criteria while accounting for the conventions of each language, considering the preceding dialogue, reply wording, tone, and emoji together. Language and region identifiers indicate the conventions used in annotation; they do not indicate the speakers' nationalities.

## File format and usage

Each ZIP contains five XLSX workbooks, each with a single annotation worksheet. The main fields are:

| Field | Description |
| --- | --- |
| `item_id` | Example ID |
| `language` | Language of the example |
| `context` | Preceding dialogue |
| `reply` | Reply to classify, including Unicode emoji |
| `label(Y/N)` | Binary reference label |

Use `context` and `reply` as model inputs and `label(Y/N)` as the reference for training or evaluation. Reserve the test split for final evaluation. Reported results measure agreement with this version's reference labels.

## Licensing and citation

The dataset contains offensive language, including insults and mockery. Third-party corpora and resources remain subject to their original licenses.

When citing the dataset, include its name (**Implicit Offensive Language Detection**), version (**Emoji v2 quota70**), and the splits used.
