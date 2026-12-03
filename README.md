
# Pseudo-Siamese GRN Inference

## Google Colab

The complete implementation of the proposed model is available in Google Colab.

[Open the Notebook in Google Colab](https://colab.research.google.com/drive/1-BvR_jdkLAWemTtw1XhLOw_Yy65vovHq#scrollTo=mmh-KnF7nMj-)

## Overview
This repository contains the implementation of a deep learning model for Gene Regulatory Network (GRN) inference using a Pseudo-Siamese architecture based on Gated Recurrent Units (GRU) and Dense neural networks.

The model aims to predict regulatory interactions between transcription factors (TFs) and target genes using gene expression data.

## Model Architecture
The proposed model consists of two parallel branches with separate parameters:

- **GRU layers:** Extract temporal features from gene expression profiles.
- **Dense layers:** Learn higher-level representations of the extracted features.
- **Classification head:** Combines the representations from both branches to predict regulatory interactions.

The model uses binary classification to assign interaction scores to ordered regulator-target gene pairs.

## Datasets
The model is evaluated using benchmark datasets from:

- DREAM4
- DREAM5

## Evaluation Metrics
Model performance is evaluated using the following metrics:

- Area Under the Receiver Operating Characteristic Curve (AUROC)
- Area Under the Precision-Recall Curve (AUPR)
- Average Precision (AP)
- Early Precision Rate (EPR)
- F1-score
- Matthews Correlation Coefficient (MCC)
- Accuracy (ACC)

## Requirements
The implementation uses Python and PyTorch.

Main dependencies include:
- NumPy
- Pandas
- PyTorch
- Scikit-learn
- Matplotlib

## How to Run
1. Download or clone this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Configure the dataset paths.
5. Run the notebook cells sequentially to train and evaluate the model.

## Repository Contents
- `Proposed_GRN_Model_1405_ipynb.ipynb`: Main implementation of the proposed GRN inference model.

## Author
Zahra Shahabadi

## License
No license has been specified for this repository.
