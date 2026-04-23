# Reproducibility, GitHub, upstream PR, portfolio

## Environment

- **GPU**: NVIDIA H100 80GB (RunPod Parameter Golf template)
- **Image**: `runpod/parameter-golf:latest` (PyTorch + CUDA per template)
- **Repo**: [openai/parameter-golf](https://github.com/openai/parameter-golf)
- **Dataset**: FineWeb cached variant `sp1024` (`data/cached_challenge_fineweb.py`)

## Commands used (pod)

```bash
cd /workspace
git clone https://github.com/openai/parameter-golf.git
cd parameter-golf

# Iteration-friendly subset (example)
python3 data/cached_challenge_fineweb.py --variant sp1024 --train-shards 1

# Or full default shards (README default)
# python3 data/cached_challenge_fineweb.py --variant sp1024

mkdir -p logs
RUN_ID=baseline_sp1024_smoke
DATA_PATH=./data/datasets/fineweb10B_sp1024/ \
TOKENIZER_PATH=./data/tokenizers/fineweb_1024_bpe.model \
VOCAB_SIZE=1024 \
VAL_LOSS_EVERY=0 \
torchrun --standalone --nproc_per_node=1 train_gpt.py 2>&1 | tee "logs/${RUN_ID}.log"
```

Set `RUN_ID` on its own line before `torchrun` so `tee` expands the log name correctly.

## Observed metrics (wall-clock capped runs)

Training stopped with `stopping_early: wallclock_cap` (~600s train wall clock). Example final lines from logs:

```text
final_int8_zlib_roundtrip val_loss:2.2708 val_bpb:1.3449 eval_time:11105ms
final_int8_zlib_roundtrip_exact val_loss:2.27084099 val_bpb:1.34491994
```

These are **pipeline validation** numbers under the default cap, not a leaderboard SOTA claim. The published naive baseline in upstream `records/` is lower `val_bpb` (~1.22) on the official baseline configuration.

## GitHub: fork and push

Upstream is read-only for most contributors. This work lives on a **fork**:

- **Fork**: [https://github.com/Sai21112000/parameter-golf](https://github.com/Sai21112000/parameter-golf)

From a local clone (already on branch `runs/runpod-baseline-repro`):

```bash
git remote add fork https://github.com/Sai21112000/parameter-golf.git   # if not added
git push -u fork runs/runpod-baseline-repro
```

To open a PR on your fork (optional): compare `runs/runpod-baseline-repro` into `main` on GitHub in the fork UI.

## Upstream submission decision (openai/parameter-golf)

**Decision: no pull request to `openai/parameter-golf` at this time.**

Reason:

- Official **SOTA** submissions must beat current best by **0.005 nats** with statistical evidence and a full `records/...` bundle per [README](https://github.com/openai/parameter-golf/blob/main/README.md).
- **Non-record** submissions are possible for novel or well-justified work, but maintainers apply a high bar; a plain repeat of default `train_gpt.py` without a new research story would duplicate existing baseline material.

Revisit only after a clear experiment (with logs + optional `records/` layout) that adds reproducible value.

## LinkedIn / portfolio (copy-paste)

Use the dedicated snippets file: [LINKEDIN_AND_RESUME.md](LINKEDIN_AND_RESUME.md).

Template reference: [RunPod Parameter Golf hub](https://www.console.runpod.io/hub/template/parameter-golf?id=y5cejece4j).
