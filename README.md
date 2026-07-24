# Mall Customer Segmentation Using K-Means Clustering

## Project Overview

This project presents an end-to-end unsupervised machine learning solution for customer segmentation using the K-Means Clustering algorithm. The objective is to group mall customers into meaningful segments based on demographic attributes and spending behavior. The project includes data preprocessing, feature scaling, optimal cluster selection using the Elbow Method, cluster generation, and visualization using Principal Component Analysis (PCA).

---

## Dataset

The project uses the **Mall Customers** dataset.

### Features

* Customer ID
* Gender
* Age
* Annual Income (k$)
* Spending Score (1–100)

**Note:** The `Customer ID` column is used only as an identifier and is excluded from the clustering process.

---

## Objectives

* Explore and understand the dataset.
* Perform data preprocessing and feature encoding.
* Select relevant features for clustering.
* Scale the features to improve clustering performance.
* Determine the optimal number of clusters using the Elbow Method.
* Build a K-Means clustering model.
* Assign customers to clusters.
* Visualize customer segments.
* Apply PCA for two-dimensional visualization.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## Project Structure

```text
mall-customer-segmentation-using-kmeans/
│
├── data/
│   └── Mall_Customers.csv
│
├── notebooks/
│   └── kmeans_customer_segmentation.ipynb
│
├── requirements.txt
└── README.md
```

---

## Workflow

1. Import the required libraries.
2. Load the dataset.
3. Explore and analyze the dataset.
4. Check for missing values.
5. Encode categorical features.
6. Select relevant features.
7. Scale the data using StandardScaler or MinMaxScaler.
8. Calculate the Within-Cluster Sum of Squares (WCSS) for multiple values of K.
9. Plot the Elbow Method to determine the optimal number of clusters.
10. Initialize and train the K-Means clustering model.
11. Assign cluster labels to each customer.
12. Visualize customer segments.
13. Apply PCA for dimensionality reduction.
14. Visualize clusters in two-dimensional space.

---

## K-Means Clustering

K-Means is an unsupervised machine learning algorithm that partitions data into K distinct clusters by minimizing the Within-Cluster Sum of Squares (WCSS). The algorithm iteratively assigns data points to the nearest cluster centroid and updates the centroids until convergence. It is widely used for customer segmentation, market analysis, recommendation systems, and pattern discovery.

---

## Results

The Elbow Method was used to identify the optimal number of clusters by evaluating the WCSS across different values of K. The final K-Means model successfully grouped customers into distinct segments based on gender, age, annual income, and spending score.

Principal Component Analysis (PCA) was applied after clustering to reduce the four-dimensional feature space into two principal components for visualization. This provided a clear representation of the customer segments while preserving most of the information contained in the original data.

---

## How to Run

Clone the repository:

```bash
git clone https://github.com/AgiAnn25/Mall-Customer-Segmentation-Using-kmeans-Clustering.git
```

Navigate to the project directory:

```bash
cd mall-customer-segmentation-using-kmeans
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook notebooks/K_Means_Clustering.ipynb
```

Run all notebook cells to reproduce the results.

---

## Conclusion

This project demonstrates the practical application of K-Means Clustering for customer segmentation using an unsupervised machine learning approach. Through data preprocessing, feature scaling, optimal cluster selection using the Elbow Method, and cluster visualization, the project effectively identifies groups of customers with similar characteristics.

The use of Principal Component Analysis (PCA) improves the interpretability of the clustering results by reducing the feature space for visualization while retaining most of the underlying information. Customer segmentation obtained from this analysis can support targeted marketing, customer relationship management, personalized recommendations, and strategic business decision-making.

This project provides a complete end-to-end workflow for implementing K-Means Clustering and serves as a strong foundation for learning unsupervised machine learning techniques and their real-world applications.
