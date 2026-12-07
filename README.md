# MARROWS-AI — Automated Bone Marrow Cell Quantification System

> **1st Place — Research Category, PIT IPD 2025**  
> **Status:** Ongoing Interdisciplinary Research Collaboration (Medical Clinicians & ML Engineering Team)

MARROWS-AI is an end-to-end medical computer vision system built to help hematology practitioners localize and quantify **17 fine-grained bone marrow cell lineages** from microscopy slides—bridging experimental YOLO segmentation workflows with a reproducible, no-code clinical verification interface.

## Collaboration & Role Breakdown

- **Medical Clinicians:** Microscopy slide curation, hematological lineage taxonomy, and iterative clinical annotation consensus.
- **ML Research Teammates:** Iterative model training experiments (evolving from YOLOv8 to YOLO11n-seg), CBAM attention modules (`configs/model_configs/yolov11_cbam.yaml`), and Optuna hyperparameter studies.
- **Ahmad Fariz (Software & ML Systems Engineer):** End-to-end systemization, reproducible Conda/pip environment packaging (`env/`), Dockerized FastAPI inference service (`/predict/json`, `/predict/image`, `/predict/both`), SvelteKit side-by-side clinical verification interface, and Hugging Face model distribution.

## Baseline Metrics (`YOLO11n-seg`, 17 Classes, 150 Epochs @ 640px)

| Metric | Value | Context |
| :--- | :---: | :--- |
| **mAP@50 (Box / Mask)** | **37.2% / 37.1%** | Baseline across 17 fine-grained lineages with severe class imbalance & morphological overlap (ongoing dataset curation) |
| **mAP@50–95 (Box / Mask)** | **29.3% / 27.6%** | Evaluated on held-out clinical microscopy validation slides |
| **Box Recall / Precision** | **45.5% / 35.4%** | Exposed alongside raw per-cell confidence scores for human-in-the-loop clinical verification |
| **Inference Latency** | **46.8 ms / slide** | Measured via containerized FastAPI serving `best.pt` |

## Project Structure

```
MARROWS/
├── configs/        # Model & CBAM attention YAML configs
├── env/            # Reproducible Conda (environment.yml) & venv setup scripts
├── models/         # Pretrained & tuned checkpoints
├── notebooks/      # Step-by-step training, Optuna & CBAM experiment notebooks
└── main.py         # Entry-point workflow script
```

## Quick Start

```bash
# Option 1: Conda (recommended)
cd env/
conda env create -f environment.yml
conda activate yolov8-bone

# Option 2: pip / venv
bash env/setup_venv.sh
```

Run `notebooks/training/01_data_preparation.ipynb` followed by `notebooks/training/02_train_yolo.ipynb` to reproduce training on YOLO-formatted microscopy datasets.

## Artifacts & Links

- **Trained Weights (`best.pt`):** [huggingface.co/ahmadfariz11/marrows-yolo](https://huggingface.co/ahmadfariz11/marrows-yolo)
- **Portfolio:** [ahmedamedfz.github.io](https://ahmedamedfz.github.io)
