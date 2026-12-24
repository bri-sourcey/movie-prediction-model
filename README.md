# Movie Rating Prediction Model

Can what's known before a release predict how audiences will rate the movie?

## Status
In progress. The environment is set up, the data set has been chosen. Next, I am cleaning the data.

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
