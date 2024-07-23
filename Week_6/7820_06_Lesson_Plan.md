### **Course 1: Introduction to Machine Learning**

#### **Week 6: Unsupervised Learning - Principal Component Analysis (PCA) and K-means Clustering**

---

**Objective:**
Students will learn the fundamental concepts of unsupervised learning, focusing on Principal Component Analysis (PCA) for dimensionality reduction and K-means clustering for data segmentation.

---

**Schedule:**
Here is the adjusted schedule with the Wrap-Up and Q&A session reduced to 5 minutes and the group project extended by 10 minutes:

| Time         | Section                                                  | Details                                                                                           |
|--------------|----------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| 0:00 - 0:05  | **Introduction to Unsupervised Learning**                | Overview and importance of unsupervised learning in AI                                            |
| 0:05 - 0:10  | **What is Data?**                                        | Explanation of data, data points, and features using the employee salary example                  |
| 0:10 - 0:20  | **Definition and Importance of Unsupervised Learning**   | Detailed explanation of unsupervised learning and its significance in AI                          |
| 0:20 - 0:30  | **Key Concepts of Unsupervised Learning**                | Clustering, dimensionality reduction, and association with examples                               |
| 0:30 - 0:40  | **Applications of Unsupervised Learning**                | Discussion on customer segmentation, anomaly detection, recommendation systems, and more          |
| 0:40 - 0:50  | **Challenges of Unsupervised Learning**                  | Discussion on challenges like lack of ground truth, complexity, and interpretability              |
| 0:50 - 1:00  | **Common Algorithms in Unsupervised Learning**           | Overview of K-means, hierarchical clustering, PCA, t-SNE, and Apriori algorithm                   |
| 1:00 - 1:10  | **Introduction to Clustering**                           | Explanation and applications of clustering                                                        |
| 1:10 - 1:25  | **K-Means Clustering**                                   | Detailed explanation and steps of the K-means algorithm                                           |
| 1:25 - 1:30  | **K-Means Clustering Demonstration**                     | Practical demonstration and evaluation of K-means clustering using Python                         |
| 1:30 - 1:45  | **Introduction to DBSCAN**                               | Explanation and key concepts of DBSCAN                                                            |
| 1:45 - 1:55  | **DBSCAN Demonstration and Parameter Selection**         | Practical demonstration of DBSCAN clustering and tips for choosing parameters                     |
| 1:55 - 2:25  | **Group Project**                                        | Students will provide a short presentation of the group projects                   |
| 2:25 - 2:30  | **Wrap-Up and Q&A**                                      | Key takeaways, conclusion, and Q&A session                                                        |

---

### Unsupervised Learning

### What is data?
- Data is simply information.
- Any table containing information represents data.
- Typically, each row in a table is a data point.
- For instance, in a dataset of employees:
  - Each row corresponds to a different employee.
  - Each employee is described by various features.

### What do features mean in a data set?
- Features are the columns of the table.
- In our employee salary example, features might include position, experience, skill, country, city, and salary.
 
### What do labels in our data set mean?
- Labels in our dataset refer to the target variable or the outcome we want to predict or analyze.
- In our employee salary example, the label is "salary."
- The label "salary" represents the value we aim to predict based on the other features (position, experience, skill, country, and city).

### Other common names for labels are:
- Target variable
- Dependent variable
- Output variable
- Response variable
- Outcome variable
- Class (in classification tasks)
- Y variable (in mathematical or statistical contexts)

### Other common names for features are:
- Attributes
- Predictors
- Independent variables
- Input variables
- Covariates
- X variables (in mathematical or statistical contexts)
- Explanatory variables


**Definition:**
- Unsupervised learning is a type of machine learning where the algorithm is trained on unlabeled data. Unlike supervised learning, where the model learns from input-output pairs (labeled data), unsupervised learning algorithms identify patterns and structures within the data without any predefined labels.

- Unsupervised learning, in the field of machine learning, refers to learning without a ground truth such as labels to correct the error your model makes when guessing. 

- An algorithm can learn in an unsupervised fashion, for example, by making a guess about the distribution of the data based on a sample, and then checking its guess against the actual distribution.

- Unlike supervised learning, with unsupervised learning, we are working without a labeled dataset. 
Given the scarcity of labeled data in the world, the corollary that supervised learning cannot be applied to most data, and the fact that models learn best when trained on more data – the potential for unsupervised learning on datasets without labels is enormous. 
- The future of AI in large part depends on getting better at unsupervised learning.
The future of AI largely depends on advancements in unsupervised learning for several key reasons:

