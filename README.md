# Crop disease detector (ViT + LoRA)

Work in progress. A Vision Transformer (`google/vit-base-patch16-224-in21k`) fine-tuned with LoRA
to name tomato leaf diseases from a photo, using the tomato classes of the PlantVillage dataset.

The plan is to compare head-only training, LoRA at ranks 4, 8 and 16, and full fine-tuning,
then ship a Gradio demo on Hugging Face Spaces.

## Progress
- [x] Day 0: setup (Kaggle and Colab GPUs, libraries checked) — see `notes/day-00.md`
- [ ] Learning: neural networks, PyTorch, transformers, LoRA
- [ ] `data.py`, `model.py`, `train.py`
- [ ] Comparison experiment
- [ ] `evaluate.py`, Gradio demo, final README

## Layout
- `notes/`: what I learn each day
- `notebooks/`: Kaggle and Colab notebooks
