# Predicting Computer Responsiveness Degradation Using System Telemetry and Machine Learning

**Avnish Kumar**  
May 27, 2026

## Overview

This project investigates whether system telemetry can be used to predict computer responsiveness degradation ("lag") before it occurs.

This project analyzes CPU utilization, memory usage, disk utilization, process
count, and write-delay measurements collected from an Azure Virtual Machine.

Four machine learning models were applied:

- Linear Regression
- Decision Tree Regression
- K-Nearest Neighbors (KNN)
- Logistic Regression

Logistic Regression with SMOTE balancing produced the strongest results,
successfully identifying 81% of observed lag events.

## Key Findings

1. No single system metric consistently explains responsiveness degradation.
2. Memory pressure and multitasking were strongly associated with instability.
3. Lag appears to behave as a threshold phenomenon rather than a simple
   linear relationship.
4. Telemetry-based monitoring can potentially identify instability before
   significant responsiveness degradation occurs.

## Research Paper

Paper Link: https://github.com/avnish-kumar1/data-science-computer-lag/blob/main/Data%20Science%20Final%20Project%20-%20Paper%20Version%20(Predicting%20Computer%20Responsiveness%20Degradation%20Using%20System%20Telemetry%20and%20Machine%20Learning%20-%20Avnish%20Kumar).pdf

## Analysis

The analysis and machine learning are avaliable as a Colab notebook linked below:
The analysis and machine learning models are available here in GitHub, originally as a Google Colab notebook.

Notebook Link: https://github.com/avnish-kumar1/data-science-computer-lag/blob/main/DataScienceFinalProject.ipynb

## Dataset

The complete dataset is hosted on Kaggle:

Kaggle Link: https://www.kaggle.com/datasets/avnishkumar5/crashes-in-massachusetts-from-2022-2023 

## Methodology

Telemetry was collected from an Azure Virtual Machine using Python's
`psutil` library. Measurements were collected at five-second intervals
during several workload phases, including light use, CPU-intensive workloads,
memory-intensive workloads, disk stress, and recovery.

## Author

**Avnish Kumar**

May 2026