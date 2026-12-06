# MEXA experiment notebook (RoBERTa version)

This directory contains the independent Google Colab notebook for the text-only MEXA-inspired experiment. This is the RoBERTa reader/aggregator version. It does not use GPT-4o or DeepSeek APIs.

## Files

- `notebooks/MEXA_Expert_Pool_Size_Extension.ipynb` — experiment notebook using `deepset/roberta-base-squad2`.

## Run the experiment in Google Colab

1. Upload or open `MEXA_Expert_Pool_Size_Extension.ipynb` in Google Colab.
2. The first setup cell installs the required Python packages and the spaCy English model.
3. The default `N_PER_CLASS = 100` evaluates 100 answerable and 100 unanswerable questions (200 total). For a smoke test, reduce this to 5 or 10 per class; restore 100 for the final run.
4. Run all cells from top to bottom. A GPU is helpful but not required; the notebook falls back to CPU when CUDA is unavailable.
5. The notebook downloads SQuAD 2.0, loads `deepset/roberta-base-squad2`, evaluates the full-context baseline and all eight expert-pool configurations, and saves predictions, metrics, plots, and run metadata under `/content/mexa_squad2_results`.
6. Download `mexa_squad2_results.zip` before the Colab runtime ends, or uncomment the optional Google Drive copy cell.

No API keys are needed. RoBERTa inference and the four experts run within the Colab runtime; no paid LLM API is called. The notebook pins Transformers below version 5 because its question-answering `pipeline` interface is not supported in Transformers 5.

## Methodological note

This project is a text-only conceptual reproduction, not an exact reproduction of MEXA's multimodal expert models, model-based selection, or large-reasoning-model aggregation. The adaptation uses four lightweight evidence-extraction experts, a deterministic question-pattern router, and an extractive RoBERTa QA reader that receives the concatenated selected evidence. The full-context RoBERTa condition is the baseline. The extension is a systematic experiment on expert-pool size and composition in SQuAD 2.0. The original paper already recognizes pool size as a design variable, so the report describes this as a controlled empirical study in a different task setting, not the first investigation of pool size.
