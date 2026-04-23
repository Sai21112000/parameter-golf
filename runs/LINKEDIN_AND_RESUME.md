# Portfolio and resume copy-paste

Replace nothing unless you have newer metrics or a different fork URL.

**Project link (GitHub fork):**  
https://github.com/Sai21112000/parameter-golf/tree/runs/runpod-baseline-repro

---

## LinkedIn — Featured / Projects (short)

**OpenAI Parameter Golf — CUDA baseline (RunPod)**  
Reproduced end-to-end training with PyTorch `torchrun` on an NVIDIA H100 (RunPod), FineWeb `sp1024` cached dataset, default challenge `train_gpt.py` flow. Logged `val_bpb` under the default ~10 minute wall-clock training cap. Fork: github.com/Sai21112000/parameter-golf

---

## LinkedIn — Longer description (optional)

Participating in OpenAI’s Parameter Golf challenge (extreme parameter-budget language modeling). Set up the official RunPod template, pulled cached FineWeb data, and ran `torchrun` training on H100 hardware. Documented `final_int8_zlib_roundtrip_exact` validation metrics for wall-clock capped runs. Repository tracks reproduction notes only; not positioned as leaderboard SOTA.

---

## Resume bullets (1–2)

- Reproduced **OpenAI Parameter Golf** CUDA training pipeline on **RunPod (NVIDIA H100)** using **PyTorch** `torchrun` and cached **FineWeb sp1024** data; captured **`val_bpb` ~1.345** (`final_int8_zlib_roundtrip_exact`) under default **~10 min wall-clock** training cap per upstream `train_gpt.py`.

- Maintained a **public GitHub fork** with branch **`runs/runpod-baseline-repro`** documenting commands, metrics, and submission vs portfolio scope ([fork](https://github.com/Sai21112000/parameter-golf)).

---

## Phrasing to avoid (unless true later)

- “Beat baseline / SOTA / top leaderboard”
- Implied parity with published ~1.22 naive baseline without matching config and full reporting
