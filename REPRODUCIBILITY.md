# Reproducibility and cleanup notes

## Archived outputs

- `results/archived/metrics.csv`: exact metrics from the original evaluation JSON files, matching the printed outputs in cells 5, 10 and 15 (zero-based) of `Models_Results.ipynb`.
- `*_training_curves.png` and `*_confusion_matrix.png`: original embedded figures from the same notebook. Original per-epoch `*_history.json` and full-precision `*_eval_metrics.json` files are now included for all three models. The results notebook regenerates plots directly from those JSON files; the historical PNGs are preserved separately.
- `model_comparison.png`: newly plotted from the exact printed metrics. The old bar chart used 0.3667 for VGG19 recall; the printed evaluation gives 0.830975450585262. The new chart also uses true percentages and omits training time from the percentage axis.
- `VGG19_alternate_*`: separate outputs embedded in `NN_Proj.ipynb` (accuracy 88.51%, macro F1 89.55%, macro recall 86.88%, ROC AUC 98.31%). These are not mixed with the original three-model comparison. The precise run provenance cannot be reconstructed from the supplied files.

## Training changes

- Replaced personal Google Drive paths with configurable relative paths and removed unused imports and duplicated code.
- Preserved class mapping, split proportions and rounding, shuffle sequence, RGB normalization, model layers, optimizer and main hyperparameters. Image extensions are explicitly filtered and unreadable images produce errors.
- Fixed the CNN input shape to `(208, 176, 3)`, matching OpenCV's `(height, width, channels)` array. The source CNN declaration used `(176, 208, 3)`; the actual historical CNN run configuration cannot be established from the supplied notebook.
- Replaced repeated model assignments with explicit model selection, independent compilation and per-model checkpoints/JSON files. The original VGG19 history and evaluation filenames could refer to different runs; outputs from new runs share a single configured folder.
- Set Python/NumPy/TensorFlow seeds for new runs. Original code seeded only NumPy. Exact equivalence to the original results is not expected.
- Retained legacy training F1 behavior using TensorFlow operations, with a distinct macro F1 at evaluation. Rewrote the evaluation function to predict once, use explicit class labels and fail visibly if AUC cannot be computed rather than hiding all exceptions.
- Added a run configuration file with split counts and the TensorFlow version. No model or image data is included.

## Validation and release checklist

- Archived-results notebook executed and notebook code syntax checked. Data indexing and preprocessing/evaluation logic were smoke-tested with synthetic inputs. Full training is not verified: the dataset, original saved model weights and TensorFlow runtime were not supplied/available.
- Before public release, confirm the upstream CNN architecture source and the original evaluation notebook credit and reuse permissions. No open-source license has been assigned automatically, because the author should select one after checking third-party rights.
- The original Persian report was not bundled: it includes student identification details and externally sourced figures. The README summarizes the project instead. Example MRI images embedded in the training notebook were also excluded from the public package.
- All six original history and evaluation JSON files are included unchanged. The updated results notebook was executed successfully against them. Consider patient-level splitting and duplicate detection before making stronger research claims.
