# 🎯 Customer Segmentation & Predictive Churn Modeling

## 📌 Project Overview
This project presents an end-to-end machine learning pipeline designed to segment an e-commerce customer base and predict churn risk within each distinct segment. By moving beyond aggregate modeling and building segment-specific Random Forest classifiers, this system uncovers hidden behavioral triggers and provides actionable, targeted business recommendations.

## 🗂️ Repository Structure & File Index

* **[`customer_segmentation.ipynb`](./customer_segmentation.ipynb)**: The core Jupyter Notebook containing the entire data pipeline, from synthetic data generation and feature scaling to model training and hyperparameter tuning.
* **[`ecommerce_segmentation_churn.csv`](./ecommerce_segmentation_churn.csv)**: The foundational dataset containing 8,000 synthesized customer records with continuous behavioral features and a binary churn target.
* **[`ecommerce_segmented_day1.csv`](./ecommerce_segmented_day1.csv) & [`ecommerce_segmented_day2.csv`](./ecommerce_segmented_day2.csv)**: Data checkpoints saving the outputs of the distance-based and density-based clustering algorithms to ensure computational efficiency across notebook executions.
* **[`segment_profiles.md`](./segment_profiles.md)**: A statistical breakdown and narrative profiling of the 4 distinct customer personas discovered during clustering.
* **[`model_evaluation_results.csv`](./model_evaluation_results.csv)**: Baseline evaluation metrics (Accuracy, Precision, Recall, F1-Score, ROC-AUC) for the initial Random Forest models.
* **[`tuned_model_evaluation.csv`](./tuned_model_evaluation.csv)**: Post-GridSearch evaluation metrics demonstrating the resolution of class imbalance issues.
* **[`business_recommendations.pdf`](./business_recommendations.pdf)**: Executive summary detailing the strategic retention actions required for each customer segment based on model insights.

## 🔬 Methodology & Technical Execution

### Phase 1: Unsupervised Learning & Segmentation
To identify hidden customer profiles, the continuous behavioral features were scaled using `StandardScaler` and subjected to multiple clustering algorithms:
1. **K-Means Clustering:** Utilized the Elbow Method to identify an optimal `K=4`. Achieved a strong Silhouette Score of ~0.55.
2. **Hierarchical (Agglomerative) Clustering:** Validated the K-Means structure via Ward's method and dendrogram visualization, yielding an identical Silhouette Score.
3. **DBSCAN (Density-Based):** Initial parameter tests resulted in a single cluster due to an overly permissive search radius. Through iterative tuning and K-Distance graph analysis, parameters were optimized (shrinking `eps` to 0.4 and increasing `min_samples` to 15). This successfully decoupled the data and effectively isolated boundary noise/outliers, achieving a Silhouette Score of ~0.63.

### Phase 2: Supervised Learning & Prediction
Rather than training a monolithic model, the dataset was split into four segments. A separate **Random Forest Classifier** was trained on each segment to predict the `Churn_Target`.

#### Baseline Model Performance Metrics
The initial models revealed a classic "Accuracy Paradox" due to severe class imbalance in highly loyal segments.

| Segment (Cluster ID) | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Passive Veterans (0)** | 81.62% | 0.0000 | 0.0000 | 0.0000 | 0.4677 |
| **Young Trend-Chasers (1)** | 56.86% | 0.3871 | 0.1509 | 0.2172 | 0.4820 |
| **Budget/At-Risk Users (2)** | 60.21% | 0.6253 | 0.8287 | 0.7128 | 0.5559 |
| **Premium Loyalists (3)** | 91.25% | 0.0000 | 0.0000 | 0.0000 | 0.4407 |

* **Analysis:** Segments 0 and 3 achieved massive accuracy (81%+ and 91%+) by simply predicting the majority class ("No Churn"), completely ignoring the minority churners (F1-Scores of 0.0). Segment 2 showed excellent Recall (82.8%) as the algorithm easily identified the high volume of dissatisfied users.
* **Hyperparameter Tuning:** To penalize the models for ignoring the minority class in Segments 0 and 3, `GridSearchCV` was deployed. Models were optimized targeting the `F1-score` metric, tuning `max_depth`, `min_samples_leaf`, and enforcing `class_weight='balanced'` to establish proper decision boundaries.

## 📊 Key Business Insights
By isolating predictive models by persona, the pipeline revealed that churn triggers vary drastically depending on the user's cluster:
* **The Budget/At-Risk Users:** High churn driven by operational friction (support tickets/delays). Model successfully achieved strong Recall, allowing for proactive, automated discount retention strategies.
* **The Young Trend-Chasers:** Erratic, high-spend behavior. Retention requires gamification and early access to features rather than standard financial discounts.

## 🛠️ Technologies Used
* **Data Manipulation:** `pandas`, `numpy`
* **Machine Learning:** `scikit-learn` (KMeans, DBSCAN, AgglomerativeClustering, RandomForestClassifier, GridSearchCV)
* **Visualization:** `matplotlib`, `seaborn`