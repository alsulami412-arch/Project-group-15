# 🚀Reliability Cost of Machine Learning Yield Strength Uncertainty in the Design of a Maraging Steel Rocket Motor Case

**Course:** ISE-506-01 (Adv. Reliability Engineering)

**Instructor:** Dr. MOHAMED ABOUHAWWASH

**Group 15**

| Team member | Student ID |
| --- | --- |
| Mohammed Alsulami | 202612840 |
| Bassam Alawam | 202612700 |
| Nasser Alasmari | 201765530 |
| Mohammad Almarhoon | 201914630 |

## 📄Contents

| Open directly | Contents |
| --- | --- |
| [Open the saved notebook in Colab](https://colab.research.google.com/github/alsulami412-arch/Project-group-15/blob/main/reliability_maraging_v3.ipynb) 
(or) [Download the notebook (.ipynb)](https://alsulami412-arch.github.io/Project-group-15/download-notebook.html) | Section findings, formatted model tables and saved figures. |
| [View materials results and figures](https://alsulami412-arch.github.io/Project-group-15/results.html) | Model-evaluation tables with CSV downloads and figures that open at full resolution. |
| [Launch the interactive model dashboard](https://alsulami412-arch.github.io/Project-group-15/dashboard/?view=models) | Live charts for model accuracy, prediction intervals, individual predictions and element importance. |
| [Browse the steel dataset](https://alsulami412-arch.github.io/Project-group-15/results.html?view=data) | All 312 records, with chemical composition and measured yield strength in MPa. |
| [Download the original Matbench Steels data (.json.gz)](https://ml.materialsproject.org/projects/matbench_steels.json.gz) | Original benchmark file loaded by the notebook. |
| [Download the notebook’s parsed steel data (.csv)](https://alsulami412-arch.github.io/Project-group-15/results_v3/steels_parsed.csv) | The same records with the elemental weight percentages calculated in the notebook. |

## 🔎Notebook overview

**📋Case study:** maraging steel rocket motor case (Krishnaveni et al., 2014). Tested yield strength 2128 MPa, UTS 2155 MPa, inner diameter 90 mm.

**❓Question:** the case was designed using a tested yield strength. Suppose the yield strength came from a machine-learning model instead. How much reliability, or safe operating pressure, would the model's uncertainty cost?

**⛕Method**
1. Train Gaussian process regression (GPR, Matérn 5/2 with ARD) on the Matbench steels dataset (312 steels, composition → yield strength). Compare it with random forest, ridge regression and a mean predictor on the Matbench 5-fold split.
2. Calibrate the GPR uncertainty with nested cross-validation. A separate calibration factor is fitted for steels predicted above 1600 MPa.
3. Propagate the yield strength uncertainty through the ASME and Faupel burst pressure equations by Monte Carlo (400,000 samples). Then compute reliability, safety factor and safe operating pressure with stress–strength interference.
4. Solve the inverse problem: how accurate must the model be to meet a given reliability target?

**🗂️Key results (from this run)**

| | Value |
|---|---|
| Cross-validated MAE: GPR / random forest | 98.8 / 89.3 MPa (R² 0.71 / 0.82) |
| GPR σ calibration factor: all steels / predicted > 1600 MPa | 1.58 / 2.33 (the raw GPR σ is too small) |
| Burst pressure, ASME (ours vs paper) | 81.2 vs 80.9 MPa |
| Reliability at p₀ = 72.08 MPa (ASME): tested strength → calibrated GPR σ | 99.1% → 86.0% |
| Loss of safe operating pressure at R = 99% (ASME), calibrated σ / band-calibrated σ | 14.6% / 25.0% |
| Max yield COV for R ≥ 99% at 72.08 MPa (ASME) | 1.0% (about 21 MPa σ) |
| Composition-only GPR prediction for 18Ni(300) | 1130 MPa vs about 2000 MPa typical (heat treatment is not in the features) |

## 📊Figures from the saved run

| File | Shows |
|---|---|
| `fig01_eda.png` | Yield strength distribution and rank correlation of each element with yield |
| `fig02_parity.png` | Predicted vs measured yield: GPR and random forest |
| `fig03_uncertainty_calibration.png` | Interval calibration (raw / nested / band-calibrated) and error by predicted strength |
| `fig04_element_importance.png` | Permutation importance, single elements and correlated groups |
| `fig05_main_cov_sweep.png` | Main result: safe operating pressure, its loss and reliability vs yield-strength COV |
| `fig06_worked_example.png` | Stress–strength interference and reliability vs operating pressure |
| `fig07_robustness.png` | Sensitivity to UTS/yield ratio, pressure COV and bias in mean yield |
| `fig08_limitation.png` | Composition-only prediction of the case steel vs the tested value |

## 📈Dashboard

Compare the models, switch between GPR and random forest on the parity plot, and hover over the charts to inspect individual values. [Open the interactive model dashboard](https://alsulami412-arch.github.io/Project-group-15/dashboard/?view=models).

## 📥Running

The tables, findings and figures are saved in the notebook and can be read immediately. To reproduce the results, choose **Runtime → Run all** in Colab. The notebook writes its results to `results_v3/` and prepares a ZIP archive at the end. [Open in Colab](https://colab.research.google.com/github/alsulami412-arch/Project-group-15/blob/main/reliability_maraging_v3.ipynb).
