# Predictive Maintenance Intelligence

**Machine Learning-Based Machine Failure Prediction**\
**Domain:** Manufacturing\
**Author:** DHRUVU SS

## Project Overview

Predictive Maintenance Intelligence is an educational machine-learning
application that estimates machine-failure risk from operating-condition
and sensor measurements. It uses the **AI4I 2020 Predictive Maintenance
Dataset** from the UCI Machine Learning Repository and provides an
interactive web interface built with Streamlit.

The application allows users to explore the dataset, compare
classification models, and enter machine readings to obtain an estimated
failure probability.

> **Disclaimer:** This is an educational prototype based on synthetic
> data. It is not a certified industrial maintenance or safety system,
> and its predictions should not be used as the sole basis for
> operational decisions.

## Objectives

-   Explore and prepare the AI4I 2020 dataset.
-   Predict the overall machine-failure target from selected operating
    conditions.
-   Address class imbalance during model training.
-   Train and compare three machine-learning classifiers.
-   Evaluate models using multiple classification metrics.
-   Provide an interactive Streamlit application for exploring data and
    estimating failure risk.

## Dataset

-   **Name:** AI4I 2020 Predictive Maintenance Dataset
-   **Source:** UCI Machine Learning Repository
-   **Records:** 10,000 synthetic observations
-   **Target:** `Machine failure`

### Input Features

  Feature                     Description
  --------------------------- --------------------------------------------
  Type                        Product quality type (L, M, or H)
  Air temperature \[K\]       Air-temperature measurement in kelvin
  Process temperature \[K\]   Process-temperature measurement in kelvin
  Rotational speed \[rpm\]    Rotational speed in revolutions per minute
  Torque \[Nm\]               Torque in newton-metres
  Tool wear \[min\]           Accumulated tool wear in minutes

Identifier columns and individual failure-mode columns are not used as
predictors.

## Machine-Learning Models

The project trains and compares:

1.  Logistic Regression
2.  Random Forest
3.  Gradient Boosting

The fitted model pipelines include preprocessing and RandomOverSampler
for handling class imbalance. Oversampling is applied to training data
only; the held-out test data retains its original distribution.

The dataset is split using a stratified **80:20 train-test split** with
`random_state=42`. The model with the highest test-set F1-score is
selected for the prediction interface.

## Evaluation Metrics

Models are compared using:

-   Accuracy
-   Precision
-   Recall
-   F1-score
-   ROC-AUC

A confusion matrix is also displayed for the selected model. Actual
metric values are generated when the application trains the models; no
performance scores are claimed in this README.

## Application Modules

### 1. Overview

Displays dataset totals, normal records, failure records, failure rate,
and data visualisations.

### 2. Model Comparison

Compares the three classifiers using evaluation metrics, a selectable
metric chart, and a confusion matrix.

### 3. Predict Failure

Accepts product type and five sensor measurements, then displays the
model-estimated failure probability and a lower/higher predicted-risk
label. The application uses a 0.5 classification threshold.

### 4. About Project

Explains the project, dataset, features, methodology, and limitations.

## Technology Stack

-   Python 3.10 or newer
-   Pandas
-   NumPy
-   Scikit-learn
-   Imbalanced-learn
-   Streamlit
-   Plotly
-   Requests

## Project Structure

The exact folder names may vary slightly depending on the supplied
project files. A typical layout is:

``` text
Predictive-Maintenance-Intelligence/
├── app.py
├── train_model.py
├── requirements.txt
├── README.md
├── data/
└── models/
```

Include the actual files and folders from your project. Do not upload
your virtual environment (`venv`) or Python cache folders.

## Installation and Setup

### 1. Clone the repository

``` bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

Replace the URL with your own GitHub repository URL.

### 2. Create and activate a virtual environment (recommended)

**Windows:**

``` bash
python -m venv venv
venv\Scripts\activate
```

\*\* macOS / Linux:\*\*

``` bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

``` bash
pip install -r requirements.txt
```

### 4. Run the application

``` bash
streamlit run app.py
```

Open the local URL shown in the terminal by Streamlit.

The training script can download the dataset archive from the UCI
repository if the dataset is not already available locally. Internet
access is required for that initial download.

## Limitations

-   The dataset is synthetic and may not represent every real industrial
    environment.
-   The models have not been validated on live factory data.
-   A predicted probability is an estimate, not a guarantee of failure
    or normal operation.
-   The fixed 0.5 threshold may not be appropriate for every maintenance
    setting.
-   The prototype does not include live sensor integration or automated
    maintenance scheduling.

## Future Enhancements

-   Validate and retrain models using representative industrial data.
-   Apply cross-validation and broader hyperparameter tuning.
-   Calibrate probabilities and select thresholds with maintenance
    experts.
-   Add explainable-AI features to show which measurements influence
    predictions.
-   Integrate secure live sensor streams and maintenance history.
-   Add prediction history and downloadable evaluation reports.

## References

1.  Matzka, S. (2020). *AI4I 2020 Predictive Maintenance Dataset*. UCI
    Machine Learning Repository. https://doi.org/10.24432/C5HS5C
2.  Pedregosa, F. et al. (2011). Scikit-learn: Machine Learning in
    Python. *Journal of Machine Learning Research, 12*, 2825--2830.
3.  Scikit-learn documentation: https://scikit-learn.org/stable/
4.  Streamlit documentation: https://docs.streamlit.io/
5.  Imbalanced-learn documentation: https://imbalanced-learn.org/
6.  Plotly Python documentation: https://plotly.com/python/

------------------------------------------------------------------------

**Author: DHRUVU SS**
