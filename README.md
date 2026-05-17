# Customer Personality Analysis - Clustering

A simple Streamlit application for clustering customer data using KMeans, DBSCAN, and Agglomerative Clustering.

## Overview

- Loads the customer personality dataset from the project folder.
- Cleans and preprocesses numeric and categorical features.
- Reduces dimensions with PCA for visualization.
- Runs one of three clustering models.
- Displays cluster metrics, a 2D scatter plot, and cluster counts.
- Allows export of the labeled dataset as CSV.

## Run the app

1. Install required packages:
   ```bash
   pip install streamlit pandas numpy scikit-learn matplotlib seaborn
   ```
2. Place the dataset file in the same folder as `app.py`. Supported file names:
   - `Dataset.csv`
   - `Customer_Personality_Analysis_Dataset.csv`
   - `Customer Personality Analysis Dataset.csv`
3. Start the app:
   ```bash
   streamlit run app.py
   ```

## Models included

- KMeans
- DBSCAN
- Agglomerative Clustering

## Team Members

- Seif Magdy — Team Leader, KMeans model, GUI — `412300248`
- Aly Mohamed Abdelsalam — Agglomerative model — `412300287`
- Tayam Mohamed Hosny — DBSCAN model — `412300199`
- Khaled Mohamed Aly — KMeans model — `412300217`
- Moataz Amr Mahmoud — DBSCAN model — `412300098`
- Basel Mohamed Ahmed — EDA and cleaning — `412300188`
- Mousa Mohamed — EDA and cleaning — `412300416`
