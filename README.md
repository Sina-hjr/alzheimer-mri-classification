# Multiclass Alzheimer's MRI Classification

A neural networks course project at Amirkabir University of Technology comparing a convolutional neural network (CNN), VGG16 and VGG19 for four-class classification of brain MRI images. The project explores medical image preprocessing, transfer learning and comparative evaluation using TensorFlow/Keras.

This is an educational implementation inspired by [Ajagbe et al. (2021)](https://doi.org/10.19101/IJACR.2021.1152001), not an exact reproduction of the paper or a clinically validated diagnostic tool.

## Dataset

[Alzheimer MRI 4 Classes Dataset (Kaggle)](https://www.kaggle.com/datasets/marcopinamonti/alzheimer-mri-4-classes-dataset). The original experiment used 6,400 images across four dataset-provided labels:

| Label | Total | Train | Validation | Test |
|---|---:|---:|---:|---:|
| NonDemented | 3,200 | 2,048 | 512 | 640 |
| VeryMildDemented | 2,240 | 1,433 | 359 | 448 |
| MildDemented | 896 | 573 | 144 | 179 |
| ModerateDemented | 64 | 41 | 11 | 12 |
| **Total** | **6,400** | **4,095** | **1,026** | **1,279** |

Images are split by class at the image level (approximately 64% training, 16% validation and 20% testing). Images are converted to RGB, resized to 176 × 208 pixels (width × height), scaled to [0, 1] and assigned one-hot labels. The dataset itself is not distributed in this repository; download it separately subject to its terms.

## Models and training

- **CNN:** standard and separable convolutional layers, batch normalization, max pooling and dropout.
- **VGG16 / VGG19:** frozen ImageNet-pretrained convolutional bases, with a trainable classification head.
- **Shared head:** flattening, dense blocks (512, 128 and 64 units), ELU activations, batch normalization, dropout and a four-class softmax output.
- **Training:** Adam (learning rate 0.001), categorical cross-entropy, batch size 32, up to 20 epochs, early stopping with patience 10 and best validation-loss checkpointing.
- **Evaluation:** accuracy, macro one-vs-rest ROC AUC, macro F1, macro precision, macro recall, row-normalized confusion matrices and training time.

## Archived results

These are the original recorded test metrics from the original evaluation JSON files (verified against `Models_Results.ipynb`), not results of a new training run. Percentages are rounded to two decimal places. Training time depends on hardware and runtime conditions.

| Model | Accuracy (%) | ROC AUC (%) | Macro F1 (%) | Macro precision (%) | Macro recall (%) | Training time (s) |
|---|---:|---:|---:|---:|---:|---:|
| CNN | 89.13 | 97.26 | 73.85 | 91.18 | 71.88 | 84.17 |
| VGG16 | **90.70** | **98.23** | **89.65** | **92.05** | **87.84** | 81.48 |
| VGG19 | 88.04 | 98.14 | 85.56 | 90.03 | 83.10 | 88.15 |

![Comparison of archived test metrics](results/archived/model_comparison.png)

VGG16 achieved the strongest performance across all five reported predictive metrics in this comparison. The gap between accuracy and macro F1 for the CNN highlights the importance of evaluating class-imbalanced datasets with more than accuracy alone.

### Confusion matrices

| CNN | VGG16 | VGG19 |
|---|---|---|
| ![CNN confusion matrix](results/archived/CNN_confusion_matrix.png) | ![VGG16 confusion matrix](results/archived/VGG16_confusion_matrix.png) | ![VGG19 confusion matrix](results/archived/VGG19_confusion_matrix.png) |

Training curves: [CNN](results/archived/CNN_training_curves.png) · [VGG16](results/archived/VGG16_training_curves.png) · [VGG19](results/archived/VGG19_training_curves.png).

## Repository structure

```text
.
├── 01_train_models.ipynb     # Data preparation, models, training and evaluation
├── 02_model_results.ipynb    # Archived results or new-run visualization
├── requirements.txt          # Training and notebook dependencies
├── requirements-results.txt  # Lightweight results-only dependencies
├── .gitignore
├── README.md
├── REPRODUCIBILITY.md        # Cleanup decisions and known limitations
└── results/
    └── archived/             # Original JSON histories, evaluation metrics and figures
```

Local data and newly generated checkpoints, logs and figures are excluded from Git.

## Getting started

Use Python 3.11 in a virtual environment. The requirements are a proposed compatible environment, not a reconstruction of the original Colab environment.

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
jupyter lab
```

Place the extracted dataset in the following structure (or update `DATA_DIR` in the training notebook):

```text
data/Alzheimer_MRI_4_classes_dataset/
├── NonDemented/
├── VeryMildDemented/
├── MildDemented/
└── ModerateDemented/
```

1. Open `01_train_models.ipynb` from the repository root and adjust `DATA_DIR`, `OUTPUT_DIR` and `MODELS_TO_TRAIN` as needed.
2. Run the notebook from top to bottom. ImageNet weights are downloaded on first use of VGG. A GPU and sufficient RAM are recommended; this implementation loads the dataset into memory.
3. Open `02_model_results.ipynb`. Leave `SOURCE = "archived"` to inspect existing results, or set `SOURCE = "runs"` and point `RUN_DIR` at your experiment folder.

To reproduce the archived plots directly from the original history and evaluation JSON files, install `requirements-results.txt` instead. No TensorFlow, model weights or MRI images are needed.

## Limitations

- Image-level random splitting does not establish that the same subject (or duplicate images) is absent from different splits. Subject-level generalization has not been verified.
- The dataset is highly imbalanced, particularly the ModerateDemented class (12 test images). No class weighting or augmentation was applied in the provided notebook.
- The original RGB [0, 1] scaling is retained for VGG; testing the recommended ImageNet-specific preprocessing is a possible future experiment, not part of the archived results.
- Training scores use different averaging/threshold conventions from test metrics. No external validation, uncertainty estimates or clinical validation were performed in the supplied materials.
- The refactored training workflow has not been retrained against the dataset; the archived outputs must not be interpreted as validation of the refactored implementation.

## References and acknowledgments

- Ajagbe, S. A., Amuda, K. A., Oladipupo, M. A., Afe, O. F., & Okesola, K. I. (2021). *Multi-classification of Alzheimer disease on magnetic resonance images (MRI) using deep convolutional neural network (DCNN) approaches*. International Journal of Advanced Computer Research, 11(53). [DOI](https://doi.org/10.19101/IJACR.2021.1152001).
- Marco Pinamonti. [Alzheimer MRI 4 Classes Dataset](https://www.kaggle.com/datasets/marcopinamonti/alzheimer-mri-4-classes-dataset).
- The original notebook acknowledges Federico Agostini's notebooks as inspiration for its evaluation function; the function has been rewritten for Keras probability outputs. The original course report also states that the CNN architecture was adapted from prior work on this dataset. The exact upstream notebook/reuse terms have not been established from the supplied files (see `REPRODUCIBILITY.md`).

Educational and research use only. Not intended for medical diagnosis or clinical decision-making.
