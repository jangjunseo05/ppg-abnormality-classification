# Arrhythmia Classification from PPG Signals

[한국어](README.md)

## 📌 Project Overview
A 1D-CNN (VGG-style) model that classifies normal vs. arrhythmia from the PPG signals of 20 patients (10 normal, 10 arrhythmia).

## 🛠️ Preprocessing and Model
* **Beat segmentation:** Peaks were found on the signal passed through a 3rd-order Butterworth low-pass filter (5 Hz), and the raw signal was cut into units of a peak count set per patient (`divByPeak.ipynb`). For each patient, the peak count was chosen by computing the maximum segment length while varying the count, taking the value that stays within 2,000 points and comes closest to it (`checkPeakNum.ipynb`). The two notebooks keep the values from one patient's run (file path, peak count, distance).
* **Length normalization:** Instead of simple padding, segments were stretched to 2,000 points with cubic interpolation.
* **Model:** VGG-style 1D-CNN (4 blocks), He initialization, L2 regularization, ReduceLROnPlateau (`ppg.ipynb`).

## 📊 Results (train: 16 patients · 251 segments / test: 4 other patients · 61 segments)
* Accuracy 0.7049, AUC 0.8297, recall 0.9688, specificity 0.4138
* Limitations: few patients (20), low specificity, and the learning rate was tuned on the test set with no separate validation set (`validation_data=(X_test, y_test)`), so results may be optimistic.
