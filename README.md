# Movie Rating Prediction Model

Can what's known before a release predict how audiences will rate the movie?

## Status
In progress. The data is cleaned, leaving 96,309 feature films. Next, I'm exploring it.

## Limitations
- Little-known films usually have no Letterboxd rating, so the model only learns from films that got some attention.
- Some TV series are listed as films, and shorter ones may still be in the data.

## How it works
The model only uses information known before a movie comes out, such as its director and genre. After each movie comes out, I'll score the prediction against its actual rating.

## Data Source

This project uses the **[Letterboxd Ratings (145M) Dataset](https://huggingface.co/datasets/titouann/letterboxd-140M-movies-ratings-2026)** by Titouan Mokrani, licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).

I only use `films.parquet`, which has 159,093 films from 1874 to 2031.  I downloaded it on December 22, 2026. Some release dates are in the future, and I'll check those during cleaning.

To run the notebooks, download `films.parquet` from the link above and put it in `data/raw/`.

<details>
<summary><b>Cite this dataset (BibTeX)</b></summary>

```bibtex
@misc{letterboxd_ratings_141m_2026,
  title        = {Letterboxd Ratings (145M): explicit film ratings and metadata from Letterboxd},
  author       = {Mokrani, Titouan},
  year         = {2026},
  howpublished = {\url{https://huggingface.co/datasets/titouann/letterboxd-140M-movies-ratings-2026}},
  note         = {Snapshot of summer 2026; 145,446,611 ratings, 263,100 users, 159,093 films}
}
```

</details>

## Setup
Built with Python 3.15.

```bash
git clone https://github.com/bri-sourcey/movie-prediction-model
cd movie-prediction-model
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
