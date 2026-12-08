# Clustering Analysis of the UCI Wholesale Customers Dataset

## Overview
This repository contains a reproducible unsupervised clustering analysis of the **UCI Wholesale Customers Dataset** ($n = 440$ wholesale distributor clients) implemented in Python using Google Colab. The project segments clients based on their annual spending across six product categories and compares three clustering approaches:

1. **Agglomerative Hierarchical Clustering** (Ward's method, Average, and Complete linkage)
2. **Nonhierarchical Clustering** (K-Means with 100 random initializations)
3. **Model-Based Clustering** (Gaussian Mixture Models selected via BIC)

The resulting customer segments are profiled using supplementary categorical variables (`Channel` and `Region`) to derive practical business recommendations.

---

## Dataset
* **Source:** [UCI Machine Learning Repository — Wholesale Customers Dataset](https://archive.ics.uci.edu/dataset/292/wholesale+customers)
* **Observations:** 440 clients, 8 variables, 0 missing values
* **Primary Clustering Variables (Annual Spending in Monetary Units):**
  * `Fresh`, `Milk`, `Grocery`, `Frozen`, `Detergents_Paper`, `Delicassen`
* **Supplementary Profiling Variables:**
  * `Channel`: Horeca (Hotel/Restaurant/Café) or Retail
  * `Region`: Lisbon, Oporto, or Other

---

## Key Findings
* **Preprocessing:** All six spending variables are heavily right-skewed with upper-tail outliers. Applying a $\ln(1 + x)$ transformation followed by z-score standardization (`StandardScaler`) stabilized variance and prevented high-magnitude categories (`Fresh`, `Grocery`) from dominating Euclidean distance calculations.
* **Optimal Cluster Count ($K = 3$):** All three methods converge on a **3-cluster solution**:
  * **Hierarchical (Ward's method, $k = 3$):** Produces compact, balanced segments ($n = 262, 125, 53$).
  * **K-Means ($K = 3$, `n_init = 100`):** Supported by the WCSS elbow (`1,553.34`) and silhouette score (`0.2592`), separating clients into *Lean Retail / Dry-Goods* ($n = 81$), *Core Horeca* ($n = 212$), and *High-Volume Broad-Line* ($n = 147$).
  * **GMM ($K = 3$, `full` covariance):** Achieves the lowest BIC (`6,268.32`) across $K = 1\dots 8$ and four covariance structures, capturing correlated retail spending dimensions and identifying 55 borderline accounts ($\max_k \gamma_{ik} < 0.80$).
* **Segment Drivers:** Purchasing clusters align strongly with `Channel` (Horeca vs. Retail) and product mix (`Grocery`/`Detergents_Paper`/`Milk` vs. `Fresh`/`Frozen`), while `Region` distributions remain largely uniform across clusters.

---

## How to Reproduce

### Option 1: Google Colab (Recommended)
1. Open the `.ipynb` notebook in [Google Colab](https://colab.research.google.com/).
2. Run Cell 1 and upload `Wholesale customers data.csv` when prompted.
3. Click **Runtime → Run all** to reproduce all tables, metrics, and figures (`random_state=42` is fixed throughout).

### Option 2: Local Python Environment
```bash
git clone https://github.com/[your-username]/[repo-name].git
cd [repo-name]
pip install numpy pandas matplotlib seaborn scikit-learn scipy jupyter
jupyter notebook
```

---

## Citation & References
* Cardoso, M. (2013). *Wholesale customers* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5030X
* Pedregosa, F., et al. (2011). Scikit-learn: Machine Learning in Python. *Journal of Machine Learning Research*, 12, 2825–2830.