# Customer Segmentation using K-Means

An exploratory machine-learning project that groups customers by purchasing and engagement behaviour using the **Customer Personality Analysis** marketing campaign dataset.

The repository contains an original notebook and a cleaner, reproducible workflow. For a fresh run, use **`Customer_Segmentation_Improved.ipynb`**.

## Project overview

Customer segmentation helps explore similarities between customers using attributes such as income, recency, spending, purchase channels, website visits, and campaign responses. This project prepares behavioural features, scales them, evaluates candidate cluster counts, and profiles the resulting groups.

## Dataset

- Dataset: Customer Personality Analysis marketing campaign dataset.
- The original notebook output shows **2,240 rows and 29 columns**.
- The improved notebook expects a local file named **`marketing_campaign.csv`** in the repository root.
- The CSV is tab-separated, so the notebook reads it with `sep="\t"`.
- The dataset is not committed to this repository. Download it from its source and place the file beside the improved notebook.

## Workflow

1. Load the tab-separated customer dataset.
2. Inspect the data and handle missing income values.
3. Engineer customer behaviour features, including age, total spending, total purchases, and campaign acceptances where the source columns are available.
4. Select numeric behaviour features and handle missing or infinite values.
5. Standardize selected features because K-Means uses distance calculations.
6. Compare candidate cluster counts using the elbow curve (inertia) and silhouette score.
7. Fit the final K-Means model using the best silhouette score among the tested values.
8. Review cluster sizes, average feature profiles, and an income-versus-spending scatter plot.

## Notebooks

| Notebook | Purpose |
|---|---|
| [Improved workflow](Customer_Segmentation_Improved.ipynb) | Recommended reproducible workflow with feature engineering, scaling, elbow and silhouette diagnostics, cluster profiling, and visualization. |
| [Original exploration](Customer%20Segmentation%20using%20K-Means.ipynb) | Earlier exploratory notebook with the initial four-cluster analysis and saved outputs. |

## Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn (StandardScaler, KMeans, silhouette score)
- Jupyter Notebook / Google Colab

## Run locally

1. Clone this repository:
   ```bash
   git clone https://github.com/anantha223/Customer-Segmentation-using-K-Means.git
   cd Customer-Segmentation-using-K-Means
   ```
2. Create and activate a virtual environment (optional but recommended).
3. Install dependencies:
   ```bash
   python -m pip install -r requirements.txt
   ```
4. Put `marketing_campaign.csv` in the repository root.
5. Open `Customer_Segmentation_Improved.ipynb` in Jupyter or Google Colab and run the cells from top to bottom.

## Results and interpretation

The original notebook's saved output shows four cluster labels for the 2,240 customer records and an income-versus-total-spending visualization. The improved notebook calculates the candidate cluster scores and final cluster profile when it is run with the dataset.

**No final silhouette score or model-performance figure is claimed here**, because the improved workflow's current committed notebook does not contain a saved execution result. Run it to generate the elbow plot, silhouette comparison, cluster sizes, profile table, and scatter plot.

Cluster IDs are arbitrary labels, not customer categories by themselves. Interpret each segment from its profile values before assigning a business name.

## Limitations

- K-Means is sensitive to feature selection, scaling, and outliers.
- The selected cluster count depends on the data and the tested range of values.
- This is an exploratory segmentation exercise; it does not establish that a marketing action will increase revenue.
- Review segment stability and business context before using clusters for operational decisions.

## Repository structure

```text
Customer-Segmentation-using-K-Means/
├── .github/
│   ├── scripts/
│   │   └── validate_notebooks.py
│   └── workflows/
│       └── notebook-validation.yml
├── Customer Segmentation using K-Means.ipynb
├── Customer_Segmentation_Improved.ipynb
├── requirements.txt
├── scripts/
│   └── validate_notebooks.py
└── README.md
```

## Notebook validation

A GitHub Actions workflow checks notebook JSON structure and Python syntax on pushes and pull requests affecting notebooks or the validator workflow.

---

If you find this project useful, feel free to explore the notebooks and share feedback.
