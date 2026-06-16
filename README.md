# Anomaly-Based Network Intrusion Detection Using One-Class Classification

Benchmark of six one-class classification detectors plus a score-level ensemble
for network intrusion detection, evaluated on the UNSW-NB15 and CSE-CIC-IDS2018
datasets.

Detectors: Isolation Forest, One-Class SVM, Autoencoder, Deep SVDD, Robust PCA,
Minimum Covariance Determinant. Threshold selection uses Youden''s J on a
held-out validation split (leak-free protocol).

## Contents

- Capstone_Code.ipynb : full pipeline (preprocessing, training, evaluation, figures)
- outputs/ : result tables (CSV) and figures (PNG)

## Datasets

The datasets are not included in this repository. Download them and place the
files like this:

    data/
      UNSW_NB15_training-set.csv
      UNSW_NB15_testing-set.csv
      CIC-IDS-2018/
        *_TrafficForML_CICFlowMeter.csv

UNSW-NB15: https://research.unsw.edu.au/projects/unsw-nb15-dataset
(use the partitioned training-set and testing-set CSV files)

CSE-CIC-IDS2018: https://www.unb.ca/cic/datasets/ids-2018.html
Download the labeled CSVs with the AWS CLI:

    aws s3 sync --no-sign-request --region <your-region> "s3://cse-cic-ids2018/Processed Traffic Data for ML Algorithms/" data/CIC-IDS-2018/

By default the notebook looks for a data folder next to it. To use a different
location, set the NIDS_DATA_DIR environment variable.

## Requirements

Python 3 with: numpy, pandas, scikit-learn, matplotlib, scipy, pyarrow.

## Author

Mohamed Amine Chamam, Software Engineering, MedTech (South Mediterranean University).
Supervisor: Dr. Ikram Saadaoui.
