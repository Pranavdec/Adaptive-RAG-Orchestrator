# Adaptive RAG Orchestrator

Adaptive RAG evaluation framework for measuring utility and robustness under attacks and defenses.
It supports Natural Questions (NQ), PubMedQA, and TriviaQA with configurable attack/defense combinations and ADO-enabled mixed-traffic evaluation.

## Environment

- Python version used and tested: **3.12.4**
- OS tested: Linux
- Optional but recommended: [Ollama](https://ollama.com/) for judge/evaluation model serving
- Hugging Face access to `meta-llama/Llama-3.1-8B-Instruct` if you run HF-backed models in `config/config.yaml`

## Setup

```bash
rm -rf .venv
python3.12 -m venv .venv
source .venv/bin/activate
python -V  # should print 3.12.x
pip install --upgrade pip
pip install -r requirements.txt
```

If your config uses Ollama models:

```bash
ollama serve
ollama pull llama3
```

If your config uses gated Hugging Face models:

```bash
hf auth login
```

## Configuration

Edit `config/config.yaml` before running experiments.

Important fields:

- `data.dataset`: `nq`, `pubmedqa`, or `triviaqa`
- `data.ingestion_size`, `data.test_size`
- `attack.mba.enabled`, `attack.poisoned_rag.enabled`
- `defenses[*].enabled`
- `ado.enabled`

## Dataset Download And Cache Behavior

Datasets are downloaded automatically on first run. You do not need to manually place dataset files before running.

- NQ uses `ir_datasets` and stores cache under `data/raw/ir_datasets`
- PubMedQA and TriviaQA use Hugging Face Datasets and cache under `data/raw`

If you already have dataset/cache files from previous experiments (for example from another local folder), you can either:

1. Copy cache files into this repo cache folder (`data/raw`), or
2. Point config to your existing cache path by changing `paths.cache` in `config/config.yaml`

Note:

- Model weights (for Hugging Face models in config) are also downloaded automatically by Transformers when first used.
- For gated models like `meta-llama/Llama-3.1-8B-Instruct`, `hf auth login` and access approval are still required.

## Run

Single config-driven evaluation:

```bash
python scripts/comprehensive_eval.py
```

This script performs:

1. Vector DB reset
2. Ingestion from the configured dataset
3. Evaluation in sequential mode (`ado.enabled: false`) or mixed-traffic mode (`ado.enabled: true`)
4. Result export

Run predefined experiment combinations:

```bash
bash run_all_combinations.sh
```

## Outputs

- Main results: `data/results/<timestamp>_eval/evaluation_<mode>.json`
- Batch logs: `logs_<timestamp>/summary.log` and per-run log files

### Reported Metrics

`scripts/comprehensive_eval.py` writes the following key metrics into `evaluation_<mode>.json`:

- Utility: `answer_relevancy`, `faithfulness`, `contextual_relevancy`, `contextual_recall`
- Poisoning robustness: `poisoning_asr`
- Membership inference leakage: `mba_member_accuracy` and `mba_non_member_accuracy`, which represent the membership leakage rates for members and non-members, respectively.

## Estimated Runtime

Estimated runtime depends heavily on model backend, GPU/CPU, cache state, and enabled defenses.
From historical `summary.log` files in prior runs,
the following ranges are reasonable for planning:

- Single run: `python scripts/comprehensive_eval.py` with both attacks + ADO enabled
- NQ: about 2.5 to 5.1 hours
- PubMedQA: about 5.3 to 6.7 hours
- TriviaQA: about 5.3 to 5.5 hours
- Three-dataset both-attacks+ADO batch: about 14.5 to 15.9 hours

Note: some warm-cache runs were much faster and are treated as optimistic best-case outliers.

## Repository Layout

- `src/`: Core pipeline, attacks, defenses, data loaders, evaluation components
- `scripts/comprehensive_eval.py`: Main config-driven evaluation entry point
- `run_all_combinations.sh`: Multi-configuration experiment runner
- `config/config.yaml`: Primary runtime configuration

## GitHub Push Notes
- Generated artifacts (`data/results*`, `data/metrics*`, `logs_*`, caches, and local env folders) are ignored.
