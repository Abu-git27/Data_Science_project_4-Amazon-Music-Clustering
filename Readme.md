# 🎵 Amazon Music Clustering Dashboard

This project groups similar Amazon Music songs based on their audio features using **K-Means clustering**. It provides interactive visualizations and metrics to analyze clusters of songs based on musical characteristics.

---

## **Project Overview**

- **Objective:** Cluster songs into groups based on their audio features (danceability, energy, acousticness, etc.).
- **Tech Stack:** Python, Streamlit, Pandas, Scikit-learn, Matplotlib, Seaborn, Pickle
- **Features:**
  - PCA-based dimensionality reduction
  - K-Means clustering for song grouping
  - Cluster-wise feature analysis
  - Silhouette Score & Davies-Bouldin Index for evaluation
  - Interactive dashboard with visualizations
  - Export clustered dataset to CSV

---

## **Dataset**

- **Source:** `single_genre_artists.csv`
- **Columns used for clustering:**
  - `danceability`, `energy`, `loudness`, `speechiness`
  - `acousticness`, `instrumentalness`, `liveness`, `valence`
  - `tempo`, `duration_ms`

---

## **Project Structure**

Amazon Music Clustering/
│
├── AmazonMusic_Clustered.csv      # Final exported dataset with clusters
├── app.py                         # Streamlit dashboard script
├── cleaned_data.pkl                # Pickle file with preprocessed data
├── clean_data.ipynb                # Jupyter notebook for preprocessing & analysis
├── Readme.md                       # Project documentation
├── requirements.txt                # Python dependencies
└── single_genre_artists.csv        # Raw dataset

---

## **Installation**

1. Clone the repository:

```bash
git clone <repository_url>
cd Amazon-Music-Clustering


2. Create a virtual environment (recommended):

python -m venv venv


3. Activate the environment:
Windows:

venv\Scripts\activate


Linux/Mac:

source venv/bin/activate


4. Install dependencies:

python -m pip install -r requirements.txt

---

## **Usage**

1. Ensure cleaned_data.pkl and app.py are in the same folder.


2. Run the Streamlit app:

streamlit run app.py


3. Explore the dashboard in your browser:

Overview: Dataset summary and cluster distribution

Metrics: Silhouette Score, Davies-Bouldin Index, cluster feature means

Visualization: PCA scatter plot, heatmap, and key feature comparison

Insights & Export: Top songs per cluster and download CSV

---

## **Clustering Process**

Data Cleaning: Remove unnecessary columns like song ID, artist ID, and release date.

Feature Selection: Use only audio features for clustering.

Scaling: StandardScaler to normalize features.

Dimensionality Reduction: PCA to reduce feature space while retaining 95% variance.

Clustering: K-Means with optimal number of clusters determined via elbow method.

Evaluation: Silhouette Score and Davies-Bouldin Index to measure cluster quality.

---

## **Cluster Interpretation (Example)**

Cluster 0: High danceability & energy → Party tracks

Cluster 1: Low energy & high acousticness → Chill acoustic tracks

Cluster 2: Medium energy & valence → Balanced mood tracks

Cluster 3: Instrumental-heavy → Relaxed/Focus tracks

---

## **Files in the Project**

app.py → Streamlit dashboard application

cleaned_data.pkl → Preprocessed dataset with clusters and PCA

AmazonMusic_Clustered.csv → Exported CSV with cluster labels

requirements.txt → Python dependencies

---

## **Visualizations**

PCA scatter plot of clusters

Heatmap of cluster feature means

Key audio feature comparison by cluster

---

## **Author**

Abu Shakeer – Data Science Enthusiast

## **License**

Open-source and free to use for educational purposes.