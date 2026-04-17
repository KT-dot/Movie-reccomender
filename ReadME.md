# 🎬 Movie Recommendation System

This project implements a **content-based movie recommendation engine** using **Streamlit** and the **TMDB (The Movie Database) API**.
Given a selected movie, the system suggests five similar movies by computing cosine similarity on processed movie metadata.

---

## Overview

The recommendation pipeline is built by extracting and transforming movie features such as genres, cast, crew, and descriptions into a vectorized representation. Similarity between movies is then computed using cosine similarity, enabling efficient recommendations.

---

## Key Features

* Content-based recommendation using cosine similarity
* Preprocessing pipeline for structured movie data
* Interactive web interface built with Streamlit
* Integration with TMDB API for fetching movie posters

---

## Project Structure

```
├── notebook.ipynb      # Data preprocessing and model preparation
├── movies_dict.pkl     # Processed movie metadata
├── similarity.pkl      # Cosine similarity matrix
├── app.py              # Streamlit application
└── README.md           # Project documentation
```

---

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/Animish-Sharma/MovieRecommendationSystem.git
cd MovieRecommendationSystem
```

### 2. Install Dependencies

Ensure Python 3.8 or above is installed, then run:

```bash
pip install streamlit pandas scikit-learn requests
```

---

## TMDB API Configuration

To enable poster fetching:

1. Visit https://www.themoviedb.org/settings/api
2. Generate an API key
3. Add your key in `app.py`:

```python
api_key = "YOUR_API_KEY"
```

---

## Data Processing Pipeline

The preprocessing workflow (implemented in `notebook.ipynb`) includes:

1. Loading movie and credit datasets
2. Merging datasets based on movie titles
3. Cleaning and filtering relevant columns
4. Combining textual features (overview, genres, cast, crew)
5. Vectorizing text using `CountVectorizer`
6. Computing cosine similarity across all movies
7. Exporting processed data and similarity matrix

---

## Running the Application

Start the Streamlit app:

```bash
streamlit run app.py
```

Open your browser at:
http://localhost:8501

---

## How to Use

1. Choose a movie from the dropdown menu
2. Click on **Show Recommendation**
3. View the top 5 similar movies along with their posters

---

## Example Output

**Selected Movie:** Inception
**Recommended Movies:**
Interstellar, The Dark Knight, Shutter Island, The Prestige, Memento

---

## Dependencies

* Streamlit — UI framework
* Pandas — data handling
* Scikit-learn — vectorization and similarity computation
* Requests — API communication

---

## Additional Notes

* This system uses **content-based filtering only** (no collaborative filtering).
* Poster display requires a valid TMDB API key and internet connectivity.
* Recommendation functionality works independently of API integration.

