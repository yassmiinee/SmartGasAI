# SmartGasAI – Gas Detection and Concentration Prediction

## Project Overview

SmartGasAI is an applied machine learning project designed
to detect gas presence and estimate gas concentrations
using data collected from an array of 16 gas sensors.

The project combines classification, regression, feature
engineering, hyperparameter optimization and robustness
analysis.

## Objectives

- Identify the presence or absence of target gases.
- Estimate gas concentrations in parts per million (ppm).
- Compare K-Nearest Neighbors (KNN) and Support Vector
  Machine (SVM) models.
- Optimize model performance through hyperparameter tuning.
- Evaluate model robustness under sensor noise and
  simulated sensor failures.

## Dataset

The project uses the Gas Sensor Array Under Dynamic Gas
Mixtures dataset from the UCI Machine Learning Repository.

Two experimental gas mixtures are studied:

- Methane (CH4) and Ethylene (C2H4).
- Carbon Monoxide (CO) and Ethylene (C2H4).

The dataset contains time-series recordings from 16 gas
sensors and experimental concentration setpoints.

Source:
https://archive.ics.uci.edu/dataset/322/gas+sensor+array+under+dynamic+gas+mixtures

## Methodology

### 1. Data Preprocessing

- Detection of missing and invalid values.
- Verification of chronological data order.
- Data processing in chunks to reduce memory usage.
- Aggregation into 5-second time windows.

### 2. Feature Engineering

Three statistical features are extracted from each sensor:

- Mean.
- Standard deviation.
- Variation between the first and last measurements.

A total of 48 features are extracted from 16 sensors.

### 3. Data Splitting

The data is split chronologically into approximately:

- 60% training.
- 20% validation.
- 20% testing.

A 60-second separation is introduced between datasets.

### 4. Machine Learning Models

| Task | Models |
|------|--------|
| Gas presence detection | KNN, SVC |
| Gas concentration prediction | KNN Regressor, SVR |

Hyperparameter optimization is performed using the
validation dataset.

### 5. Model Evaluation

Classification metrics:

- Accuracy
- Macro F1-score
- Precision
- Recall
- Confusion matrix

Regression metrics:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

## Experimental Results

### Classification

| Gas Mixture | Target Gas | Model | Accuracy | Macro F1 |
|------------|------------|-------|----------|----------|
| CH4 + C2H4 | CH4 | KNN | 94.7% | 0.936 |
| CH4 + C2H4 | C2H4 | SVC | 91.7% | 0.917 |
| CO + C2H4 | CO | SVC | 92.3% | 0.917 |
| CO + C2H4 | C2H4 | SVC | 93.9% | 0.937 |

### Regression

| Gas Mixture | Target Gas | Model | MAE (ppm) | R² |
|------------|------------|-------|-----------|-------|
| CH4 + C2H4 | CH4 | SVR | 9.246 | 0.690 |
| CH4 + C2H4 | C2H4 | SVR | 1.328 | 0.645 |
| CO + C2H4 | CO | KNN | 47.203 | 0.531 |
| CO + C2H4 | C2H4 | SVR | 1.240 | 0.725 |

### Robustness Analysis

The selected models are evaluated under three conditions:

- Normal sensor measurements.
- Simulated Gaussian noise at 10% of the training
  feature standard deviations.
- Simulated failure of 4 out of 16 sensors.

## Technologies

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib
- Jupyter Notebook

## Installation and Usage

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Download the dataset from the UCI Machine Learning
Repository and place the two extracted text files in
the `data/` directory.

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `SmartGasAI.ipynb` and execute the cells in order.

## Limitations

This project is an academic machine learning prototype.
Concentration estimates are based on experimental
setpoints and known gas mixtures.

Earlier project iterations accessed the test data, so
the reported results should be regarded as exploratory
rather than fully independent validation.

The system is not certified for industrial gas detection
or safety-critical applications.

## Academic Context

Academic Machine Learning Project – 2026

Higher Institute of Computer Science and Multimedia
of Sfax (ISIMS), Tunisia.