- **Scalability:** Unsupervised learning can handle vast amounts of unlabeled data, which is more readily available than labeled data. As the volume of data grows, the ability to learn from it without the need for manual labeling becomes increasingly important.

- **Discovery of Hidden Patterns:** Unsupervised learning can uncover hidden patterns and structures in data that might not be apparent with supervised learning. This capability is crucial for advancing AI in fields like natural language processing, image recognition, and anomaly detection.

- **Reduction of Labeling Costs:** Labeling data is time-consuming and expensive. Unsupervised learning eliminates the need for labeled datasets, reducing costs and accelerating the development of AI models.

- **Improved Generalization:** Models trained with unsupervised learning can generalize better to new, unseen data. This improved generalization is vital for developing AI systems that perform well in real-world, unpredictable environments.

- **Foundation for Semi-Supervised and Self-Supervised Learning:** Advances in unsupervised learning pave the way for semi-supervised and self-supervised learning techniques, which combine small amounts of labeled data with large amounts of unlabeled data to improve model performance.

- **Enhanced Understanding of Data:** Unsupervised learning helps in better understanding the underlying structure and distribution of data, leading to more robust and interpretable AI models.

- **Adaptability:** Unsupervised learning enables AI systems to adapt to new and evolving data without requiring constant re-labeling and retraining, making them more flexible and autonomous.

- **Innovation in AI Applications:** New and innovative AI applications can emerge from the ability to analyze and learn from unlabeled data, driving progress in various domains such as healthcare, finance, and autonomous systems.


**Key Concepts:**

1. **Clustering:**
   - The task of grouping a set of objects in such a way that objects in the same group (cluster) are more similar to each other than to those in other groups.
   - Common algorithms: K-means, Hierarchical Clustering, DBSCAN.

2. **Dimensionality Reduction:**
   - The process of reducing the number of random variables under consideration by obtaining a set of principal variables.
   - Common algorithms: Principal Component Analysis (PCA), t-Distributed Stochastic Neighbor Embedding (t-SNE).

3. **Association:**
   - The task of finding interesting relationships or associations among a large set of data items.
   - Common algorithms: Apriori, Eclat.

**Applications:**

1. **Customer Segmentation:**
   - Grouping customers based on purchasing behavior to tailor marketing strategies.
   - Example: Retailers segmenting customers into different categories such as frequent buyers, occasional buyers, and one-time buyers.

2. **Anomaly Detection:**
   - Identifying unusual data points that do not conform to expected patterns.
   - Example: Detecting fraudulent transactions in financial services.

3. **Recommendation Systems:**
   - Suggesting products or services to users based on patterns of behavior.
   - Example: Movie recommendation systems like those used by Netflix.

4. **Image and Video Analysis:**
   - Finding patterns and structures in image and video data without labeled training data.
   - Example: Grouping similar images together in photo organization applications.

5. **Genomics:**
   - Analyzing genetic data to find patterns that can help in understanding diseases and developing treatments.
   - Example: Clustering gene expression data to identify different types of cancer.

**Challenges:**

1. **No Ground Truth:**
   - Since there are no labels, it is difficult to evaluate the performance of unsupervised learning models.

2. **Complexity:**
   - Discovering meaningful patterns without any guidance can be computationally intensive and complex.

3. **Interpretability:**
   - The patterns discovered by unsupervised learning algorithms can be difficult to interpret and explain.

**Common Algorithms:**

1. **K-Means Clustering:**
   - Partitions the data into K distinct clusters based on distance to the cluster centroids.

2. **Hierarchical Clustering:**
   - Builds a tree of clusters (dendrogram) by either merging small clusters into larger ones (agglomerative) or dividing larger clusters into smaller ones (divisive).

3. **Principal Component Analysis (PCA):**
   - Reduces the dimensionality of the data while retaining most of the variation in the dataset.

4. **t-Distributed Stochastic Neighbor Embedding (t-SNE):**
   - Reduces high-dimensional data to two or three dimensions for visualization, preserving the structure at multiple scales.

5. **Apriori Algorithm:**
   - Finds association rules in a dataset by identifying the frequent item sets and then determining the rules that relate the itemsets.


### Introduction to Clustering
- Clustering is one of the most common exploratory data analysis technique used to get an intuition about the structure of the data. 
- It can be defined as the task of identifying subgroups in the data such that data points in the same subgroup (cluster) are very similar while data points in different clusters are very different.

