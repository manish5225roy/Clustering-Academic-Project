# Cereal Clustering — Academic Project

## Project Overview

This unsupervised machine learning project groups breakfast cereals based on similarities in five nutritional attributes. It compares K-Means, agglomerative hierarchical clustering and DBSCAN using internal clustering metrics and visualizes the groups with PCA.

## Problem Statement

Identify groups of cereals with similar nutritional characteristics without using predefined class labels. Analyze the resulting groups and compare the suitability of different clustering methods.

## Dataset

The project uses the supplied `cereal.csv` file containing **74 cereals and 7 columns**.

| Column | Description |
|---|---|
| Cereal Name | Name of the cereal |
| Manufacturer | Cereal manufacturer |
| Calories | Calorie value |
| Protein (g) | Protein content in grams |
| Fat | Fat content |
| Sugars | Sugar content |
| Vitamins and Minerals | Vitamin and mineral value |

Cereal Name and Manufacturer are retained for interpretation, not for model training. The remaining five columns are clustering features. The dataset has no target variable.

## Project Structure

```text
Cereal_Clustering/
├── cereal.csv
├── Cereal_Clustering_Academic_Project.ipynb
└── README.md
```

## Technologies Used

- Python
- NumPy and pandas
- Matplotlib and Seaborn
- scikit-learn
- SciPy
- Jupyter Notebook

## Methodology

1. Load and inspect the dataset.
2. Remove exact duplicate rows, if present.
3. Treat negative nutrient values as missing and impute with the feature median.
4. Standardize five numeric features using StandardScaler.
5. Explore feature distributions, correlations and standardized spreads.
6. Test K-Means for K = 2–8 using the elbow method and silhouette scores.
7. Test Ward agglomerative clustering for K = 2–8 and visualize a dendrogram.
8. Explore DBSCAN parameters using a minimum 80% coverage requirement.
9. Compare results using silhouette, Davies–Bouldin and Calinski–Harabasz metrics.
10. Visualize clusters using two-component PCA and interpret the final cluster profiles.

## Results

The following results were obtained by executing the notebook on the supplied dataset.

| Algorithm | Clusters | Assigned | Noise | Silhouette | Davies–Bouldin | Calinski–Harabasz |
|---|---:|---:|---:|---:|---:|---:|
| K-Means | 6 | 74/74 | 0 | 0.342 | 0.965 | 31.911 |
| Hierarchical | 8 | 74/74 | 0 | 0.313 | 0.975 | 25.106 |
| DBSCAN | 2 | 62/74 | 12 | 0.449 | 0.672 | 16.591 |

**Final segmentation:** K-Means, with 6 clusters and a silhouette score of 0.342. It is selected from the two full-coverage approaches using the higher silhouette score.

DBSCAN's internal metrics use only assigned samples, excluding noise, so its scores are not directly comparable to those of models that cluster every cereal. No classification accuracy is reported because there are no ground-truth labels. The final model shows modest separation, not proof of objectively correct categories.

The six K-Means groups include clusters distinguished by relatively high sugar, higher protein, the highest vitamin and mineral values, and lower calorie and sugar values within the dataset.

## Evaluation Metrics

- **Silhouette score:** Measures how similar each sample is to its own cluster compared with other clusters. Higher is better.
- **Davies–Bouldin index:** Measures within-cluster scatter relative to separation. Lower is better.
- **Calinski–Harabasz score:** Compares between-cluster and within-cluster dispersion. Higher is better.
- **Coverage:** Proportion of cereals assigned to a cluster rather than marked as noise.

## How to Run

1. Keep the supplied `cereal.csv` in the same directory as the notebook.
2. Install Python and the required packages:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn scipy notebook
   ```

3. Launch Jupyter Notebook from that directory:

   ```bash
   jupyter notebook
   ```

4. Open `Cereal_Clustering_Academic_Project.ipynb`.
5. Select **Run All** to reproduce the analysis and plots.

The notebook displays cluster assignments and all evaluation results. To optionally export assignments, uncomment the provided `results.to_csv(...)` line.

## Conclusion

The project demonstrates how unsupervised learning can identify similarities among cereals using nutritional attributes. The clusters are descriptive, rather than rankings or dietary recommendations.

## Limitations and Future Scope

- Small dataset and limited numeric attributes.
- Cluster quality depends on scaling, imputation and model parameters.
- No labels are available for external validation.
- Future work could analyze cluster stability, include more features, or compare alternative scaling techniques.
