🎵 Spotify Dataset Analysis

📌 Overview

This project analyzes the Spotify Features Dataset, which contains audio features and metadata for songs available on Spotify.
The goal is to perform Exploratory Data Analysis (EDA), statistical insights, and feature engineering using Python (Pandas, NumPy, Matplotlib, Seaborn).

📂 Dataset

The dataset used is SpotifyFeatures.csv, which includes the following key columns:

track_id → Unique identifier for each song

artist_name → Name of the artist

track_name → Title of the track

genre → Genre classification

popularity → Popularity score (0–100)

duration_ms → Duration of the track in milliseconds

danceability → How suitable a track is for dancing (0–1)

energy → Intensity & activity measure (0–1)

key → Musical key of the track

loudness → Overall loudness in decibels

mode → Major (1) or minor (0) scale

speechiness → Presence of spoken words

acousticness → Probability of being acoustic (0–1)

instrumentalness → Probability of being instrumental (0–1)

liveness → Likelihood of live performance (0–1)

valence → Positiveness / happiness measure (0–1)

tempo → Beats per minute (BPM)

🔑 Key Analysis Performed

Data Cleaning & Preprocessing

Handling missing values

Converting duration from ms to minutes

Normalization of numeric features

Exploratory Data Analysis (EDA)

Most frequent genres and artists

Distribution of popularity, danceability, energy

Histogram of track durations

Bar chart of genre-wise average popularity

Feature Engineering

content_age = 2025 - release_year

is_long_song = 1 if duration > 7 mins

mood feature based on valence (Happy/Sad/Neutral)

is_high_energy = 1 if energy > 0.8

Statistical Analysis

Mean, Median, Mode of popularity

Variance & Standard Deviation of duration

Correlation heatmap of audio features

Visualization:

Top genres by number of tracks (bar chart)

Popularity distribution (histogram)

📊 Tools & Libraries

Python

Pandas (data manipulation)

NumPy (numerical computing)

Matplotlib & Seaborn (visualization)

PIE CHART OF GENRE DISTRIBUTION:

<img width="665" height="656" alt="image" src="https://github.com/user-attachments/assets/5ea5c3e6-bc41-4dfb-87d6-a1561a88260d" />


The pie chart above shows the distribution of music genres in the Spotify dataset.

The dataset is diverse, covering more than 20 genres.

Indie (4.1%), Soundtrack (4.2%), Jazz (4.0%), Pop (4.0%), Electronic (4.0%), Hip-Hop (4.0%), and Rock (4.0%) are among the most frequently represented genres.

A few niche categories such as Opera (3.6%), Country (3.7%), Dance (3.7%), Reggaeton (3.8%), and Anime (3.8%) also contribute significantly.

Very specialized categories like Children’s Music A Capella (0.2%) and Movie (3.4%) appear in smaller proportions.
