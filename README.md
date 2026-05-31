# Emotion Recognition in Context — Group 9

**CDU PRT840 IT Thesis** | Supervisor: Thuseethan Selvarajah  
**Team:** Aakash Shrestha · Rochak Bhusal · Rudraksh Dipakbhai Patel · Aashish

## Overview

Multimodal emotion recognition using the EMOTIC dataset. We compare five models — Naive Bayes, SVM, Logistic Regression, BiLSTM, and BERT+BLIP — across 26 emotion categories from real-world images.

## Requirements

- Google Colab with **T4 GPU** (`Runtime → Change runtime type → T4 GPU`)
- No manual installs needed — the first cell handles everything

## Dataset Setup (Google Drive)

Place these two files in your Drive before running:

```
MyDrive/Thesis-Final-Project/emotic.zip
MyDrive/Thesis-Final-Project/Annotations.mat
```

## How to Run

1. Open `Group-9_Emotion_Recognition.ipynb` in Google Colab
2. Set runtime to GPU
3. `Runtime → Run all`


## Key Parameters

Editable in the **Global Configuration cell** at the top of the notebook:

| Parameter | Default | Description |
|---|---|---|
| `TRAIN_N` | 3000 | Training samples for baseline models |
| `TEST_N` | 800 | Test samples for baseline models |
| `CAP_TRAIN` | 1500 | Images captioned for BERT training |
| `CAP_TEST` | 400 | Images captioned for BERT evaluation |
| `EPOCHS` | 25 | BiLSTM training epochs |
| `BERT_EP` | 5 | BERT fine-tuning epochs |

For a quick smoke test (~5 min), uncomment the small config block in that same cell.

## Models

| Model | Type | Input |
|---|---|---|
| Naive Bayes / SVM / Logistic Regression | Classical ML | BLIP 768-dim embeddings |
| BiLSTM | Deep Learning | BLIP 768-dim embeddings |
| BERT + BLIP | Multimodal | BLIP-generated captions → BERT |


## Saved Outputs

Models are saved to `MyDrive/emotion_models_group9/` after training, including weights, encoders, and a `model_results.csv` comparison table.

---

## Appendix C Repository Notes

This repository supports Appendix C: Data and Source Code for the PRT840 thesis project on context-aware emotion recognition using frozen BLIP vision-language features and the EMOTIC dataset.

### Included Files

- `Group-9_Emotion_Recognition.ipynb`: Main experimental notebook used for feature extraction, model training, evaluation, and result analysis.
- `README.md`: Repository overview, setup notes, parameter settings, and execution guidance.
- `requirements.txt`: Python package list for recreating the notebook environment.
- `.gitignore`: Excludes large datasets, generated outputs, model checkpoints, and local environment files from GitHub.
- `CITATION.md`: Dataset and paper attribution for the EMOTIC dataset and context-based emotion recognition work.

### Dataset Storage

The raw EMOTIC image dataset is not uploaded to GitHub because the dataset is approximately 3.6 GB and may be subject to licensing or redistribution limits. For replication, the dataset should be stored externally, preferably in Google Drive for this submission, and downloaded locally before running the notebook.

Suggested dataset location after download:

```text
data/
datasets/
EMOTIC/
```

These folders are ignored by Git so that the repository remains lightweight and suitable for public sharing.

### Dataset Link Placeholder

Add the final Google Drive dataset link here before submission:

```text
Google Drive dataset link: https://drive.google.com/drive/folders/1VhE2ahFOdX7QK4acarVCsUqGa5FpV4WN?usp=sharing
```

### Environment Configuration

Recommended setup:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

For Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### Execution Steps

1. Download or mount the EMOTIC dataset from the external dataset location.
2. Place the dataset files in a local folder such as `data/` or `EMOTIC/`.
3. Open `Group-9_Emotion_Recognition.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
4. Update dataset paths inside the notebook if needed.
5. Run the notebook cells sequentially to reproduce feature extraction, model training, and evaluation.

### Key Experimental Notes

- The project uses the EMOTIC dataset for context-aware emotion recognition.
- Due to free-tier GPU constraints, feature extraction was performed on a stratified sample of 3,000 training images.
- BLIP-style frozen vision-language features were used as contextual visual representations.
- The repository does not include large raw image files, model checkpoints, or generated experiment outputs.

### Required Dataset Citations

Please cite the following works when referring to the EMOTIC dataset and context-based emotion recognition:

1. Kosti, R., Alvarez, J.M., Recasens, A. and Lapedriza, A. (2019) ‘Context based emotion recognition using EMOTIC dataset’, *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 42(11), pp. 2755–2766.

2. Kosti, R., Alvarez, J.M., Recasens, A. and Lapedriza, A. (2017) ‘Emotion recognition in context’, *Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition Workshops*, pp. 1667–1675.

3. Kosti, R., Alvarez, J.M., Recasens, A. and Lapedriza, A. (2017) ‘EMOTIC: Emotions in Context dataset’, *Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition Workshops*, pp. 61–69.
