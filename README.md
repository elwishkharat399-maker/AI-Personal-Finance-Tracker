# AI-Powered Skin Disease Detection System

### Melanoma Screening Using Transfer Learning, Input-Suitability Gating and Grad-CAM

A two-stage deep learning pipeline for **preliminary melanoma screening** from skin-lesion images. An EfficientNet-B0 *suitability gate* first checks whether the uploaded image is appropriate. Only suitable images reach the EfficientNet-B0 *melanoma classifier*, which returns a benign/malignant outcome, the model probability and a **Grad-CAM** visual explanation. Everything is served through a **FastAPI** backend and a **React + Vite** web interface.

> **Capstone Project Review 3 — Team "The Thinkers"**
> B.Tech CSE (AI & ML), Karnavati University, Gandhinagar — Academic Year 2026–27

> ⚠️ **Medical disclaimer.** This is an academic prototype for AI-assisted *screening* only. It is **not** a medical device and does **not** provide a clinical diagnosis. A "malignant" output is a potentially concerning result that needs professional evaluation, and a "benign" output does not rule out melanoma. Always consult a qualified dermatologist.

---

## Table of Contents

- [Project Evolution](#project-evolution)
- [Problem Statement](#problem-statement)
- [How It Works](#how-it-works)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Datasets](#datasets)
- [Results](#results)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [API Reference](#api-reference)
- [Limitations](#limitations)
- [Roadmap](#roadmap)
- [Team](#team)

---

## Project Evolution

| Original plan | Current system |
|---|---|
| 7-class skin disease classification (HAM10000) | Focused **melanoma screening** (binary) |
| ResNet50 / EfficientNet exploration | **EfficientNet-B0** transfer learning |
| Grad-CAM and web UI planned | Grad-CAM, FastAPI backend and React UI **implemented** |
| No input validation | Separate **image-suitability gate** before classification |

The scope was narrowed, the architecture strengthened, and an end-to-end local prototype was built.

## Problem Statement

> How can AI assist in the preliminary screening of skin lesions for potentially concerning melanoma patterns, while reducing unreliable predictions caused by unsuitable image inputs?

The goal is not just to print "benign" or "malignant". The system forms a controlled workflow: **check suitability → screen suitable lesions → report probability → explain visually.**

## How It Works

```
Upload image
     │
     ▼
Resize 224×224 + ImageNet normalisation
     │
     ▼
Stage 1: Suitability model (EfficientNet-B0)
     │
     ├── Unsupported ──► Pipeline stops, "unsuitable image" message
     │                   (not a statement that melanoma is absent)
     ▼
Stage 2: Melanoma classifier (EfficientNet-B0, threshold 0.40)
     │
     ▼
Grad-CAM (last conv layer) ──► Result shown in web UI
```

1. The user uploads a lesion image in the React interface.
2. The image is resized to 224 × 224 and normalised (mean `[0.485, 0.456, 0.406]`, std `[0.229, 0.224, 0.225]`).
3. The suitability model returns an "unsupported" probability via sigmoid; unsuitable images stop here.
4. The melanoma model returns a malignant probability. Malignant is predicted when it is ≥ **0.40**.
5. Grad-CAM hooks on the final convolutional layer (`blocks[-1][-1].conv_pwl`) produce an attention heat map that is overlaid on the image.
6. The UI shows the outcome, probabilities, suitability status and Grad-CAM overlay.

## Features

- **Input-suitability gate** that blocks irrelevant images instead of forcing a benign/malignant label
- **Binary melanoma screening** with an explicit probability and a tuned decision threshold
- **Grad-CAM explanations** showing which regions influenced the prediction
- **FastAPI inference service** with a `/predict` endpoint and health check
- **React + Tailwind web interface** with result cards, probability display, image comparison and a screening disclaimer
- **Class-imbalance handling** with a positive-class weight in the suitability loss

## Tech Stack

| Layer | Technology |
|---|---|
| Models | PyTorch, torchvision, timm (EfficientNet-B0, ImageNet pretrained) |
| Explainability | Grad-CAM (custom forward/backward hooks) |
| Backend | FastAPI, Uvicorn |
| Frontend | React 19, Vite, TypeScript, Tailwind CSS |
| Image processing | Pillow, OpenCV, NumPy |
| Evaluation | scikit-learn, matplotlib, seaborn |

## Datasets

**Melanoma dataset** — 9,605 labelled training images (5,000 benign / 4,605 malignant)

| Split | Images |
|---|---|
| Train (80%) | 7,684 |
| Validation (20%) | 1,921 |
| Held-out test | 1,000 (500 benign / 500 malignant) |

**Image-suitability dataset** — 21,702 images, stratified 70/15/15 split (`random_state = 42`)

| Split | Suitable | Unsuitable | Total |
|---|---|---|---|
| Train | 13,931 | 1,260 | 15,191 |
| Validation | 2,985 | 270 | 3,255 |
| Test | 2,986 | 270 | 3,256 |
| **Total** | **19,902** | **1,800** | **21,702** |

Training augmentation: random horizontal and vertical flips. The datasets themselves are **not** included in this repository.

## Results

### Melanoma model (1,000-image held-out test set, threshold 0.40)

| Accuracy | Sensitivity | Specificity | Precision | F1 | ROC-AUC | Avg. Precision |
|---|---|---|---|---|---|---|
| 88.80% | 87.80% | 89.80% | 89.59% | 88.69% | 94.62% | 95.73% |

Confusion matrix: **TN 449 · FP 51 · FN 61 · TP 439**

**Training** used two-stage transfer learning:
- *Stage 1:* backbone frozen, head only (1,281 trainable parameters), Adam lr 1e-3, 5 epochs → best val. accuracy 81.05%
- *Stage 2:* last two blocks + conv head unfrozen, AdamW lr 1e-5, weight decay 1e-4, 5 epochs → best val. accuracy 87.35%
- Single-logit head with `BCEWithLogitsLoss`

### Suitability gate

| Metric | Result |
|---|---|
| Best validation accuracy | 91.55% |
| Internal test accuracy | 90.82% |
| Held-out ISIC acceptance (1,921 images) | 99.48% accepted |
| Real-world unsuitable rejection (1,800 images) | 99.94% rejected |

Trained with `BCEWithLogitsLoss` and a positive-class weight of 11.06 to handle the 13,931 : 1,260 imbalance.

## Repository Structure

```
.
├── frontend/                 # React + Vite + Tailwind web interface
│   ├── src/
│   │   ├── components/       # Uploader, ResultCard, GradCamViewer, ProbabilityDisplay, ...
│   │   ├── services/api.ts   # Backend client
│   │   └── types/            # TypeScript types for API results
│   └── package.json
├── models/                   # Trained checkpoints (.pth)
│   ├── melanoma_efficientnet_b0.pth
│   ├── lesion_suitability_efficientnet_b0_realworld.pth
│   └── lesion_suitability_efficientnet_b0_weighted.pth
├── notebooks/
│   └── suitability_model.ipynb   # Suitability gate training and evaluation
├── src/
│   ├── api.py                # FastAPI app, suitability gate, /predict endpoint
│   └── melanoma_model.py     # Melanoma model loading, inference and Grad-CAM
├── requirements.txt
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10+
- Node.js 18+ and npm
- A CUDA-capable GPU is optional (the code falls back to CPU)

### 1. Clone

```bash
git clone https://github.com/elwishkharat399-maker/AI-Powered-Skin-Disease-Detection-System.git
cd AI-Powered-Skin-Disease-Detection-System
```

### 2. Backend

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn src.api:app --host 127.0.0.1 --port 8001 --reload
```

The API runs at `http://localhost:8001`; interactive docs are at `/docs`.

> `requirements.txt` is a full environment export (including Jupyter and CUDA packages). If installation fails on your machine, install the core packages directly:
> `pip install torch torchvision timm fastapi uvicorn python-multipart pillow numpy opencv-python scikit-learn`

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. The frontend calls `http://localhost:8001` by default; to change it, set `VITE_API_URL` in `frontend/.env`. The backend only allows CORS from `http://localhost:5173`.

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API status message |
| GET | `/health` | Health check |
| POST | `/predict` | Upload an image (`multipart/form-data`, field `file`) |

**Suitable image**

```json
{
  "status": "success",
  "prediction": "malignant",
  "malignant_probability": 0.9741,
  "benign_probability": 0.0259,
  "threshold": 0.4,
  "device": "cuda",
  "gradcam": "data:image/png;base64,...",
  "suitability": {
    "suitable_probability": 96.77,
    "unsupported_probability": 3.23,
    "threshold": 50.0
  }
}
```

**Unsuitable image**

```json
{
  "status": "unsupported",
  "prediction": "UNSUPPORTED",
  "message": "This image is not suitable for melanoma screening. Please upload a clear, close-up image of a skin lesion.",
  "suitability": { "suitable_probability": 4.2, "unsupported_probability": 95.8, "threshold": 50.0 },
  "gradcam": null
}
```

## Limitations

- At threshold 0.40 the melanoma model still misses some malignant cases (61 of 500 in the test set).
- The 1,800 real-world unsuitable images were part of the suitability dataset, so that result is **not** a fully independent holdout.
- The suitability gate can reject some difficult but valid lesion photos.
- Evaluation is on research datasets, not a clinical study. Performance on real clinical images is **not established**.
- Grad-CAM explains model attention; it is **not** a clinical finding.

## Roadmap

- Test the gate on a fully independent unseen unsuitable set
- Reduce false rejections of valid lesion photos
- Refine UI/UX and screening language
- Optimise two-stage inference latency
- Complete the technical report and reproducible setup notes
- Prepare the final demonstration

## Team

**Team "The Thinkers"** — Karnavati University, Dept. of Computer Science & Engineering

| Name | Enrollment No. |
|---|---|
| Acharya Dhruv Omprakashbhai (Team Leader) | 202307020005 |
| Kushal Vyas | 202307020165 |
| Elvis | 202307020040 |
| Deep Gadhiya | 202307020164 |
| Digant Patel | 202307020076 |

**Project Guide:** Anjali Yadav

---

*For academic and research use only. Not for clinical decision-making.*
