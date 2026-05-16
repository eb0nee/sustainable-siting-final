# sustainable-siting-final

### data_aggregation.ipynb

1. Open the notebook in Jupyter or VS Code.
2. Run the first cell to load libraries and set the working path.
3. Run the data loading cells to import raw source files from `data/`.
4. Run the cleaning and aggregation cells to create combined feature tables.
5. Save or export the aggregated output for use by the other notebooks.
6. If new source files are added, update the file paths and rerun the relevant loading cells.

---

### all_features_clustering.ipynb

1. Open the notebook after `data_aggregation.ipynb` has produced combined data.
2. Run the setup cells to import the aggregated dataset and clustering libraries.
3. Inspect the feature selection and scaling steps before continuing.
4. Run the clustering cells to fit the model to the full feature set.
5. Review the output clusters, summary statistics, and any visualizations.
6. Adjust the clustering parameters as needed, then rerun the affected cells.

---

### k_means.ipynb

1. Open the notebook and run the initial cells to load the same aggregated dataset.
2. Check the parameters for k-means, including the number of clusters and the random state.
3. Run the k-means training cells and view the cluster assignments.
4. Evaluate cluster quality and compare results across different k values.

### umap_dbscan.ipynb

1. Open the notebook once the aggregated data is ready.
2. Run the cells that load data and prepare it for dimensionality reduction.
3. Execute the UMAP projection cells to map data into lower dimensions.
4. Run DBSCAN on the projected data and inspect the resulting clusters.
