<p align="center">
  <img src="assets/readme/hero.svg" alt="Shopper Spectrum — RFM Segmentation &amp; Product Recommendations" width="100%" />
</p>

<p align="center">
  <strong>E-commerce customer segmentation using RFM analysis + K-Means clustering and item-based collaborative filtering via cosine similarity.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter Notebook" />
  <img src="https://img.shields.io/github/last-commit/aswinkj2006/Shopper-Spectrum" alt="Last Commit" />
</p>

---

## Overview

**Shopper Spectrum** analyzes retail transaction data (`InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`) inside `Shopper Spectrum Project.ipynb`. It performs exploratory data analysis, engineers **Recency, Frequency, and Monetary (RFM)** features, segments customers with **K-Means** (validated via silhouette score), and computes item-to-item product recommendations using **cosine similarity**.

## Features

- **Retail EDA**: Analyzes transaction volume by country, top-selling products, monthly sales trends, and monetary distribution per customer.
- **RFM Customer Segmentation**: Standardizes RFM metrics with `StandardScaler` and clusters customers using `KMeans` and `silhouette_score`.
- **Product Recommendations**: Builds a cosine-similarity matrix (`sklearn.metrics.pairwise.cosine_similarity`) to suggest related products.

## Tech Stack

| Layer | Technology |
|---|---|
| Data & ML | `pandas`, `numpy`, `scikit-learn`, `scipy`, `joblib` |
| Visualization | `matplotlib`, `seaborn`, `plotly` |
| Environment | Jupyter Notebook |

## Getting Started

```bash
git clone https://github.com/aswinkj2006/Shopper-Spectrum.git
cd Shopper-Spectrum
pip install pandas numpy matplotlib seaborn plotly scikit-learn scipy joblib jupyter
jupyter notebook "Shopper Spectrum Project.ipynb"
```

<!-- TODO: add dataset download link or instructions for online_retail.csv -->

## Project Structure

```text
├── assets/readme/                   # README hero SVG
└── Shopper Spectrum Project.ipynb   # Full EDA, RFM K-Means & recommendation notebook
```

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Aswin K J** — [@aswinkj2006](https://github.com/aswinkj2006)
