
# Glioma IDH Mutation Prediction Using Multimodal Machine Learning and Deep Learning

## Project Overview

This project investigates the use of machine learning and deep learning to predict **IDH mutation status in glioma brain tumours** using MRI images and clinical patient information.

The research focuses on comparing clinical-only models with multimodal models that combine brain MRI scans and clinical features. The objective is to determine whether integrating multiple data sources can improve prediction accuracy and classification performance.

This project was developed as part of an **MSc Data Science research project at the University of Hertfordshire, UK**.

## Research Question

**Does combining brain MRI images with clinical information improve glioma IDH mutation classification compared with using clinical information alone?**

## Dataset

**Dataset:** UCSF Preoperative Diffuse Glioma MRI (UCSF-PDGM)

The dataset includes multi-sequence brain MRI scans, clinical information and molecular tumour characteristics.

After data cleaning and preprocessing:

| Dataset Information | Count |
|---|---:|
| Original examination records | 501 |
| Eligible patients | 495 |
| IDH-Wildtype patients | 392 |
| IDH-Mutant patients | 103 |
| Training patients | 346 |
| Validation patients | 74 |
| Reserved test patients | 75 |

**MRI inputs:** FLAIR and contrast-enhanced T1-weighted (T1c) images.

**Clinical inputs:** Age and Sex.

**Prediction target:** IDH mutation status (0 = Wildtype, 1 = Mutant).

## Methodology

The research workflow consists of:

1. **Data Collection and Cleaning:** Loading clinical metadata, handling follow-up records, validating IDH labels and checking missing values.
2. **Exploratory Data Analysis:** Examining class distribution, clinical characteristics and MRI sequences.
3. **MRI Preprocessing:** Selecting MRI slices, intensity normalisation, image resizing and verifying scan alignment.
4. **Clinical Feature Preparation:** Age standardisation and Sex encoding.
5. **Model Development:** Training clinical-only and multimodal classification models.
6. **Model Evaluation:** Evaluating predictions using multiple classification metrics.
7. **Comparative Analysis:** Investigating the predictive contribution of MRI and clinical information.

## Machine Learning Models

### Clinical-Only Models

**1. Logistic Regression**

A baseline model using Age and Sex to predict IDH mutation status.

**2. XGBoost Classifier**

A gradient-boosted decision-tree model designed to capture potentially nonlinear relationships between clinical features.

### Multimodal Models

**3. Multimodal Convolutional Neural Network (CNN)**

A deep learning model combining MRI features extracted through convolutional layers and attention-based slice aggregation with clinical features extracted through a neural network.

**4. Radiomics-Inspired Multimodal XGBoost**

An additional experimental model that combines engineered MRI intensity and texture features with Age and Sex using gradient-boosted decision trees.

The CNN and Logistic Regression have completed validation results. XGBoost experiments are additional comparisons whose results should be reported after execution and evaluation.

## Current Model Results

The following results were obtained on the existing 74-patient validation cohort at a classification threshold of 0.5.

| Evaluation Metric | Clinical Logistic Regression | Multimodal CNN |
|---|---:|---:|
| Accuracy | 85.14% | **87.84%** |
| Precision | 61.11% | **75.00%** |
| Recall | **73.33%** | 60.00% |
| Specificity | 88.14% | **94.92%** |
| F1-Score | 0.6667 | 0.6667 |
| Balanced Accuracy | **0.8073** | 0.7746 |
| ROC-AUC | 0.8972 | **0.9073** |
| Average Precision | 0.7511 | **0.7805** |

### Key Findings

The multimodal CNN achieved higher accuracy, precision, specificity, ROC-AUC and average precision compared with the clinical-only Logistic Regression baseline.

However, recall and balanced accuracy decreased, indicating that the combined model did not consistently outperform clinical-only prediction across every evaluation metric.

These results suggest that combining MRI and clinical information may provide useful predictive information, although further validation is required to confirm the reliability of the observed improvements.

## Technologies and Libraries

- **Programming Language:** Python
- **Development Environment:** Google Colab, Jupyter Notebook
- **Deep Learning:** PyTorch
- **Machine Learning:** Scikit-learn, XGBoost
- **Data Processing:** Pandas, NumPy
- **Medical Imaging:** NiBabel
- **Image Processing:** scikit-image
- **Visualisation:** Matplotlib
- **Storage:** Google Drive
- **Version Control:** Git and GitHub

## Evaluation Metrics

The models are evaluated using:

- Accuracy and Balanced Accuracy
- Precision, Recall and Specificity
- F1-Score
- ROC-AUC
- Average Precision
- Confusion Matrices
- ROC and Precision-Recall Curves

## How to Run the Project

1. Obtain authorised access to the UCSF-PDGM dataset.
2. Open the project notebook in Google Colab or a compatible Jupyter environment.
3. Install the required Python dependencies.
4. Configure the dataset directory in the notebook.
5. Run the data preprocessing and validation cells.
6. Train the models and generate validation predictions.
7. Compare performance metrics and visualisations.

The notebook uses the UCSF-PDGM metadata file and patient-specific MRI volumes. Dataset paths must be adjusted for the local environment.

## Research Limitations

- The dataset contains an imbalanced distribution of IDH mutation classes.
- The models have been evaluated on a relatively small validation cohort.
- The validation partition has been examined during previous model-development experiments.
- The previously examined test partition must not be described as an untouched independent test set.
- Model performance may not generalise to other clinical populations or imaging protocols.
- Further independent validation is required before any clinical application.

**Disclaimer:** This project is intended for academic research and experimentation only. The models are not validated medical diagnostic tools and must not be used for clinical decision-making.

## Future Work

Future developments may include improved tumour-specific feature extraction, repeated patient-level cross-validation, probability calibration, external validation and further investigation of multimodal feature-fusion strategies.

## Conclusion

This project demonstrates the development and comparative evaluation of clinical-only and multimodal approaches for glioma IDH mutation prediction.

Initial findings indicate that combining MRI and clinical information can improve selected classification metrics. However, the results also highlight trade-offs between precision, recall and other performance measures, emphasising the importance of careful validation in medical AI research.



## Author 
**Name :** Vinay Kumar  
**Programme:** MSc Data Science 
**University:** University of Hertfordshire, United Kingdom  
**Research Area:** Medical Image Analysis, Machine Learning, Deep Learning and Multimodal Data Fusion
