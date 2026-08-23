# Getting Started

## Installation

```bash
pip install -r requirements.txt
```

Key dependencies: pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Plotly.

## Running the project

```bash
jupyter notebook Clustering_Algorithm.ipynb
```

The notebook expects `data/Mall_Customers.csv` and walks through EDA, 2D/3D cluster visualizations, elbow-method cluster selection, and the final 5-segment model.

## How CI validates the project

[`.github/workflows/ci.yml`](../.github/workflows/ci.yml) runs on every push: it validates that `Clustering_Algorithm.ipynb` is structurally well-formed (via `nbformat`) and installs the full dependency set from `requirements.txt`. It does not re-execute the clustering or verify the resulting segment assignments.
