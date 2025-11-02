# Nurse Care Activity Recognition 2021

A comprehensive machine learning project for recognizing nurse care activities using accelerometer data from wearable devices.

## Published Paper

**Accelerometer based Complex Nurse Care Activity Recognition using Machine Learning Approach**

*Zubair Rahman Tusar, Maksuda Islam, Sadia Sharmin*

Published in: UbiComp/ISWC '21 Adjunct - Proceedings of the 2021 ACM International Joint Conference on Pervasive and Ubiquitous Computing and Proceedings of the 2021 ACM International Symposium on Wearable Computers

📄 **Paper Link**: [https://dl.acm.org/doi/10.1145/3460418.3479390](https://dl.acm.org/doi/10.1145/3460418.3479390)

📅 **Published**: September 24, 2021

### Abstract

Researchers have been working for a long time to recognize human activities based on sensor-based data. Despite the ongoing advancements in this field, it remains challenging to recognize complex human activities for a specific domain. To bring attention to this issue, the "Third Nurse Care Activity Recognition Challenge" gathered accelerometer data from smartphones to estimate daily nurse care activities. The main challenge was handling the noisy and inconsistent dataset, which is a persistent issue in any real-life data. Also, each activity depends on both the subject and the receiver, making its recognition more complex. Our team, Team Alkaline, used high pass and low pass filters to reduce noise, adopting an overlapping windowing technique. Then we extracted features in multiple domains to derive the necessary information required for classifying the human activities more accurately. Later on, we used a feature selection method to select the most significant features. We applied Random Forest (RF) classifier for training and achieved 99.0% accuracy on the validation set.

### Citation

```bibtex
@inproceedings{tusar2021accelerometer,
  author = {Tusar, Zubair Rahman and Islam, Maksuda and Sharmin, Sadia},
  title = {Accelerometer Based Complex Nurse Care Activity Recognition Using Machine Learning Approach},
  year = {2021},
  isbn = {9781450384612},
  publisher = {Association for Computing Machinery},
  address = {New York, NY, USA},
  url = {https://doi.org/10.1145/3460418.3479390},
  doi = {10.1145/3460418.3479390},
  booktitle = {Adjunct Proceedings of the 2021 ACM International Joint Conference on Pervasive and Ubiquitous Computing and Proceedings of the 2021 ACM International Symposium on Wearable Computers},
  pages = {452–457},
  numpages = {6},
  keywords = {Feature Extraction, Human Activity Recognition, Nurse Care Activity Recognition, Random Forest},
  location = {Virtual, USA},
  series = {UbiComp/ISWC '21 Adjunct}
}
```


## Project Overview

This project focuses on developing and evaluating machine learning models to automatically recognize various nurse care activities using accelerometer sensor data. The work aims to improve healthcare monitoring and workflow analysis in nursing environments.

## Dataset

The project uses accelerometer data collected from multiple users (nurses) performing various care activities. The dataset includes:

- **Participants**: Users 2, 3, 4, 5, 6, 7, 9, 12, 17, 19, 21, 22
- **Data Type**: 3-axis accelerometer readings (x, y, z)
- **Activities**: 28 different nurse care activity types
- **Data Format**: CSV files with timestamps, accelerometer readings, and activity labels

### Dataset Structure
```
train dataset(given)/
├── train/
│   └── labeled_datetime_fixed/
│       ├── labeled_user2.csv
│       ├── labeled_user3.csv
│       └── ... (other user files)
```

## Methodology

### Data Preprocessing
1. **Window Creation**: Time-series data is segmented into overlapping windows
2. **Feature Extraction**: Statistical features extracted from each window:
   - Mean, Max, Min values for each axis
   - Standard deviation and median
   - Root mean square (RMS) values
3. **Data Filtering**: Various filtering techniques applied including:
   - Low-pass filtering
   - High-pass filtering
   - Feature reduction techniques

### Machine Learning Models
The project implements and compares several classification algorithms:

- **Random Forest Classifier**
- **K-Nearest Neighbors (KNN)**
- **XGBoost**

### Data Balancing Techniques
- **SMOTE (Synthetic Minority Oversampling Technique)**
- **Random Undersampling**
- **Cross-validation strategies**


## Feature Engineering

### Window Parameters
- **Window Size**: Various sizes tested (8 seconds, 10 seconds)
- **Hop Size**: Overlapping windows for better feature extraction
- **Minimum Length**: Minimum number of raw readings per window

### Statistical Features
For each axis (x, y, z) and each window:
- Mean
- Maximum and Minimum values
- Standard deviation
- Median
- Root Mean Square (RMS)

### Signal Processing
- **Low-pass filtering**: Removes high-frequency noise
- **High-pass filtering**: Removes low-frequency drift
- **Feature reduction**: Dimensionality reduction techniques

## Model Performance

The project evaluates models using:
- **Accuracy scores**
- **Precision, Recall, and F1-score**
- **Confusion matrices**
- **Cross-validation results**
- **Stratified K-fold validation**

## Requirements

The project uses the following main libraries:
- `pandas` - Data manipulation and analysis
- `numpy` - Numerical computing
- `scikit-learn` - Machine learning algorithms
- `scipy` - Scientific computing and signal processing
- `matplotlib` - Data visualization
- `seaborn` - Statistical data visualization
- `imblearn` - Imbalanced dataset handling
- `xgboost` - Gradient boosting framework

## Usage

### Environment Setup
1. Install required dependencies (see notebooks for specific imports)
2. Ensure access to the training dataset
3. Configure paths to data directories

### Running the Analysis
1. Start with the main window creation notebook
2. Experiment with different filtering approaches
3. Compare model performances using the evaluation notebooks
4. Use the latest model implementations in `25-7-2021 new runs/`

### Data Labeling
- Use notebooks in `data_labeling COLAB/` for manual data annotation
- Each user has a dedicated labeling notebook

## Results and Findings

The project explores various approaches to activity recognition:
- **Window-based feature extraction** proves effective for time-series classification
- **Signal filtering** (both high-pass and low-pass) improves model performance
- **Feature reduction** helps with computational efficiency
- **Data balancing** techniques address class imbalance issues
- **Ensemble methods** (Random Forest, XGBoost) show promising results