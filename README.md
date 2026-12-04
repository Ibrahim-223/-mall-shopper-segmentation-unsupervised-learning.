# Mall Shopper Segmentation using Unsupervised Learning

## Project Overview

This project focuses on grouping mall customers based on their age, annual income, and spending behaviour using unsupervised machine learning algorithms.

The main goal is to help mall management understand customer groups and improve marketing strategies.

## Dataset

Dataset: [Mall Customer Segmentation Dataset – Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

The dataset contains 200 customer records with the following features:

- CustomerID
- Gender
- Age
- Annual Income
- Spending Score

## Algorithms Used

Three clustering algorithms were implemented:

1. **K-Means Clustering**
2. **Hierarchical Clustering**
3. **DBSCAN Clustering**

## Model Evaluation

The algorithms were compared using:

- Silhouette Score
- Davies-Bouldin Index
- Calinski-Harabasz Index

DBSCAN achieved the best overall internal evaluation results, while K-Means showed consistent results across five different random initializations.

## Shopper Personas

The K-Means clustering analysis identified five customer segments:

| Cluster | Customer Persona |
|---|---|
| 0 | Careful Spenders |
| 1 | Young Male Big Spenders |
| 2 | Mature Budget Shoppers |
| 3 | High-Income Low Spenders |
| 4 | Young Female Big Spenders |

## Project Files

- `MallShopperSegmentation_UnsupervisedLearning.ipynb` – Complete executed notebook.
- `mall_scaler.pkl` – Saved StandardScaler.
- `mall_segmentation_model.pkl` – Saved K-Means clustering model.
- `summary_report.md` – Project summary and business insights.
- `requirements.txt` – Required Python libraries.

## How to Run

**Step 1:** Clone the repository.

```bash
git clone https://github.com/YOUR-USERNAME/mall-shopper-segmentation-unsupervised-learning.git
```

**Step 2:** Open the project folder.

```bash
cd mall-shopper-segmentation-unsupervised-learning
```

**Step 3:** Install the required libraries.

```bash
pip install -r requirements.txt
```

**Step 4:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 5:** Open and run `MallShopperSegmentation_UnsupervisedLearning.ipynb`.

## Future Improvements

- Collect more customer purchase and behaviour data.
- Explore semi-supervised learning.
- Build a real-time customer persona prediction API.
- Provide personalized offers and recommendations.

## Conclusion

This project demonstrates how unsupervised machine learning can identify meaningful customer groups. These insights can help mall management understand shopping behaviour and make better business decisions.
