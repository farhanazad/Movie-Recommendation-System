# 🎬 Movie Recommender System
🔗 **Live demo:** https://farhan-movie-recommender.streamlit.app/

A content-based movie recommendation web app built with **Streamlit**. Pick a movie and get similar movie suggestions, complete with posters and details fetched live from the **TMDB API**.

## Features

- Search for a movie and get **5 similar recommendations**
- Movie posters and details fetched from the TMDB API
- Paginated movie browsing (15 movies per page)
- Search results limited to the top 30 matches
- Custom background image and a clean, centered layout
- Placeholder poster shown when an image is not available

## How It Works

1. Movie data is preprocessed ahead of time and saved as pickle files (`movie.pkl`, `movie_dict.pkl`).
2. A **similarity matrix** (`similarity.pkl`) stores how close every movie is to every other movie.
3. When you select a movie, the app looks up its row in the similarity matrix and returns the closest matches.
4. Posters and details for each movie are fetched from TMDB using the movie's ID.

## Tech Stack

- Python 3
- Streamlit
- Pandas
- Requests
- TMDB API
- Git LFS (for the large `similarity.pkl` file)

## Project Structure

```
Movie_Recommendation_System/
├── app.py              # Streamlit app
├── bg3.jpeg            # Background image
├── movie.pkl           # Movie dataframe
├── movie_dict.pkl      # Movie data as a dictionary
├── similarity.pkl      # Similarity matrix (stored with Git LFS)
├── requirements.txt    # Python dependencies
└── .gitignore
```

## Getting Started

### 1. Install Git LFS

The similarity matrix is large, so it is stored with [Git LFS](https://git-lfs.com). Install it before cloning:

```bash
git lfs install
```

### 2. Clone the repository

```bash
git clone https://github.com/farhanazad/Movie-Recommendation-System.git
cd Movie-Recommendation-System
```

### 3. Create a virtual environment and install dependencies

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

Then install the packages:

```bash
pip install -r requirements.txt
```

### 4. Add your TMDB API key

1. Create a free account at [themoviedb.org](https://www.themoviedb.org).
2. Go to **Settings → API** and request a key (choose *Developer*).
3. Create a file at `.streamlit/secrets.toml` and add:

```toml
TMDB_API_KEY = "your_api_key_here"
```

> This file is listed in `.gitignore`, so your key is never uploaded to GitHub.

### 5. Run the app

```bash
streamlit run app.py
```

Open the URL shown in the terminal (usually http://localhost:8501).

## Deployment (Streamlit Community Cloud)

1. Push the project to GitHub.
2. Go to [share.streamlit.io](https://share.streamlit.io) and create a new app from this repository.
3. Set the main file to `app.py`.
4. Under **Advanced settings → Secrets**, add:

```toml
TMDB_API_KEY = "your_api_key_here"
```

## Acknowledgements

This product uses the TMDB API but is not endorsed or certified by TMDB.

## Author

**Farhan Azad**
GitHub: [@farhanazad](https://github.com/farhanazad)
