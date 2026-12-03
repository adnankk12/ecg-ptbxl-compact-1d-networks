[README.md](https://github.com/user-attachments/files/35806336/README.md)
# Compact one-dimensional networks for multi-label ECG classification on PTB-XL

Code and result files for the manuscript *"Accuracy, Computational Cost and Explainability of Compact One-Dimensional Networks for Multi-Label ECG Classification: A Repeated-Seed Evaluation on PTB-XL with External Validation"*.

The study compares six compact one-dimensional networks (1D-CNN, dilated 1D-CNN, CNN-BiGRU, 1D-ResNet-S, 1D-ResNet and resnet1d_wang) for five-superclass multi-label classification (NORM, MI, STTC, CD, HYP) on PTB-XL. All models share one training protocol and are trained with 20 random seeds (10 for resnet1d_wang), giving 110 training runs. The evaluation covers two-level bootstrap intervals and equivalence tests, seed ensembles, external validation without retraining, measured CPU and GPU latency, int8 post-training quantization and a quantitative evaluation of Integrated Gradients and occlusion attributions.

## Repository contents

| Path | Contents |
|---|---|
| `notebooks/01_main_training_and_evaluation.ipynb` | Main training and evaluation on PTB-XL; parameters, MACs and latency |
| `notebooks/02_bigru_layout_ig_and_statistics.ipynb` | CNN-BiGRU layout check and retraining, Integrated Gradients, statistics and summary tables |
| `notebooks/03_bootstrap_external_xai_int8.ipynb` | Two-level bootstrap, external validation (CPSC2018, Georgia), attribution evaluation, int8 quantization |
| `notebooks/04_external_cpsc_extra.ipynb` | External validation on CPSC-Extra |
| `results/` | Result files produced by the notebooks (see below) |
| `scripts/check_ptbxl_labels.py` | Reproduces the PTB-XL superclass labels and the per-set counts |

## Data

The data are not redistributed here. Download them from PhysioNet:

* **PTB-XL v1.0.3**: https://physionet.org/content/ptb-xl/1.0.3/ (100-Hz records; official folds 1–8 for training, 9 for validation and 10 for testing).
* **PhysioNet/CinC Challenge 2021 v1.0.3**: https://physionet.org/content/challenge-2021/1.0.3/ (CPSC2018, CPSC-Extra and the Georgia 12-lead ECG database). Notebooks 3 and 4 download the records they need at run time.

### Preprocessed PTB-XL input

The notebooks read a dataset folder with these files:

* `ECG_signals.npy`: PTB-XL 100-Hz 12-lead records (10 s each)
* `ECG_labels.npy`: binary superclass labels, in the order NORM, MI, STTC, CD, HYP
* `ECG_metadata.csv`: PTB-XL metadata for the same records, including `strat_fold`, `patient_id` and `scp_codes`
* `valid_signal.npy` (optional)

**Label rule.** A recording is positive for a superclass when any of its diagnostic SCP statements belongs to that superclass in `scp_statements.csv`, irrespective of the statement's likelihood value (including 0). Recordings without any superclass label (411 of 21,799) are removed. This leaves 21,388 recordings from 18,617 patients:

| Set | Recordings | Patients |
|---|---|---|
| Training (folds 1–8) | 17,084 | 14,823 |
| Validation (fold 9) | 2,146 | 1,917 |
| Test (fold 10) | 2,158 | 1,877 |

No patient appears in more than one set. To check the label rule and the counts:

```
python scripts/check_ptbxl_labels.py ptbxl_database.csv scp_statements.csv
```

## How to run

The notebooks were run on Kaggle: GPU T4 x2, Internet on, *Save Version → Save & Run All*. Run them in this order, adding the output of each notebook as an input of the next:

1. **Notebook 1** trains all models. It stops starting new runs after about 10.5 h, saves its results, and skips completed runs when restarted.
2. **Notebook 2** takes the output of notebook 1. It retrains only the CNN-BiGRU arm and reuses all other runs.
3. **Notebooks 3 and 4** take the output of notebook 2. They train nothing.

Software: Kaggle Python 3.13 image with PyTorch 2.11.0 (CUDA 13.0), NumPy, pandas, SciPy, scikit-learn, Captum and requests (`requirements.txt`). The exact hardware and versions of each run are recorded in the `hardware.json` files under `results/`.

Phase 0 of notebook 1 checks the code against reference seed-42 weights of an earlier model version. These reference weights are not included in this repository.

## Result files

| Folder | Produced by | Main files |
|---|---|---|
| `results/training_and_statistics/` | Notebooks 1–2 | `runs.csv` (per-run test metrics), `runs_classwise.csv`, `summary_mean_sd.csv`, `summary_classwise.csv`, `contrasts_revised.csv` (pairwise tests), `seed_ensembles.csv`, `ensemble_bootstrap.csv`, `latency.csv`, `model_info.csv`, `protocol_effect.csv`, `bigru_readout_grid.csv`, training histories (`history/`), Integrated Gradients summaries (`ig/`) |
| `results/additional_analyses/` | Notebook 3 | `A_*` reload check, `B_*` two-level bootstrap, `C_*` external validation (CPSC2018, Georgia), `D_*` attribution evaluation, `E_*` int8 quantization and CPU latency |
| `results/external_cpsc_extra/` | Notebook 4 | `C_*` external validation on CPSC-Extra |

## License

The code is released under the MIT License (see `LICENSE`). PTB-XL and the PhysioNet/CinC Challenge 2021 data are subject to their own licences on PhysioNet.

## Citation

The citation will be added after publication.
