## Experimental Results

The four feature selection configurations were evaluated across five benchmark datasets and five classification algorithms.

### 1. Breast Cancer

<p align="center">
  <img src="breast-cancer-results.png" width="800" alt="Breast Cancer Classification Results"/>
</p>

<p align="center">
  <em>Classification performance on low-dimensional medical data.</em>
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
- On MNIST, MI + AFS improved Naive Bayes classification accuracy from 55.58% to 80.40%.
- PSO + CFS provided an alternative optimization-based feature selection strategy.
- The effectiveness of feature selection depended on dataset characteristics and classifier choice.
- No single method consistently outperformed all alternatives across every experimental setting.
