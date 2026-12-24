# End-to-End Blood Cell Analysis & AI Report Assistant

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-Object_Detection-yellow)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-LLaMA_3.1-orange)

A Streamlit app that finds white blood cells (WBCs) in a microscope image, classifies each one,
and drafts a short written summary with an LLM.

> Educational project. It is not a medical device and must not be used for diagnosis.

![Detected cells on validation images](docs/results/val_batch0_pred.jpg)

## How it works

```mermaid
graph LR
    A[Blood image] --> B[YOLOv8s: find WBCs]
    B --> C[Crop each cell]
    C --> D[ResNet18: classify cell type]
    D --> E[Cell counts]
    E --> F[LLaMA 3.1 on Groq: draft summary]
```

The four cell types are eosinophil, lymphocyte, monocyte and neutrophil.

## Detection results

YOLOv8s, one class (WBC), validation split, best epoch (129):

| Precision | Recall | mAP@50 | mAP@50-95 |
|---|---|---|---|
| 0.889 | 0.740 | 0.880 | 0.532 |

At this point the model misses about one cell in four, so recall is the main thing to improve.
Curves and per-epoch scores are in [`docs/results`](docs/results).

## Run it

```bash
git clone https://github.com/MrMazen101/An-End-to-End-AI-Medical-Assistant-for-Blood-Cell-Analysis-.git
cd An-End-to-End-AI-Medical-Assistant-for-Blood-Cell-Analysis-/blood-analysis/code
pip install -r requirements.txt
streamlit run app.py
```

### Model weights

The trained weights are not stored in this repository. Train the models with the scripts below, then copy them to:

- `blood-analysis/code/weights/wbc_detector_yolov8s.pt`
- `blood-analysis/code/weights/wbc_classifier_resnet18.pth`

To keep them somewhere else, set `WBC_DETECTION_MODEL` and `WBC_CLASSIFIER_MODEL`.

### Groq API key

The written summary needs a [Groq](https://console.groq.com) key. Set `GROQ_API_KEY`, or create
`blood-analysis/code/groq/app.env` containing `groq_api=YOUR_KEY`. Git ignores that file.

## Training

The images are not included. In `blood-analysis/code`:

| Step | Script |
|---|---|
| Check that images and labels match | `check_dataset.py` |
| Split into train and validation sets | `split_dataset.py` |
| Train the detector | `object_detection/train.py` |
| Train the classifier | `classification/train.py` |