**Clustering is used for:**
- **Market segmentation**; where we try to find customers that are like each other whether in terms of behaviors or attributes, 
- **Image segmentation/compression** ; where we try to group similar regions together, 
- **Document clustering** based on topics, etc.

- **Dimensionality Reduction:** Clustering can also help in reducing the dimensionality of data by summarizing it into a set of representative clusters.
- **Anomaly Detection:** Clustering can be used to detect outliers or anomalies by identifying data points that do not fit well into any cluster.
- **Data Summarization:** Clustering can be used to summarize large datasets by grouping similar data points, making it easier to analyze and interpret.
- **Feature Engineering:** Clustering can aid in feature engineering by creating new features that represent cluster membership, which can be useful for other machine learning tasks.
- **Visualization:** Clustering can be useful for visualizing high-dimensional data by reducing it to a lower-dimensional space where clusters can be observed more easily.


### K-Means Clustering

- K-Means algorithm is an iterative algorithm that tries to partition the dataset into K pre-defined distinct non-overlapping subgroups (clusters) where each data point belongs to only one group. 

- It tries to make the intra-cluster data points as similar as possible while also keeping the clusters as different (far) as possible. 

- It assigns data points to a cluster such that the sum of the squared distance between the data points and the cluster’s centroid (arithmetic mean of all the data points that belong to that cluster) is at the minimum. 

- The less variation we have within clusters, the more homogeneous (similar) the data points are within the same cluster.

- The way K-means algorithm works is as follows:
1. Specify number of clusters K.

2. Initialize centroids by first shuffling the dataset and then randomly selecting K data points for the centroids without replacement.

3. Keep iterating until there is no change to the centroids. i.e assignment of data points to clusters isn’t changing.

4. Compute the sum of the squared distance between data points and all centroids.

5. Assign each data point to the closest cluster (centroid).

6. Compute the centroids for the clusters by taking the average of the all data points that belong to each cluster.


### Mathematics behind K-means
1. Consider 4 data points A,B,C and D.
2. Choose two centroids AB and CD, calculated as:

AB = Average of A, B
CD = Average of C,D
3. Calculate squared Euclidean distance between all data points to the centroids AB, CD.

 For example, distance between A(2,3) and AB (4,2) can be given by s = (2–4)² + (3–2)²
4. If we observe, the highlighted distance between (A, CD) is 4 and is less compared to (AB, A) which is 5. Since point A is close to the CD we can move A to CD cluster.
5. There are two clusters formed so far, let recompute the centroids i.e, B, ACD similar to step 2.
ACD = Average of A, C, D
B = B

6. As we know K-Means is iterative procedure now we have to calculate the distance of all points (A, B, C, D) to new centroids (B, ACD ) similar to step 3.

7. In the table we can see respective cluster values are minimum that A is too far from cluster B and near to cluster ACD. 

All data points are assigned to clusters (B, ACD ) based on their minimum distance. The iterative procedure ends here.

8. To conclude, we have started with two centroids and end up with two clusters, K=2.

The k – means algorithm is also known as Lloyd’s algorithm.
With the increasing iterations the number of data points assigned to the clusters are increasing

### K-means advantages

Relatively simple to implement.
Scales to large data sets.
Guarantees convergence.
Can warm-start the positions of centroids.
Easily adapts to new examples.
Generalizes to clusters of different shapes and sizes, such as elliptical clusters.

### K-means disadvantages
Choosing k manually - Use the “Loss vs. Clusters” plot to find the optimal (k).

Clustering outliers - Centroids can be dragged by outliers, or outliers might get their own cluster instead of being ignored. Consider removing or clipping outliers before clustering.

Scaling with number of dimensions - As the number of dimensions increases, a distance-based similarity measure converges to a constant value between any given examples.


### Demonstrate K-means clustering and cover evaluation of clusters

Use 7820_06_Unsupervised_Learning.ipynb to cover topic


What is DBSCAN
### DBSCAN (Density-Based Spatial Clustering of Applications with Noise)

**Definition:**
DBSCAN is a density-based clustering algorithm that groups data points into clusters based on their density. Unlike K-means, DBSCAN does not require the number of clusters to be specified beforehand and can identify clusters of arbitrary shapes as well as noise (outliers).

DBSCAN is a clustering method that is used in machine learning to separate clusters of high density from clusters of low density. Given that DBSCAN is a density-based clustering algorithm, it does a great job of seeking areas in the data that have a high density of observations, versus areas of the data that are not very dense with observations.

