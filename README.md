# Customer Segmentation using K-Means

Exploratory customer segmentation using the Customer Personality Analysis marketing campaign dataset.

## Notebooks
- [Original exploration](Customer%20Segmentation%20using%20K-Means.ipynb)
- [Improved workflow](Customer_Segmentation_Improved.ipynb): customer feature engineering, selected behavior variables, train-independent scaling for this unsupervised analysis, elbow and silhouette diagnostics, cluster profiling, and visualization.

## Dataset
Download the Customer Personality Analysis dataset and place `marketing_campaign.csv` beside the improved notebook. The file is tab-separated.

## Run
Open `Customer_Segmentation_Improved.ipynb` in Jupyter or Colab and run all cells. Install dependencies in the first cell.

## Interpretation and limitations
Cluster IDs are arbitrary. Name segments only after reviewing their profile values. K-Means is sensitive to outliers, scaling, and feature selection. This is exploratory segmentation, not proof that a marketing action increases revenue. Metrics are generated when the notebook runs and are not hard-coded.
