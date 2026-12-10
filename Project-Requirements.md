# Project Requirements

The project requirements depend on the number of students working together.

## Experimental requirements

| Requirement | Group of 2 | Group of 3 |
|---|---|---|
| Input modalities | Gene expression, CNV and DNA methylation | Same |
| Omics configurations | Each modality individually and combined multi-omics | Same, with additional modality combinations |
| Conventional classifiers | Logistic Regression or MLP | Both Logistic Regression and MLP |
| Graph Neural Networks | At least one GNN architecture | At least two GNN architectures |
| Graph construction | One similarity-based strategy | At least two graph construction strategies |
| Data splitting | Stratified 5-fold cross-validation | Stratified 5-fold cross-validation |
| Hyperparameter tuning | Grid Search or manual search | Grid Search or Optuna |
| Statistical analysis | Mean and standard deviation across folds | 95% confidence intervals and statistical comparisons |
| Ablation studies | At least 1 | At least 2 |
| Error analysis | Analysis by molecular subtype | Analysis by molecular subtype and additional error patterns |
| HPC usage | Required | Required |

## General requirements

### Data retrieval and preprocessing

Use breast cancer data from **TCGA-BRCA**, considering the following omics modalities:

- **Gene expression:** transcriptomic profiles.
- **Copy Number Variation (CNV):** genomic alterations.
- **DNA methylation:** epigenomic profiles.

The five PAM50 molecular subtypes will be used as classification targets:

- Luminal A.
- Luminal B.
- HER2-enriched.
- Basal-like.
- Normal-like.

You must document the data retrieval and preprocessing pipeline, including:

- Identification and matching of patients across omics datasets.
- Selection of relevant molecular features.
- Handling of missing values.
- Normalization and feature scaling.
- Handling of class imbalance, if necessary.

Ensure that all omics modalities and subtype labels are correctly matched to the same patients.

### Single-omics and multi-omics representations

You are expected to investigate the contribution of individual omics modalities and their integration.

At a minimum, compare:

- Gene expression only.
- CNV only.
- DNA methylation only.
- Combined multi-omics representation.

The comparison should help determine whether integrating multiple molecular data types improves subtype classification compared with using individual modalities.

The choice of integration strategy should be justified. Possible approaches include early integration (feature concatenation) and other strategies that combine information from different modalities.

### Patient Similarity Graph construction

A central objective of the project is to construct a **Patient Similarity Graph**, where:

- Each node represents a patient.
- Node features contain molecular information.
- Edges represent similarities between patients based on their omics profiles.

You must investigate and document the graph construction procedure.

In particular, justify:

- The similarity metric used to compare patients.
- Whether similarity is calculated using individual modalities or combined representations.
- The strategy used to define edges (e.g. k-nearest neighbors or similarity threshold).
- The choice of graph connectivity parameters.
- Whether the graph is weighted or unweighted.

Groups of three must additionally investigate at least one alternative graph construction strategy.

The resulting graph should be analysed to understand its main properties, including node degree distribution, connectivity and potential isolated nodes.

### Graph Neural Networks

You are expected to implement at least one Graph Neural Network architecture for molecular subtype classification.

Possible architectures include:

- Graph Convolutional Networks (GCN).
- Graph Attention Networks (GAT).
- GraphSAGE.

The GNN should use patient molecular features and graph connectivity to predict the five PAM50 subtypes.

The choice of architecture should be justified according to the characteristics of the constructed graph and the classification task.

Groups of three must compare at least two GNN architectures.

### Conventional machine learning baselines

Conventional machine learning models must be implemented as baselines to evaluate the contribution of graph-based learning.

Recommended classifiers include:

- Logistic Regression (LR).
- Multi-Layer Perceptron (MLP).

These models should be evaluated using the same omics configurations as the GNN models, where applicable.

This comparison is important to determine whether exploiting relationships between patients through graph connectivity provides an advantage over conventional feature-based classification.

### Data splitting and cross-validation

Use stratified 5-fold cross-validation to evaluate model performance.

All samples must be assigned to folds at the patient level. Multiple samples or measurements belonging to the same patient must never be distributed across different folds.

Pay particular attention to information leakage during graph construction.

All preprocessing steps involving learned parameters, including feature selection, normalization and dimensionality reduction, must be fitted using training data only.

The graph construction procedure must also be consistent with the chosen evaluation protocol. Clearly distinguish between transductive and inductive learning settings, and ensure that test labels are never used during training, graph construction or model selection.

### Hyperparameter tuning and model evaluation

Hyperparameter tuning should investigate the parameters that have the greatest impact on model performance.

Examples include:

- Learning rate.
- Batch size.
- Number of training epochs.
- Number of GNN layers.
- Hidden dimension.
- Dropout rate.
- Number of nearest neighbours (k) or similarity threshold.
- Graph integration strategy.

Use an appropriate validation strategy to select hyperparameters.

Report performance using appropriate classification metrics, including:

- Accuracy.
- Precision and recall.
- Macro-F1 and weighted-F1.
- Balanced accuracy.
- Confusion matrix.

ROC-AUC can also be reported using an appropriate multiclass strategy.

Pay particular attention to class imbalance: accuracy alone is not sufficient to assess performance across the five molecular subtypes.

### Ablation studies

Ablation studies should investigate the contribution of individual components of the proposed approach.

Examples include:

- Removing one omics modality at a time.
- Comparing single-omics and multi-omics representations.
- Comparing different feature integration strategies.
- Evaluating the contribution of graph connectivity by comparing GNNs with conventional classifiers.
- Comparing weighted and unweighted graphs.
- Investigating the effect of different graph connectivity parameters.

Each ablation should address a specific research question.

### Statistical analysis and error analysis

Results should be analysed beyond aggregate performance metrics.

At a minimum, investigate:

- Performance across the five PAM50 subtypes.
- Confusion matrices and misclassified patients.
- Differences between single-omics and multi-omics approaches.
- Variability across cross-validation folds.

Groups of three should additionally investigate confidence intervals and statistical comparisons between relevant model configurations.

Try to understand which molecular subtypes are more difficult to distinguish and whether particular omics modalities contribute more to specific classification errors.

## Experimental design and reporting

Every experiment must have a clear motivation and a specific objective.

Avoid running all possible combinations of omics modalities, graph construction strategies, GNN architectures and hyperparameters without a clear experimental rationale.

The final report should include:

- A description of the dataset and preprocessing pipeline.
- Description of the selected omics modalities.
- Explanation of the multi-omics integration strategy.
- Description and analysis of the Patient Similarity Graph.
- Description of the implemented GNN architecture.
- Description of the conventional machine learning baselines.
- Justification of the main experimental choices.
- Experimental results and appropriate evaluation metrics.
- Statistical analysis and uncertainty estimates.
- Ablation studies and model comparisons.
- Error analysis.
- Limitations of the proposed approach.

Reproducibility is essential: document random seeds, hyperparameters, data partitions, preprocessing choices, graph construction parameters and software versions.

**All experiments must be performed on the university HPC cluster.**