DBSCAN works as such:
- Divides the dataset into n dimensions
- For each point in the dataset, DBSCAN forms an n-dimensional shape around that data point, and then counts how many data points fall within that shape.
- DBSCAN counts this shape as a cluster. 
- DBSCAN iteratively expands the cluster, by going through each individual point within the cluster, and counting the number of other data points nearby. 

### Key Concepts:

1. **Core Points:**
   - A point is a core point if it has at least a minimum number of points (MinPts) within a given radius (ε, epsilon).

2. **Density Reachable:**
   - A point \( p \) is density reachable from point \( q \) if there is a path of core points between \( q \) and \( p \).

3. **Border Points:**
   - A border point has fewer than MinPts within ε, but is within the ε radius of a core point.

4. **Noise Points:**
   - Points that are neither core points nor border points are classified as noise or outliers.

### Steps of the DBSCAN Algorithm:

1. **Identify Core Points:**
   - For each point, count the number of points within a distance ε.
   - If the count is greater than or equal to MinPts, mark it as a core point.

2. **Form Clusters:**
   - For each core point, find all points that are density reachable from it and assign them to the same cluster.
   - Continue this process until all core points have been processed.

3. **Assign Border Points:**
   - Assign all border points to the nearest cluster.
   - Points that are not reachable from any core point are classified as noise.

### Advantages of DBSCAN:

- **No Need to Specify Number of Clusters:** Unlike K-means, DBSCAN does not require the number of clusters to be specified in advance.
- **Identifies Noise:** DBSCAN can identify and label noise points (outliers).
- **Arbitrary Shape Clusters:** DBSCAN can find clusters of arbitrary shapes, as it does not assume a spherical cluster structure.

### Disadvantages of DBSCAN:

- **Parameter Sensitivity:** The performance of DBSCAN depends heavily on the choice of ε and MinPts parameters.
- **Varying Densities:** DBSCAN might struggle with datasets that have clusters of varying densities.
- **High Dimensionality:** DBSCAN can be less effective in high-dimensional spaces, as density estimation becomes more challenging.

### Python Example:

Here is a Python example of using DBSCAN with a synthetic dataset:

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import make_blobs
from sklearn.cluster import DBSCAN
from sklearn.preprocessing import StandardScaler

# Generate synthetic dataset
X, y = make_blobs(n_samples=300, centers=4, cluster_std=0.60, random_state=0)

# Standardize features
X = StandardScaler().fit_transform(X)

# Apply DBSCAN
dbscan = DBSCAN(eps=0.3, min_samples=5)
y_dbscan = dbscan.fit_predict(X)

# Visualize the clusters
plt.scatter(X[y_dbscan == 0, 0], X[y_dbscan == 0, 1], s=50, c='red', label='Cluster 1')
plt.scatter(X[y_dbscan == 1, 0], X[y_dbscan == 1, 1], s=50, c='blue', label='Cluster 2')
plt.scatter(X[y_dbscan == 2, 0], X[y_dbscan == 2, 1], s=50, c='green', label='Cluster 3')
plt.scatter(X[y_dbscan == 3, 0], X[y_dbscan == 3, 1], s=50, c='cyan', label='Cluster 4')
plt.scatter(X[y_dbscan == -1, 0], X[y_dbscan == -1, 1], s=50, c='black', label='Noise')
plt.title('DBSCAN Clustering')
plt.xlabel('Feature 1')
plt.ylabel('Feature 2')
plt.legend()
plt.show()
```

### Explanation:

1. **Data Generation:** A synthetic dataset with 4 centers is generated using `make_blobs`.
2. **Standardization:** Features are standardized to ensure that the distance metric used by DBSCAN is meaningful.
3. **DBSCAN Application:** DBSCAN is applied with specified ε and MinPts parameters.
4. **Visualization:** The resulting clusters and noise points are visualized.

### Choosing Parameters:

1. **ε (Epsilon):** The maximum distance between two points to be considered neighbors.
2. **MinPts:** The minimum number of points required to form a dense region (including the core point).

**Tips for Choosing Parameters:**
- Use a k-distance graph to help determine a good value for ε. Plot the distances to the k-th nearest neighbor for all points and look for an "elbow" point.
- Choose MinPts based on domain knowledge, typically greater than the number of dimensions of the data.

DBSCAN is a powerful clustering algorithm, particularly useful for identifying clusters of varying shapes and sizes and detecting outliers in the data.

