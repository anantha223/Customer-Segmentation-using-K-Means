# Customer Segmentation using K-Means

An exploratory customer segmentation project using the Customer Personality Analysis marketing campaign dataset.

## Notebooks

- [Original notebook](Customer%20Segmentation%20using%20K-Means.ipynb): initial analysis and K-Means clustering.
- [Improved notebook](Customer_Segmentation_Improved.ipynb): reproducible workflow with portable data loading, current-year age calculation, selected behavior features, feature scaling, elbow and silhouette diagnostics, and cluster profiling.

## Workflow in the improved notebook

1. Load the tab-separated `marketing_campaign.csv` file.
2. Handle missing income values and engineer age, total spending, purchase count, and campaign acceptances where source columns exist.
3. Select interpretable numeric customer behavior features and impute remaining missing values.
4. Standardize selected features before applying K-Means.
5. Compare candidate cluster counts using inertia and silhouette score.
6. Profile cluster sizes and average feature values, then visualize income versus spending when those fields are available.

## Dataset

Download the Customer Personality Analysis dataset and place `marketing_campaign.csv` beside the notebook. The dataset is not included in this repository.

## Run

Open `Customer_Segmentation_Improved.ipynb` in Jupyter or Google Colab, install the dependencies in its first cell, and run all cells. Update the dataset path if needed.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn.

## Notes

Cluster IDs are arbitrary. Assign business labels such as high-value or low-engagement only after inspecting the cluster profile table. K-Means results depend on selected features, outliers, and the number of clusters. This is exploratory analysis; business impact has not been experimentally established.
