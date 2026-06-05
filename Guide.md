# VibeVoice (Community) — Guide

## Clone the repository

```bash
git clone https://github.com/vibevoice-community/VibeVoice.git
cd VibeVoice
```

## Create and activate a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

## Install dependencies

```bash
pip install --upgrade pip
pip install -e .
```

```bash
pip install --upgrade pip setuptools wheel
pip install flash-attn --no-build-isolation
```

## Run inference from a file

We provide some LLM generated example scripts under `demo/text_examples/` for demo.

### 1 speaker

```bash
python demo/inference_from_file.py --model_path vibevoice/VibeVoice-7B --txt_path demo/text_examples/1p_abs.txt --speaker_names Alice
```

### Or more speakers

```bash
python demo/inference_from_file.py --model_path vibevoice/VibeVoice-7B --txt_path demo/text_examples/2p_music.txt --speaker_names Alice Frank
```

### Load a fine-tuned LoRA checkpoint

```bash
python demo/inference_from_file.py --model_path vibevoice/VibeVoice-7B --txt_path demo/text_examples/1p_abs.txt --speaker_names Alice --checkpoint_path path/to/checkpoint
```

### Disable voice cloning (skip speech prefill)

```bash
python demo/inference_from_file.py --model_path vibevoice/VibeVoice-7B --txt_path demo/text_examples/1p_abs.txt --speaker_names Alice --disable_prefill
```

## Monitor GPU usage

```bash
watch -n 1 nvidia-smi
```
