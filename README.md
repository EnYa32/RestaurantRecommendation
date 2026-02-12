---
title: RestaurantRecommendation
emoji: 🍽️
colorFrom: red
colorTo: red
sdk: streamlit
sdk_version: 1.37.1
python_version: 3.11
app_file: src/streamlit_app.py
pinned: false
short_description: Restaurant recommender using TF-IDF and cosine similarity.
license: mit
---

# 🍽️ Restaurant Recommendation System (TF-IDF + Cosine Similarity)

This project is a **content-based recommendation system** that suggests similar restaurants based on their features such as:
- Restaurant **Type**
- **Location**
- **Price Range**
- Customer **Comments**

The model uses:
- **TF-IDF Vectorization** to convert text into numerical vectors
- **Cosine Similarity** to find similar restaurants

## ✅ Files in this repository
- `app.py` → Streamlit application
- `tfidf.pkl` → saved TF-IDF vectorizer
- `restaurants_df.pkl` → dataset (including combined feature column)
- `requirements.txt` → dependencies

> Note: The similarity matrix is **not saved** as a file (it was too large).  
> Instead, it is computed at runtime to keep the Space lightweight and deployment-friendly.

## ▶️ How to use
1. Choose a restaurant from the dropdown.
2. Click **Recommend**.
3. The app displays similar restaurants with useful details and TripAdvisor links.

## 🧠 Method
1. Combine text features: `Type + Location + Price_Range + Comments`
2. Apply TF-IDF
3. Compute cosine similarity
4. Recommend top-N most similar restaurants