<h1 align="center">High-Dimensional Feature Selection</h1>

<p align="center">
<strong>A Comparative Study of Natural Computation Methods</strong><br>
Natural Computation Methods for Machine Learning | Uppsala University | 2025
</p>

<p align="center">
<img src="https://img.shields.io/badge/Research-Machine_Learning-blue"/>
<img src="https://img.shields.io/badge/Method-Attention-green"/>
<img src="https://img.shields.io/badge/Method-Particle_Swarm_Optimization-orange"/>
<img src="https://img.shields.io/badge/Method-Mutual_Information-purple"/>
</p>

## Overview

This project investigates feature selection strategies for high-dimensional classification tasks.

High-dimensional datasets often contain redundant or noisy features, increasing computational costs, reducing model generalization, and introducing the risk of overfitting.

We compare attention-based learning, information-theoretic methods, and swarm intelligence to investigate effective feature selection across different data domains.

## Research Objectives

- Investigate feature selection strategies for high-dimensional datasets.
- Compare attention-based and optimization-based feature selection methods.
- Explore the integration of mutual information with adaptive attention learning.
- Evaluate classification performance across different datasets and classifiers.
- Analyze the relationship between feature selection, dimensionality, and classification performance.

## Feature Selection Methods

Four experimental configurations were investigated:

| Method | Description |
|---|---|
| Baseline | Classification using all original features |
| AFS | Attention-based Feature Selection |
| MI + AFS | Mutual Information-guided Attention-based Feature Selection |
| PSO + CFS | Particle Swarm Optimization with Correlation-based Feature Selection |

## Methodology

### Attention-Based Feature Selection (AFS)

<p align="center">
  <img src="afs-architecture.png" width="800" alt="AFS Architecture"/>
</p>

<p align="center">
  <em>Attention-based feature selection architecture with feature weighting and supervised learning.</em>
</p>

The AFS framework consists of two main components:

- **Attention Module:** Learns feature importance and generates attention weights.
- **Learning Module:** Performs prediction using weighted input features.

The model adaptively updates feature importance through supervised learning and backpropagation.

### Mutual Information + AFS (MI + AFS)

The hybrid approach combines statistical prior information with adaptive attention-based learning.

The proposed workflow includes:

1. Calculate mutual information between individual features and target labels.
2. Use mutual information scores as prior knowledge for attention initialization.
3. Refine feature importance through attention-based learning.
4. Select informative features for downstream classification.

This approach explores how statistical feature relevance can complement learned feature importance in high-dimensional data.

### Particle Swarm Optimization + CFS (PSO + CFS)

Particle Swarm Optimization (PSO) is combined with Correlation-based Feature Selection (CFS) as the fitness function.

Each particle represents a candidate feature subset using binary encoding.

The optimization process searches for feature subsets that:

- Maximize feature relevance to target labels.
- Minimize redundancy among selected features.
- Reduce input dimensionality.

## Datasets

Five benchmark datasets from different application domains were used to evaluate the feature selection methods.

| Dataset | Domain | Samples | Original Features | Selected Features |
|---|---|---:|---:|---:|
| Breast Cancer | Medical | 570 | 30 | 15 |
| Colon Cancer | Bioinformatics | 62 | 2000 | 400 |
| HAR | Human Activity Recognition | 10299 | 561 | 260 |
| ISOLET | Speech Recognition | 7797 | 617 | 300 |
| MNIST | Image Classification | 60000 | 784 | 256 |

The datasets cover different sample sizes, feature dimensions, and classification tasks.

## Experimental Evaluation

The four feature selection configurations were evaluated using five classification algorithms:

- Support Vector Machine (SVM)
- Random Forest (RF)
- Naive Bayes (NB)
- Decision Tree (DT)
- K-Nearest Neighbors (KNN)

**Evaluation Metric:** Classification Accuracy

## Experimental Results

### 1. Breast Cancer

<p align="center">
  <img src="breast-cancer-results.png" width="800" alt="Breast Cancer Classification Results"/>
</p>

<p align="center">
  <em>Classification performance across feature selection methods on low-dimensional medical data.</em>
</p>

### 2. Colon Cancer

<p align="center">
  <img src="colon-cancer-results.png" width="800" alt="Colon Cancer Classification Results"/>
</p>

<p align="center">
  <em>Feature selection performance on high-dimensional, small-sample gene expression data.</em>
</p>

### 3. Human Activity Recognition (HAR)

<p align="center">
  <img src="har-results.png" width="800" alt="HAR Classification Results"/>
</p>

<p align="center">
  <em>Classification performance on human activity recognition data collected from smartphone sensors.</em>
</p>

### 4. ISOLET

<p align="center">
  <img src="isolet-results.png" width="800" alt="ISOLET Classification Results"/>
</p>

<p align="center">
  <em>Comparison of feature selection methods on speech recognition data.</em>
</p>

### 5. MNIST

<p align="center">
  <img src="mnist-results.png" width="800" alt="MNIST Classification Results"/>
</p>

<p align="center">
  <em>Classification performance on handwritten digit recognition with reduced input dimensionality.</em>
</p>

## Key Findings

- MI + AFS demonstrated competitive performance across multiple datasets and classifiers.
- Combining statistical prior knowledge with adaptive attention learning showed potential benefits for high-dimensional feature selection.
- On MNIST, MI + AFS improved Naive Bayes classification accuracy from 55.58% to 80.40%, representing an improvement of 24.82 percentage points.
- PSO + CFS provided an alternative optimization-based feature selection strategy.
- AFS demonstrated the potential of attention mechanisms for supervised feature selection.
- Feature selection performance depended on dataset characteristics and classifier choice.
- No single method consistently outperformed all alternatives across every experimental setting.

## Technologies and Methods

- Machine Learning
- Attention Mechanisms
- Mutual Information
- Particle Swarm Optimization
- Correlation-based Feature Selection
- Swarm Intelligence
- High-Dimensional Data Modeling
- Supervised Classification
- Comparative Experimental Analysis

## Limitations and Future Work

- Explore multi-head attention mechanisms for feature selection.
- Extend the approaches to regression and clustering tasks.
- Evaluate the methods on additional benchmark datasets.
- Investigate task-adaptive feature selection strategies.
- Explore integration with end-to-end deep learning models.

## References

- Gui, N., Ge, D., & Hu, Z. (2019). AFS: An Attention-Based Mechanism for Supervised Feature Selection. Proceedings of the AAAI Conference on Artificial Intelligence.
- Harb, H. M., & Desuky, A. S. (2014). Feature Selection on Classification of Medical Datasets Based on Particle Swarm Optimization.
- LIBSVM Data: Classification, Regression, and Multi-label.

## Project Information

- University: Uppsala University
- Course: Natural Computation Methods for Machine Learning
- Year: 2025
- Team Members: Xinyu Meng, Youya Zhang, Zixuan He

## Repository Scope

This repository serves as a research project showcase documenting the methodology, experimental results, and key findings of a collaborative university course project.
