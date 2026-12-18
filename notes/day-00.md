# Day 0: setup (18 Dec 2026)

## Done
- Kaggle account phone-verified; GPU (Tesla T4) and internet switched on
- Google Colab T4 runtime set up as a backup
- Checked that the libraries for this project import on both

## Library check (`notebooks/00-setup-check.ipynb`)

| | Kaggle | Colab |
|---|---|---|
| torch | 2.11.0+cu130 | 2.14.1+cu130 |
| transformers | 5.20.2 | 5.24.1 |
| datasets | 4.8.5 | 5.0.1 |
| peft | 0.21.2 | 0.22.0 |
| gradio | 6.30.0 | 6.33.1 |
| GPU | Tesla T4 | Tesla T4 |

A test tensor moved to `cuda:0` on both.

Note: on Kaggle, `pip` printed a dependency warning about `dopamine-rl` and `gym`.
It comes from a library Kaggle pre-installs and doesn't affect this project.

## Next
Day 1: how a network learns (3Blue1Brown ch. 1–3) and backpropagation (Karpathy, micrograd).
