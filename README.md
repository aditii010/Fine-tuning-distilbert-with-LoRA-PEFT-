# Security alert severity classifier: LoRA on DistilBERT

LoRA fine-tuning of `distilbert-base-uncased` that sorts security alert text into four severity levels. Only 741,124 of
67.7 million parameters are trained (1.09%), and the saved adapter is 0.7 MB next to a 268.6 MB merged model.

| Label | Class | Meaning |
|---|---|---|
| 0 | `benign` | normal activity |
| 1 | `anomaly` | suspicious but unconfirmed |
| 2 | `threat` | confirmed malicious intent |
| 3 | `critical` | active attack or breach |

## Why

Security analysts see thousands of alerts a day. A small classifier that ranks them by severity can surface critical
alerts first, cut time spent on benign ones, and decide which alerts are worth an expensive LLM call in a larger
triage agent.

## Setup

| | |
|---|---|
| Base model | `distilbert-base-uncased` with a 4-class head |
| LoRA | r = 8, alpha = 16, dropout 0.1, on `q_lin` and `v_lin` |
| Training | 5 epochs, batch 16, learning rate 2e-4, FP16 on a Tesla T4 |
| Training time | 11.3 s |
| Data | 800 rows, 200 per class, split 640 / 80 / 80 (stratified) |

## Results

On the 80 test rows, 20 per class:

| Class | Precision | Recall | F1 |
|---|---|---|---|
| benign | 1.00 | 1.00 | 1.00 |
| anomaly | 0.86 | 0.95 | 0.90 |
| threat | 0.94 | 0.85 | 0.89 |
| critical | 1.00 | 1.00 | 1.00 |
| **Accuracy** | | | **0.95** |

All four errors are `anomaly` and `threat` mistaken for each other. Nothing is wrongly labelled `benign` or
`critical`.

## Read this before trusting the 95%

The dataset is synthetic: 40 hand-written sentences per class, each repeated five times to make 800 rows. The split
is random, so test rows are sentences the model also saw in training. The 95% shows how well LoRA fits this sentence
set, not how the model would do on real SIEM alerts. The next step is to split on unique sentences and to test on real
alert text.

## Files

- `LLM_fine_tuning_LoRA_PEFT.ipynb`: data, tokenization, LoRA training, test report, confusion matrix, training
  curves, and export of the adapter and the merged model.

---

More of my GPU and LLM systems work: [github.com/aditii010](https://github.com/aditii010)
