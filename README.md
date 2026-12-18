<<<<<<< HEAD
# Distance vs. Density Clustering Lab (K-Means vs. DBSCAN)

An interactive mini-project web application (Python Flask backend + static web frontend) built on the comparative study:
> **Ashutosh Kumar Shukla**, *"Comparing K-Means and DBSCAN Clustering Algorithms on Synthetic Data: A Comparative Analysis of Distance vs. Density Approaches, Parameter Sensitivity, and Validation Metrics,"* Dept. of Computer Science, Karnavati University, Gandhinagar, India (`ku2507u0479@karnavatiuniversity.edu.in`).

## Core Capabilities (Aligned with the Paper)
- **Side-by-Side Comparison**: Live execution of **Algorithm 1: K-Means (Lloyd's Algorithm with k-means++ seeding & restarts)** alongside **Algorithm 2: DBSCAN (`RangeQuery`, Core / Border / Noise `-1`)**.
- **Four Standardized Synthetic Topologies** (zero mean, unit variance):
  1. **Isotropic Gaussian Blobs** (convex spherical clusters)
  2. **Interleaved Crescent Moons** (non-convex manifolds)
  3. **Concentric Circles** (topological enclosure)
  4. **Noisy Multi-Density Clusters** (varying spatial densities + background noise `-1`)
- **Parameter Sensitivity & Tuning**:
  - **Elbow Method (WCSS vs. *k*)** and **Silhouette Optimization** for K-Means
  - **Descending k-Distance Graph (*k = MinPts − 1*)** with automatic knee detection for DBSCAN
- **Quantitative Validation Metrics (Equations 5–8)**:
  - **Internal** (noise `-1` excluded): Silhouette Score (*S*), Davies-Bouldin Index (*DB*)
  - **External** (noise `-1` retained): Adjusted Rand Index (*ARI*), Normalized Mutual Information (*NMI*)
- **Benchmarks & Theory Reference**: Table I(a), Table I(b), Table II (Qualitative Comparison), Equations (1)–(8), Pseudocode for Algorithms 1 & 2, Extended Analysis, 6 Future Work Vectors, and References `[1–14]`.

## Three New Interactive Features
1. **Custom Canvas Draw & CSV Sandbox (`NEW 1`)**: Paint custom clusters or background outliers directly on the scatter canvas, erase points, upload a 2D CSV (`x, y[, label]`), or export labeled CSV / JSON experiment reports.
2. **Step-by-Step Lloyd's & Density-Expansion Animator (`NEW 2`)**: Play, pause, and step through K-Means centroid trajectories & Voronoi regions alongside DBSCAN's core-point expansion and live hoverable $\varepsilon$-neighborhood radius inspector.
3. **2D Parameter Sensitivity Heatmap & Auto-Tuner (`NEW 3`)**: Explore an interactive `(ε × MinPts)` heatmap colored by Silhouette, ARI, NMI, or Cluster Count, click any cell to apply parameters, or click **Auto-Tune** for one-click optimal parameter selection.

---

## Running Locally (Python Flask)
1. Install dependencies (Flask is already included if using Python 3.14 setup; otherwise install from `requirements.txt`):
   ```bash
   pip install -r requirements.txt
   ```
2. Start the local web application (or double-click `start_local.bat` on Windows):
   ```bash
   python app.py
   ```
3. Open **http://127.0.0.1:5000** — the top bar will display **`Engine: Python (Flask)`**.

## Running on the Web (2 Deployment Options)
1. **GitHub Pages (Free Static Web)**:
   - Push this repository to GitHub; `.github/workflows/pages.yml` automatically deploys it to GitHub Pages (enable *Settings → Pages → Source: GitHub Actions*). The built-in Browser JS engine powers the full interactive studio with zero server required.
2. **Python Cloud Web Hosting (Render / Railway / Gunicorn)**:
   - Includes `requirements.txt`, `Procfile`, and `render.yaml` (`gunicorn app:app --bind 0.0.0.0:$PORT`) so the Python Flask backend runs live on the web.

## Uploading to GitHub
Double-click **`upload_to_github.bat`** (or run `./upload_to_github.ps1` in PowerShell):
- If Git is installed, it initializes the repo, commits all files, links your GitHub repository URL, and pushes to `main`.
- If Git is not installed on Windows, it offers one-click `winget` installation or creates `clustering-lab-github.zip` for direct upload on GitHub.com.

## Verification Tests
- **Python test suite**:
  ```bash
  python tests/test_python_engine.py
  ```
- **JavaScript test suite**:
  ```bash
  node tests/verify_algorithms.mjs
  ```
=======
# SIH_Project
comparing DBSCAN and K-Mean 
>>>>>>> 15681b62529e254819503bfed9b57140e4ee7222
