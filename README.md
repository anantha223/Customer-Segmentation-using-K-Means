# Customer Segmentation using K-Means

An exploratory machine-learning project that groups customers by purchasing and engagement behaviour using the **Customer Personality Analysis** marketing campaign dataset.

The repository contains an original notebook and a cleaner, reproducible workflow. For a fresh run, use **`Customer_Segmentation_Improved.ipynb`**.

## Project overview

Customer segmentation helps explore similarities between customers using attributes such as income, recency, spending, purchase channels, website visits, and campaign responses. This project prepares behavioural features, scales them, evaluates candidate cluster counts, and profiles the resulting groups.

## Dataset

- Dataset: Customer Personality Analysis marketing campaign dataset.
- The dataset contains **2,240 customer records and 29 source columns**.
- The improved notebook expects a local file named **`marketing_campaign.csv`** in the repository root.
- The CSV is tab-separated, so the notebook reads it with `sep="\\t"`.
- The dataset is not committed to this repository. Download it from its source and place the file beside the improved notebook.

## Workflow

1. Load the tab-separated customer dataset.
2. Inspect the data and handle missing income values.
3. Engineer customer behaviour features, including age, total spending, total purchases, and campaign acceptances where the source columns are available.
4. Select seven numeric behaviour features: Income, Age, Recency, Total_Spending, Total_Purchases, NumWebVisitsMonth, and Campaign_Acceptances.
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

The following results are from the improved notebook run shared for this project:

- **Customers evaluated:** 2,240
- **Features used:** 7
- **Age reference year:** 2014 (fixed to keep the engineered age feature reproducible)
- **Best K among the tested cluster counts:** 2
- **Silhouette score:** 0.3029

### Cluster profiles

The table reports the mean feature values for each cluster, along with the number of customers. Income and spending values are shown in the dataset's original units.

| Feature | Cluster 0 | Cluster 1 |
|---|---:|---:|
| Customer count | 1,237 | 1,003 |
| Income | 36,780.91 | 71,301.18 |
| Age | 43.30 | 47.53 |
| Recency | 48.89 | 49.38 |
| Total spending | 153.15 | 1,164.05 |
| Total purchases | 9.46 | 21.52 |
| Web visits per month | 6.50 | 3.86 |
| Campaign acceptances | 0.18 | 0.77 |

**Cluster 0 – Lower-spending customers:** This group has lower average income, spending, and purchase frequency, with more monthly web visits and fewer campaign acceptances than Cluster 1.

**Cluster 1 – Higher-spending customers:** This group has higher average income, spending, and purchase frequency, with fewer monthly web visits and more campaign acceptances than Cluster 0.

These labels describe the observed profiles; they do not show that income or campaign acceptance causes higher spending. A silhouette score of 0.3029 indicates some separation between the two groups, but also suggests overlap. The clustering should be treated as exploratory rather than as proof of sharply distinct customer types.

## Limitations

- K-Means is sensitive to feature selection, scaling, and outliers.
- The dataset includes extreme values, including a maximum income of 666,666 and a maximum engineered age of 121 in the run's descriptive statistics. These may affect distance-based clustering and should be reviewed.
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
