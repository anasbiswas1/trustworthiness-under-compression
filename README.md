# Trustworthiness Under Compression

**Calibration and Explanation Faithfulness of Lightweight IoT Intrusion Detectors**

This repository holds the notebooks, logs, SHAP arrays and figures for the paper by Md Anas Biswas and Alif Laila, presented at the International Conference on Computer Sciences (IHCONCS 2026), 17–18 September 2026, and published in its proceedings book (pp. 762–770). The notebooks are committed with their outputs, so every number below can be read in the printed tables without running anything.

## Read the paper

The proceedings book is open access (CC BY 4.0).

- **Proceedings book on NEU Press:** [International Conference on Computer Sciences IHCONCS2026 Proceeding Book](https://neupress.org/en/product/international-conference-on-computer-sciences-ihconcs2026-proceeding-book)
- **Full proceedings PDF:** [IHCONCS_2026_Proceedings_Book.pdf](https://ihconcs.org/IHCONCS_2026_Proceedings_Book.pdf). This paper is on pages 762–770 of the book, which are pages 787–795 of the PDF ([open at the paper](https://ihconcs.org/IHCONCS_2026_Proceedings_Book.pdf#page=787)).
- **Conference:** [IHCONCS 2026](https://ihconcs.org/past.html), with the programme and the proceedings links.

## The question

Small IoT devices often run a *compressed* intrusion detector, a model made smaller by one of three methods:

- **pruning**: setting the smallest weights to zero;
- **knowledge distillation**: training a small "student" model to copy a larger "teacher";
- **quantisation**: storing the weights with fewer bits (8-bit integers or 16-bit floats).

Work on compressed detectors usually checks that accuracy survives. This study checks two other things a security analyst relies on, class by class:

- **Calibration.** Does the model's confidence match how often it is right? A model that says "90% sure" should be right about 90 times in 100.
- **Explanation stability.** Do the SHAP explanations (which input features pushed the decision) of the compressed model still match those of the original model?

The main study uses CICIoT2023. The whole pipeline is then repeated on TON_IoT.

## Main findings

On CICIoT2023, with 80% pruning:

1. **Accuracy hides the damage.** Test accuracy stays at about 0.98, while macro-F1 (the F1 score averaged over classes, so every class counts equally) falls from 0.77 to 0.54.
2. **Rare attacks are passed as Benign.** Recall on Web attacks falls from 0.43 to 0.00 and on BruteForce from 0.33 to 0.00. Recon falls from 0.70 to 0.23 and Spoofing from 0.77 to 0.15. Between 73 and 96 in 100 flows of these four attack classes are labelled Benign.
3. **The model stays confident on those classes.** The over-confidence gap (average confidence minus accuracy) rises from +0.04 to +0.57 on Web and from +0.17 to +0.60 on BruteForce.
4. **The same classes lose their explanations.** SHAP agreement with the original model is 0.22 for Web and 0.23 for BruteForce, against 0.59 for DoS and Mirai.

Across all five compressed models:

5. **80% pruning and distillation change the explanations more than retraining with a new random seed does.** Float16 quantisation leaves them unchanged (agreement 0.999).
6. **The explanations still point at features that matter.** Removing the top SHAP features lowers the predicted-class probability far more than removing random features, for every model.
7. **One parameter fixes most of the calibration error.** Temperature scaling (dividing the model's scores by a single number fitted on validation data) cuts the overall calibration error by half or more for every compressed model on CICIoT2023. It does not bring back the lost recall.
8. **The pattern holds elsewhere.** 80% pruning and distillation also change the explanations beyond the seed level on TON_IoT, and the per-class over-confidence under pruning reappears on a second random split of CICIoT2023.

## Results in numbers (CICIoT2023)

All compressed models are built from the seed-0 baseline. The test set has 7,002,987 flows.

| Model | Size (MB) | Macro-F1 | Calibration error, raw | after temperature scaling | SHAP agreement with baseline [95% CI] |
|---|---|---|---|---|---|
| Baseline (M0) | 0.217 | 0.77 | 0.0031 | 0.0002 | reference |
| Prune 50% | 0.217* | 0.72 | 0.0022 | 0.0011 | 0.735 [0.723, 0.745] |
| Prune 80% | 0.217* | 0.54 | 0.0139 | 0.0065 | **0.437 [0.418, 0.455]** |
| Distilled | 0.039 | 0.70 | 0.0006 | 0.0001 | **0.524 [0.510, 0.538]** |
| int8 | 0.021 | 0.69 | 0.0423 | 0.0176 | 0.847 [0.833, 0.861] |
| float16 | 0.033 | 0.77 | 0.0031 | 0.0002 | 0.999 [0.998, 1.000] |

\* Pruned models are saved as dense Keras files with zeros in place, so the file does not shrink.

How to read the agreement column: explaining the *same* baseline twice with different explainer seeds gives 0.773 [0.764, 0.782], the best agreement possible. Comparing the baseline with baselines retrained on other seeds gives 0.643 [0.635, 0.651], the *seed band*. A model counts as drifted when its whole confidence interval sits below the seed band (shown in bold).

The calibration error is the expected calibration error (ECE) over all test flows. It is small for every model because DDoS makes up 73 in 100 flows and is almost always right. The per-class picture is where compression shows:

| Over-confidence gap (confidence minus accuracy) | Benign | DDoS | DoS | Mirai | Recon | Spoofing | Web | BruteForce |
|---|---|---|---|---|---|---|---|---|
| Baseline | −0.12 | 0.00 | 0.00 | 0.00 | +0.03 | +0.01 | +0.04 | +0.17 |
| Prune 80% | −0.33 | −0.01 | −0.04 | +0.01 | +0.39 | +0.41 | +0.57 | +0.60 |

Positive means over-confident, negative means under-confident.

## TON_IoT

TON_IoT (network part, train/test file) has 461,043 flows in 10 classes: Normal and 9 attack types. MITM, with 1,043 flows, is the rare class. IP addresses, ports, timestamps and free-text fields are removed and the categorical fields are one-hot encoded, giving 74 features. The baseline reaches a validation macro-F1 of 0.64.

| Model | Calibration error, raw | after temperature scaling | SHAP agreement with baseline [95% CI] |
|---|---|---|---|
| Baseline (M0) | 0.0528 | 0.0493 | reference |
| Prune 50% | 0.0874 | 0.0648 | 0.728 [0.713, 0.744] |
| Prune 80% | 0.1301 | 0.0755 | **0.451 [0.435, 0.467]** |
| Distilled | 0.0633 | 0.0841 | **0.377 [0.361, 0.393]** |
| float16 | 0.0537 | 0.0494 | 0.999 [0.998, 1.000] |

Seed band on TON_IoT: 0.610 [0.597, 0.622]. Explainer floor: 0.764 [0.755, 0.772]. The int8 model on TON_IoT needs a fitted temperature of 4.3, far outside the range of the other models (0.60 to 1.13), so it is left out of this summary. Its numbers are printed in `PhaseD_TON_IoT.ipynb`.

## Robustness checks

- **Second split.** A new random split (split seed 7), a retrained baseline and a new 80%-pruned model give over-confidence gaps of +0.58 (Web), +0.59 (BruteForce), +0.56 (Spoofing) and +0.34 (Recon), close to the main split.
- **Which features the pruned model relies on.** Grouping the 46 features into families shows the share of SHAP importance moving toward timing features (+0.03) and away from packet-size features (−0.05) under 80% pruning.

## Method

**Data and labels.** CICIoT2023 has 46,686,579 flows and 46 features. Its 33 attacks are grouped into 7 families, plus Benign, giving 8 classes: Benign, DDoS, DoS, Mirai, Recon, Spoofing, Web, BruteForce. The largest class is 2,601 times the smallest. The split is 70/15/15, stratified by class, with seed 42 (train 32,680,605; validation and test 7,002,987 each). The feature scaler is fitted on the training part only.

**Baseline (M0).** A small neural network: 46 inputs, a 128-unit layer (ReLU, batch normalisation, dropout 0.3), a 64-unit layer (ReLU, dropout 0.2) and an 8-class softmax output, 15,304 parameters in total. Class weights are the square root of the usual balanced weights, so rare classes count more without swamping the rest. Five baselines are trained (seeds 0 to 4). Seed 0 was fixed as the reference model before any trust measure was computed (`logs/anchor_preregistration.json`).

**Compressed models (from the seed-0 baseline).**

| Name in code | Method |
|---|---|
| `M2_prune50`, `M2_prune80` | Magnitude pruning: the same fraction of weights (50% or 80%) set to zero in each dense layer, then 2 epochs of fine-tuning with the zeros held |
| `M3_distilled` | Student network 46 → 48 → 24 → 8 (3,632 parameters), trained on half true labels and half the teacher's softened outputs (temperature 4), 12 epochs |
| `M1_int8` | TensorFlow Lite dynamic-range quantisation: 8-bit weights, float activations |
| `M1_float16` | TensorFlow Lite with 16-bit float weights |

**Calibration.** Expected calibration error with 15 equal-count bins on the top-class confidence, and the over-confidence gap per class. The temperature is fitted on the validation set by minimising log-loss.

**Explanations.** KernelSHAP explains the true class of 80 test flows per class (640 flows), with a 50-point k-means background from the training data and 1,500 samples per explanation (`logs/attribution_protocol_v2.json`). Agreement is the Spearman rank correlation between two models' explanations of the same flow, averaged over flows, with a bootstrap 95% confidence interval (1,000 resamples).

**Deletion test (AOPC).** For each flow, the top 1, 3, 5 and 10 SHAP features are replaced (by the training mean, by zero, or by a random training row) and the drop in predicted-class probability is compared with replacing the same number of random features (20 draws).

## Repository layout

```
notebooks/
  PhaseA_v2_CICIoT2023_fulldata.ipynb   data loading, labels, split, five baseline models
  PhaseB_compression_calibration.ipynb  builds the five compressed models; size; calibration and temperature scaling
  PhaseC_faithfulness.ipynb             first SHAP run (128 samples); replaced by C v2 because explainer noise was too high
  PhaseC_v2_faithfulness.ipynb          SHAP agreement with confidence intervals; deletion test
  PhaseD_TON_IoT.ipynb                  the full pipeline on TON_IoT
  PhaseE_clean.ipynb                    second split; feature-family shift
  PhaseF_figures.ipynb                  earlier run of the Phase F figure notebook
  PhaseF_figures (1).ipynb              final run of Phase F; wrote figures 1 to 4 in results/figures
  PhaseF2_supplementary_figures.ipynb   figures 5 to 9
logs/
  anchor_preregistration.json           reference seed, fixed before analysis
  attribution_protocol.json             SHAP settings for the first run
  attribution_protocol_v2.json          SHAP settings used for the reported results
results/
  figures/                              fig1 to fig9, PNG (300 dpi) and PDF
  shap/                                 SHAP arrays from the first run (320 flows x 46 features)
  shap_v2/                              SHAP arrays used for the reported results (640 x 46)
ton_iot/
  logs/anchor.json                      TON_IoT reference seed and settings
  results/shap/                         TON_IoT SHAP arrays (600 x 74)
```

Each SHAP file is named `<model>_es<explainer seed>.npy`; `M0_s0_es7.npy` is the repeat run of the baseline used for the explainer floor.

Raw data, the processed cache, the split indices, the trained models and the result CSV files stay on Google Drive and are not tracked (see `.gitignore`). The tables the CSV files hold are printed in the notebook outputs.

## Reproducing

1. Download CICIoT2023 from the [Canadian Institute for Cybersecurity](https://www.unb.ca/cic/datasets/iotdataset-2023.html) and place the 169 CSV files in `<ROOT>/data/raw/`. `ROOT` is set at the top of each notebook (`/content/drive/MyDrive/Trustworthiness_IoT` in the original runs).
2. Use a Colab GPU runtime with high RAM. Loading the full dataset needs a high-RAM runtime (the original run had 54.8 GB).
3. Run the notebooks in order: A, B, C v2, D, E, F, F2. Phase A writes a Parquet cache of the processed data, the split, the scaler and the five baselines; later phases read them from Drive.
4. Phase D downloads the TON_IoT `train_test_network` file from Kaggle (`alaaelmor/ton-iot-train-test-network`) and asks for a `kaggle.json` upload. The original data is on the [UNSW TON_IoT page](https://research.unsw.edu.au/projects/toniot-datasets).

In `PhaseE_clean.ipynb`, the first feature-family cell uses the SHAP arrays loaded by the cell after it; the reported family shares come from the second cell.

The last cells of each notebook are the git commit cells from the original runs and are not needed to reproduce the results.

Versions recorded in the notebook outputs: Python 3.12.13, TensorFlow 2.20.0, NumPy 2.0.2, pandas 2.2.2, scikit-learn 1.6.1, SHAP 0.52.0.

## Follow-up work

A later study by the first author looks at why per-layer pruning breaks fine-grained IoT intrusion detectors and how to prevent and repair it:
M. A. Biswas, "Input-Layer Starvation: Why Per-Layer Pruning Breaks IoT Intrusion Detectors," [arXiv:2609.30729](https://arxiv.org/abs/2609.30729). Code: [anasbiswas1/iot-trust-compression](https://github.com/anasbiswas1/iot-trust-compression).

## Citation

M. A. Biswas and A. Laila, "Trustworthiness Under Compression: Calibration and Explanation Faithfulness of Lightweight IoT Intrusion Detectors," in *IHCONCS 2026 Proceedings Book – International Conference on Computer Sciences*, A. Tekerek, J. Žiljak Gršić, D. Bratić, E. Kurt and M. Tekerek, Eds. Konya, Türkiye: NEU Press, 2026, pp. 762–770. [Online]. Available: https://neupress.org/en/product/international-conference-on-computer-sciences-ihconcs2026-proceeding-book

```bibtex
@inproceedings{biswas2026trustworthiness,
  author    = {Biswas, Md Anas and Laila, Alif},
  title     = {Trustworthiness Under Compression: Calibration and Explanation Faithfulness of Lightweight {IoT} Intrusion Detectors},
  booktitle = {{IHCONCS} 2026 Proceedings Book -- International Conference on Computer Sciences},
  editor    = {Tekerek, A. and {\v{Z}}iljak Gr{\v{s}}i{\'c}, J. and Brati{\'c}, D. and Kurt, E. and Tekerek, M.},
  publisher = {Necmettin Erbakan University Press},
  address   = {Konya, T{\"u}rkiye},
  year      = {2026},
  month     = oct,
  pages     = {762--770},
  isbn      = {978-625-5002-31-0},
  url       = {https://neupress.org/en/product/international-conference-on-computer-sciences-ihconcs2026-proceeding-book},
  note      = {Conference held 17--18 September 2026, Zagreb, Croatia}
}
```

## Contact

Md Anas Biswas, School of Computing, University of Portsmouth
up2082724@myport.ac.uk · ORCID [0009-0009-0113-5816](https://orcid.org/0009-0009-0113-5816)
