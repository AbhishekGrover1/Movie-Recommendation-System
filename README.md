<div align="center">

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=34&duration=3000&pause=1000&color=7C3AED&center=true&vCenter=true&width=950&lines=🎬+Movie+Recommendation+System;Content-Based+Recommendation;Python+%7C+TF-IDF+%7C+FastAPI+%7C+Streamlit" />

<br>
 
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square\&logo=python\&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square\&logo=fastapi\&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square\&logo=streamlit\&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square\&logo=scikitlearn\&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square\&logo=pandas\&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square\&logo=numpy\&logoColor=white)
![TMDB](https://img.shields.io/badge/TMDB-01B4E4?style=flat-square\&logo=themoviedatabase\&logoColor=white)

*A content-based movie recommendation application combining TF-IDF similarity, genre-based discovery, TMDB metadata, FastAPI, and Streamlit.*

</div>

---

# Overview

Movie Recommendation System is an end-to-end content-based recommendation application designed to help users discover movies based on a selected title.

The project uses **TF-IDF vectorization and cosine similarity** to identify locally similar movies from the processed movie dataset. It also integrates **TMDB** to provide movie search, posters, metadata, details, popular feeds, and genre-based recommendations.

The application is separated into a **FastAPI backend** for recommendation and movie data services and a **Streamlit frontend** for the interactive user interface.

---

# Architecture

```text
                    User
                     │
                     ▼
            Streamlit Interface
                     │
                     ▼
             FastAPI Backend
                     │
          ┌──────────┴──────────┐
          │                     │
          ▼                     ▼
   Local Movie Dataset       TMDB API
          │                     │
          ▼                     ▼
      TF-IDF Matrix       Movie Metadata
          │                     │
          ▼                     │
   Cosine Similarity             │
          │                     │
          └──────────┬──────────┘
                     ▼
          Recommendation Results
                     │
                     ▼
              Movie Discovery
```

---

# Recommendation Pipeline

```text
Movie Selection
       │
       ▼
Movie Title Lookup
       │
       ▼
TF-IDF Feature Representation
       │
       ▼
Cosine Similarity
       │
       ▼
Similar Movie Ranking
       │
       ▼
Top Recommendations
```

---

# Key Features

* Content-based movie recommendation
* TF-IDF based feature representation
* Cosine similarity for movie matching
* Genre-based recommendation fallback
* TMDB-powered movie search and metadata
* Trending, popular, top-rated, upcoming, and now-playing feeds
* Movie details with posters and backdrops
* FastAPI RESTful backend
* Streamlit interactive frontend
* Serialized recommendation resources using Pickle

---

# Technology Stack

| Layer            | Technology                 |
| ---------------- | -------------------------- |
| Language         | Python                     |
| Recommendation   | TF-IDF + Cosine Similarity |
| Machine Learning | Scikit-learn               |
| Backend          | FastAPI                    |
| Frontend         | Streamlit                  |
| Data Processing  | Pandas, NumPy              |
| External Data    | TMDB API                   |
| Serialization    | Pickle                     |
| Server           | Uvicorn                    |

---

# Project Structure

```text
Movie-Recommendation-System
│
├── app.py
├── main.py
├── movies.ipynb
├── movies_metadata.csv
│
├── df.pkl
├── indices.pkl
├── tfidf.pkl
├── tfidf_matrix.pkl
│
├── requirements.txt
├── runtime.txt
├── .python-version
├── .gitignore
└── README.md
```

---

# Core Recommendation Logic

The recommendation engine represents movie content using **TF-IDF vectors** and compares those vectors using **cosine similarity**.

```text
Movie Content
     │
     ▼
TF-IDF Vectorization
     │
     ▼
TF-IDF Matrix
     │
     ▼
Cosine Similarity
     │
     ▼
Similarity Scores
     │
     ▼
Ranked Movies
```

The serialized TF-IDF matrix, vectorizer, movie dataframe, and title indices are loaded by the FastAPI backend to serve recommendation requests.

---

# API Services

| Endpoint              | Purpose                                                    |
| --------------------- | ---------------------------------------------------------- |
| `/health`             | API health check                                           |
| `/home`               | Movie feed by category                                     |
| `/tmdb/search`        | Search movies through TMDB                                 |
| `/movie/id/{tmdb_id}` | Retrieve movie details                                     |
| `/recommend/genre`    | Generate genre-based recommendations                       |
| `/recommend/tfidf`    | Generate TF-IDF recommendations                            |
| `/movie/search`       | Return movie details with TF-IDF and genre recommendations |

---

# Quick Start

```bash
git clone https://github.com/AbhishekGrover1/Movie-Recommendation-System.git

cd Movie-Recommendation-System

pip install -r requirements.txt
```

Create a `.env` file:

```env
TMDB_API_KEY=your_tmdb_api_key
```

Start the FastAPI backend:

```bash
uvicorn main:app --reload
```

Start the Streamlit application:

```bash
streamlit run app.py
```

API Documentation:

```text
http://127.0.0.1:8000/docs
```

---

# Dataset

The project includes `movies_metadata.csv` as the primary movie dataset used during the recommendation workflow.

The notebook processes movie information and generates the serialized resources used by the recommendation backend:

```text
df.pkl
indices.pkl
tfidf.pkl
tfidf_matrix.pkl
```

---

# Recommendation Methods

### TF-IDF Recommendations

The system converts movie content into TF-IDF representations and uses cosine similarity to identify movies with similar content.

### Genre Recommendations

The application can also retrieve movies belonging to the selected movie's genre through TMDB's movie discovery service.

This provides an additional recommendation path alongside the local TF-IDF similarity system.

---

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square\&logo=github\&logoColor=white)](https://github.com/AbhishekGrover1)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square\&logo=linkedin\&logoColor=white)](https://www.linkedin.com/in/abhishek-grover07/)

<sub>Engineered with Python, TF-IDF, FastAPI, Streamlit, and TMDB.</sub>

</div>
