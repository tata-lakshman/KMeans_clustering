# K-Means Clustering on Mall Customers Dataset

## 📌 Project Overview

This project demonstrates the implementation of the **K-Means Clustering algorithm** using the **Mall Customers Dataset**.

The main objective of this project is to group customers into different clusters based on their:

* Age
* Spending Score (1-100)

The project includes data exploration, visualization, the Elbow Method for analyzing the number of clusters, and K-Means clustering with **3 and 4 clusters**.

---

## 📊 Dataset

The dataset used in this project is:

`Mall_Customers.csv`

The dataset contains the following columns:

| Feature                | Description                                           |
| ---------------------- | ----------------------------------------------------- |
| CustomerID             | Unique identification number for each customer        |
| Gender                 | Gender of the customer                                |
| Age                    | Age of the customer                                   |
| Annual Income (k$)     | Annual income of the customer in thousands of dollars |
| Spending Score (1-100) | Score representing customer spending behavior         |

For clustering, the following two features were selected:

```python
['Age', 'Spending Score (1-100)']
```

---

## 🛠️ Technologies and Libraries Used

This project uses:

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Plotly
* Scikit-learn

### Libraries Imported

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import plotly as py
import plotly.graph_objs as go

from sklearn.cluster import KMeans
```

---

## 🔍 Exploratory Data Analysis

Before applying the clustering algorithm, the dataset was analyzed using:

* Column names
* Dataset shape
* Data types
* Statistical summary using `describe()`
* Dataset information using `info()`
* Missing value check using `isnull().sum()`

Example:

```python
df_cust.columns
df_cust.shape
df_cust.dtypes
df_cust.describe()
df_cust.info()
df_cust.isnull().sum()
```

---

## 📈 Data Visualization

A scatter plot was created to visualize the relationship between **Age** and **Spending Score**.

```python
plt.subplots(figsize=(13,6))

plt.scatter(
    df_cust['Age'],
    df_cust['Spending Score (1-100)'],
    s=50
)

plt.xlabel('Age')
plt.ylabel('Spending Score')
plt.title('Scatter Plot')

plt.show()
```

This visualization helps us understand the distribution of customers before applying clustering.

---

## 🎯 Feature Selection

The following features were selected for clustering:

```python
sel_col = ['Age', 'Spending Score (1-100)']
```

The selected data was converted into a 2D array:

```python
elbow = df_cust[
    ['Age', 'Spending Score (1-100)']
].iloc[:, :].values
```

---

## 📉 Elbow Method

The **Elbow Method** was used to calculate the inertia for different numbers of clusters.

The algorithm was tested with cluster values from **1 to 10**.

```python
inertia = []

for n in range(1, 11):
    
    algo = KMeans(
        n_clusters=n,
        init='k-means++',
        n_init=11,
        max_iter=300,
        tol=.00001,
        random_state=42,
        algorithm='lloyd'
    )
    
    algo.fit(elbow)
    
    inertia.append(algo.inertia_)
```

The inertia values were then visualized using an Elbow Chart.

```python
plt.subplots(figsize=(13,6))

plt.plot(
    np.arange(1,11),
    inertia[:10],
    marker='o'
)

plt.xlabel('Number of Clusters')
plt.ylabel('Cost')
plt.title('Elbow Chart for Optimal Number of Clusters')

plt.show()
```

---

## 🤖 K-Means Clustering with K = 3

First, the K-Means algorithm was applied with **3 clusters**.

```python
algo_3 = KMeans(
    n_clusters=3,
    init='k-means++',
    n_init=3,
    max_iter=300,
    tol=.00001,
    random_state=42,
    algorithm='lloyd'
)

algo_3.fit(elbow)
```

The cluster labels and centroids were obtained using:

```python
labels1 = algo_3.labels_

centroids1 = algo_3.cluster_centers_
```

The clusters and centroids were visualized using a scatter plot.

```python
plt.scatter(
    elbow[:,0],
    elbow[:,1],
    c=labels1,
    cmap='Set3'
)

plt.scatter(
    centroids1[:,0],
    centroids1[:,1],
    marker='o',
    s=300,
    c='red'
)

plt.xlabel('Age')
plt.ylabel('Spending Score')
plt.title('Clusters')

plt.show()
```

---

## 🤖 K-Means Clustering with K = 4

The K-Means algorithm was also applied with **4 clusters**.

```python
algo_4 = KMeans(
    n_clusters=4,
    init='k-means++',
    n_init=4,
    max_iter=300,
    tol=.00001,
    random_state=42,
    algorithm='lloyd'
)

algo_4.fit(elbow)
```

The cluster labels and centroids were extracted.

```python
labels2 = algo_4.labels_

centroids2 = algo_4.cluster_centers_
```

The resulting clusters were visualized.

```python
plt.scatter(
    elbow[:,0],
    elbow[:,1],
    c=labels2,
    cmap='Set2'
)

plt.scatter(
    centroids2[:,0],
    centroids2[:,1],
    marker='X',
    s=300,
    c='red'
)

plt.xlabel('Age')
plt.ylabel('Spending Score')
plt.title('Clusters')

plt.show()
```

---

## 📄 Adding Cluster Labels to the Dataset

After performing K-Means clustering with **4 clusters**, the cluster labels were converted into a DataFrame.

```python
df_labes_4 = pd.DataFrame(
    labels2,
    columns=['Cluster']
)
```

The cluster information was then combined with the original dataset.

```python
final_data = pd.concat(
    [df_cust, df_labes_4],
    axis=1
)
```

The final dataset contains an additional column:

| Cluster |
| ------- |
| 0       |
| 1       |
| 2       |
| 3       |

Each customer is assigned to one of the four clusters based on their **Age** and **Spending Score**.

---

## 📁 Project Structure

```text
KMeans-Clustering/
│
├── KMeans_Clustering.ipynb
├── Mall_Customers.csv
└── README.md
```

---

## ▶️ How to Run the Project

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project Folder

```bash
cd KMeans-Clustering
```

### 3. Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn plotly scikit-learn
```

### 4. Open Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Notebook

Open:

```text
KMeans_Clustering.ipynb
```

Run all the cells to perform the analysis and clustering.

---

## 🧠 Key Learnings

Through this project, I learned:

* How to load and analyze a dataset using Pandas
* How to perform basic Exploratory Data Analysis
* How to check dataset information and missing values
* How to select features for clustering
* How to visualize data using scatter plots
* How the K-Means Clustering algorithm works
* How to use the Elbow Method
* How to calculate inertia
* How to create clusters using different values of K
* How to obtain cluster labels
* How to obtain cluster centroids
* How to visualize clusters and centroids
* How to add cluster labels to the original dataset

---

## 🚀 Future Improvements

Possible improvements for this project include:

* Using additional features for clustering
* Comparing different clustering algorithms
* Analyzing the characteristics of each cluster
* Adding more visualizations
* Creating a Streamlit web application for customer segmentation

---

## 👨‍💻 Author

**Tata Lakshman Kumar**

Aspiring AI/ML Engineer
