# Musify: A Music Recommender System

**Sept 2025 – Ongoing**

Musify is a **Content-Based Music Recommendation System** that suggests the **Top 5 most similar songs** based on metadata similarity using **Cosine Similarity**.

---

## 📘 Overview

Musify analyzes song metadata, extracts meaningful features, and uses cosine similarity to compute how close songs are in terms of characteristics. The system is packaged with a **Streamlit UI**, integrates with **Spotify API** for album art, and is fully deployable.

---

## ✨ Features

* Content-based recommendation using cosine similarity
* Recommends **Top 5 similar tracks**
* Data preprocessing + NLP-powered feature extraction
* Model serialization for deployment
* Spotify album cover fetching (Spotipy)
* Interactive UI using Streamlit
* Docker-ready for deployment

---

## 🧠 System Workflow

1. Metadata preprocessing (cleaning, merging, text normalization)
2. Feature extraction using NLP
3. Cosine similarity matrix generation
4. Selection-based recommendation (input → top-5 outputs)
5. Album images fetched using Spotify API

---

## 🛠️ Tech Stack

* **Python**
* **Streamlit** (Frontend UI)
* **Spotipy** (Spotify API)
* **scikit-learn** (Cosine similarity + vectorization)
* **NLP** (Processing metadata)
* **Docker** (Containerization)
* **Render** (Deployment)

---

## 📂 Project Structure

```
├── music_app.py            # Streamlit app + recommendation engine
├── musicrec.pkl            # Serialized dataset
├── similarities.pkl        # Cosine similarity matrix
├── music_recommender.ipynb # Notebook for model building
└── README.md               # Project documentation
```

---

## ▶️ How to Run the Project

```bash
pip install -r requirements.txt
streamlit run music_app.py
```

---

## 🚀 Deployment

The project is Dockerized and ready to be deployed on services like **Render** or **Railway**.

---

## 🔮 Future Improvements

* Add collaborative filtering
* Hybrid recommendation system
* Mood/genre-based filtering
* Playlist generation feature
* Improved UI/UX design

---

**Musify – Making Music Discovery Smarter 🎵**
