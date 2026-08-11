# Content-Based Recommender — served as a containerized API

> A content-based recommendation system that suggests similar titles from their text
> descriptions, exposed as a FastAPI service with a small web frontend and shipped in Docker.
> Demonstrated on the public Netflix titles dataset, but the approach is dataset-agnostic.

---

## What it does

Given a title, the service returns the most similar titles based on the **content of their
descriptions** — not on user ratings. It vectorizes every description with TF-IDF and ranks
candidates by cosine similarity, so it works from day one with no user history (no cold-start
problem). The whole thing runs behind an HTTP API and a minimal web UI, packaged to run
anywhere with a single `docker compose up`.

## How it works

1. **Load & clean** (`app/data.py`) — read the dataset, drop rows missing a title or
   description.
2. **Vectorize** (`app/model.py`) — fit a `TfidfVectorizer` (English stop-words) over all
   descriptions to build a term-importance matrix.
3. **Recommend** — for a queried title, compute cosine similarity (`linear_kernel`) between
   its vector and every other, and return the top *N* most similar titles.
4. **Serve** (`main.py`) — a FastAPI app exposes the recommender and serves the frontend.

## API

| Method | Route | Description |
|---|---|---|
| `GET` | `/` | Redirects to the web interface |
| `GET` | `/frontend` | Minimal HTML UI |
| `GET` | `/recomendar/{titulo}` | Returns titles similar to `{titulo}` (404 if not found) |

```bash
curl http://localhost:8000/recomendar/Breaking%20Bad
```

## Stack

- **Python** · **FastAPI** · **Uvicorn**
- **scikit-learn** (TF-IDF + cosine similarity) · **pandas**
- **Docker** / **docker-compose** for reproducible deployment

## Running it

**With Docker (recommended):**

```bash
docker compose up --build
# API available at http://localhost:8000
```

**Locally:**

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

## Project structure

```
├── app/
│   ├── data.py       # Load and clean the dataset
│   ├── model.py      # TF-IDF + cosine-similarity recommender
│   └── utils.py
├── data/
│   └── netflix_titles.csv
├── static/
│   └── index.html    # Web frontend
├── main.py           # FastAPI application
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```

## Design notes & next steps

- **Content-based by design.** No user-interaction data is required, which avoids cold-start
  but also means recommendations reflect textual similarity only — not taste or popularity.
- **Natural extensions:** enrich the feature space with genre/cast/country, add a hybrid
  collaborative-filtering signal once interaction data exists, and cache the similarity matrix
  for larger catalogs.

## About

**João Miguel Anacleto** — Data Scientist, applied AI (Brasília, Brazil).
[LinkedIn](https://www.linkedin.com/in/joaomiguelanacleto/)
