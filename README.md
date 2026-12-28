# ML Engineering Portfolio

A collection of 12 machine learning projects spanning computer vision, NLP, speech, recommenders, time series, anomaly detection, and multimodal fusion. Each project follows the same structure (problem definition, data loading, model implementation, training, and evaluation) and includes a notebook, standalone training/inference scripts, and a model card. A Streamlit app (`portfolio_app/`) presents the projects in one place.

> **Correction:** an earlier version of this README listed headline results that did not come from training runs. They were placeholder values based on published benchmarks, written by `generate_precomputed.py`. The tables below replace them with the results recorded in each project's `notebook.ipynb`.

## Results

### Trained on real datasets

| # | Project | Dataset | Model | Recorded result |
|---|---------|---------|-------|-----------------|
| 02 | [Object Detection](02_Object_Detection) | PASCAL VOC 2012 | Faster R-CNN (ResNet-50 FPN) | 82.2 mAP@50 and 54.8 mAP on the validation set |
| 04 | [Text Classification](04_Text_Classification) | IMDb | BERT (bert-base-uncased) | 92.2% test accuracy |
| 05 | [Text Generation](05_Text_Generation) | WikiText-2 | GPT-2 | 19.0 validation perplexity |

### Not working yet

| # | Project | Dataset | Model | Recorded result |
|---|---------|---------|-------|-----------------|
| 01 | [Image Classification](01_Image_Classification) | CIFAR-10 | ResNet-34 | 78.1% validation accuracy, but 10.0% test accuracy (chance level). The gap is unresolved |
| 08 | [Automatic Speech Recognition](08_Automatic_Speech_Recognition) | LibriSpeech | DeepSpeech2 | 100% WER. The model outputs empty transcripts |
| 09 | [Recommender System](09_Recommender_System) | MovieLens 100K | DeepFM | 3.18 test RMSE, against a target below 1.0 |

### Pipeline demos on synthetic data

These runs show that the code executes. Their scores say nothing about performance on real data.

| # | Project | Model | Recorded result |
|---|---------|-------|-----------------|
| 03 | [Instance Segmentation](03_Instance_Segmentation) | Mask R-CNN | 0.016 best mask mAP, with no detections on the test set |
| 06 | [Machine Translation](06_Machine_Translation) | Transformer | Not meaningful: source and target are random tokens |
| 07 | [Speech Emotion Recognition](07_Speech_Emotion_Recognition) | CRNN | 100% validation accuracy on generated audio |
| 10 | [Time Series Forecasting](10_Time_Series_Forecasting) | Transformer | 2.68 test RMSE |
| 11 | [Anomaly Detection](11_Anomaly_Detection) | Autoencoder | 1.00 test AUC-ROC |
| 12 | [Multimodal Fusion](12_Multimodal_Fusion) | Late fusion (image and text) | 8.7% validation accuracy (chance level for 10 classes) |

### Which files to trust

- `notebook.ipynb` in each project holds the recorded run and its output.
- `results.yaml` and `model_card.yaml` directly inside each project folder still hold placeholder values. The Streamlit app reads these files, so the metrics and training curves it shows are placeholders too.
- The README inside each project folder is an unfinished template. Its results tables, demo links, and citations are placeholders, not work that was measured, deployed, or published.

## How this repo is organized

- `01_..._12_.../` — one directory per project, each self-contained with:
  - `README.md` — template covering the problem, candidate datasets, and approach
  - `data_loader.py`, `models.py`, `train.py`, `inference.py`, `utils.py` — implementation
  - `notebook.ipynb` / `notebook.py` — the same workflow as a runnable notebook
  - `model_card.yaml`, `results.yaml` — model documentation and placeholder metrics (see [Which files to trust](#which-files-to-trust))
- `notebook_templates/` and `notebook_configs/` — shared cell templates (per domain: vision, NLP, audio, tabular, multimodal) and per-project YAML configs used by `generate_notebooks.py` to generate each project's notebook
- `generate_notebooks.py` — generates the notebooks
- `generate_precomputed.py` — writes the placeholder metrics and training curves (no training involved)
- `portfolio_app/` — a Streamlit app that presents the projects as a browsable portfolio site
- `requirements.txt` — shared Python dependencies (PyTorch, Transformers, librosa, scikit-learn, etc.) for running the projects

## Getting started

```bash
pip install -r requirements.txt
```

Each project can be run independently via its `train.py` / `notebook.ipynb`, or explored together via the Streamlit app:

```bash
streamlit run portfolio_app/app.py
```
