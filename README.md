# Supply Chain Inventory & Safety Stock Optimization

A Python-based inventory optimization and Monte Carlo simulation project analyzing **180,519 historical retail orders** across **118 SKUs** to reduce stockouts and working capital waste[cite: 14].

## Key Results
* **85.3% Cost Reduction ($1,180,458/year saved):** Lowered simulated annual inventory costs from $1,384,133 to $203,675.
* **98.3% Fewer Stockouts:** Cut average stockout frequency from 57.9 days/year down to 1.0 day/year.
* **Validated Across Margin Scenarios:** Maintained 76.2%–88.9% cost reductions across 15%–45% stockout penalty sensitivity tests.

## Repository Structure
* `notebooks/01_data_exploration.ipynb` — Data cleaning, timestamp lead-time engineering, and baseline metrics[cite: 14].
* `notebooks/02_abc_xyz_segmentation.ipynb` — Zero-inflated daily demand calendar construction and ABC-XYZ matrix[cite: 14].
* `notebooks/03_inventory_optimization.ipynb` — Stochastic Safety Stock, EOQ, and Reorder Point (ROP) modeling[cite: 14].
* `notebooks/04_monte_carlo_simulation.ipynb` — 200-run (73,000-day) warehouse simulation and sensitivity analysis.
* `images/` — Exported ABC-XYZ heatmap and cost comparison charts.

## Tools Used
`Python` • `Pandas` • `NumPy` • `SciPy` • `Matplotlib` • `Seaborn` • `Jupyter Notebook`[cite: 14]
