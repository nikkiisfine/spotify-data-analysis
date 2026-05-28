# Spotify Music Data Analysis

A comprehensive exploratory data analysis (EDA) of Spotify's music catalog, uncovering patterns in audio features, popularity trends, and genre characteristics across hundreds of thousands of tracks.

## Project Overview

This project analyzes two Spotify datasets:

- **Tracks dataset** — 586,672 tracks with audio features and metadata
- **SpotifyFeatures dataset** — 232,725 tracks with genre labels and audio attributes

The analysis covers the full history of Spotify's catalog from 1922 to present, exploring what makes a song popular and how music characteristics have evolved over time.

## Key Analyses

| Analysis | Description |
|---|---|
| Popularity Ranking | Top 10 and bottom 10 songs by popularity score |
| Correlation Heatmap | Pearson correlation between audio features (energy, loudness, danceability, etc.) |
| Loudness vs Energy | Regression analysis showing their strong positive relationship |
| Popularity vs Acousticness | Regression showing acoustic tracks trend toward lower popularity |
| Songs per Year | Distribution of track releases across decades |
| Duration by Year | How average song length has changed over time |
| Genre Analysis | Song duration and popularity breakdown across music genres |

## Dataset Features

| Feature | Description |
|---|---|
| `popularity` | Spotify popularity score (0–100) |
| `danceability` | How suitable a track is for dancing (0–1) |
| `energy` | Perceptual intensity and activity measure (0–1) |
| `loudness` | Overall loudness in decibels (dB) |
| `speechiness` | Presence of spoken words (0–1) |
| `acousticness` | Confidence the track is acoustic (0–1) |
| `instrumentalness` | Predicts whether a track has no vocals (0–1) |
| `liveness` | Presence of a live audience (0–1) |
| `valence` | Musical positiveness / mood (0–1) |
| `tempo` | Estimated beats per minute (BPM) |

## Tech Stack

- **Python** 3.x
- **Pandas** — data loading, cleaning, and transformation
- **NumPy** — numerical operations
- **Matplotlib** — base plotting
- **Seaborn** — statistical data visualization

## Getting Started

### Prerequisites

```bash
pip install numpy pandas matplotlib seaborn
```

### Data

Download the datasets from Kaggle:
- [Spotify Tracks Dataset](https://www.kaggle.com/datasets/lehaknarnauli/spotify-datasets)
- [Spotify Features Dataset](https://www.kaggle.com/datasets/tomigelo/spotify-audio-features)

Update the file paths in the notebook's second cell to point to your local data directory.

### Run

Open and run `spotify.ipynb` in Jupyter Notebook or JupyterLab:

```bash
jupyter notebook spotify.ipynb
```

## Sample Findings

- **Top song**: *Peaches* by Justin Bieber, Daniel Caesar & Giveon — popularity score **100**
- **Energy ↔ Loudness**: Strong positive correlation — louder tracks tend to have higher energy
- **Acousticness ↔ Popularity**: Negative trend — acoustic tracks are generally less popular on Spotify
- **Peak release years**: Track uploads surge dramatically from 2010 onwards

## Project Structure

```
spotify.ipynb   # Main analysis notebook
README.md       # Project documentation
```

## License

This project is for educational and portfolio purposes. Spotify data is sourced from publicly available Kaggle datasets.
