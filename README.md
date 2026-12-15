# spotify-music-patterns
Exploratory analysis and K-means clustering of Spotify audio features across 114 genres
# Discovering Musical Patterns: Spotify Audio Features Across Genres

An exploratory data analysis and machine learning project that explores whether songs with similar audio features can be grouped together, and how these groups relate to music genres and popularity.

## Project Overview

Spotify provides different audio features for each song, such as danceability, energy, acousticness and tempo. In this project, I use these features to explore similarities between songs and identify common musical patterns across 114 genres.

**Main Question:** Can we identify different musical patterns using Spotify audio features alone, and how do these patterns relate to genres and song popularity?

## Dataset and Attribution

This project uses the **Spotify Tracks Dataset** ([Kaggle link](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset)), which is available under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/).

The dataset is not included in this repository. Download it from Kaggle and save it as `dataset.csv` in the project folder.

- 114,000 rows and 21 columns
- 114 genres, with around 1,000 songs per genre
- 89,741 unique track IDs, meaning some songs appear under multiple genres

## Methodology

### 1. Data Cleaning and Preparation

- Checked the dataset for missing values, duplicates, incorrect data types and unusual values.
- Removed the row-number column and one row with missing track, artist and album names.
- Found 450 duplicate rows after ignoring the row-number column.
- Discovered that some songs appeared under different genres but had the same audio features.
- Created two separate datasets:
  - **Track table:** One row per unique song (89,740 songs), used for clustering and popularity analysis.
  - **Genre table:** One row per song and genre combination (113,549 rows), used for genre analysis.
- Averaged popularity scores for repeated songs because 720 songs had slightly different popularity values.
- Removed 162 songs with a tempo or time signature of 0, which were likely incorrect measurements. This left 89,578 songs for clustering.

### 2. Exploratory Data Analysis (EDA)

Explored the dataset using histograms, correlation heatmaps, scatterplots, genre charts and boxplots to understand the audio features and their relationships.

### 3. K-Means Clustering

Used K-Means to group songs with similar audio features.

- Selected nine audio features, including danceability, energy, loudness, acousticness and tempo.
- Standardised the features using `StandardScaler` so that features with larger values would not dominate the clustering.
- Did not use genre or popularity during clustering, allowing songs to be grouped based on their sound rather than their labels or popularity.
- Selected seven clusters using the elbow method and silhouette score.

### 4. Principal Component Analysis (PCA)

Used PCA to reduce the nine audio features into two dimensions so that the clusters could be visualised in a scatterplot.

### 5. Genre and Popularity Analysis

Examined the characteristics of each cluster and compared them with music genres and popularity scores to understand how songs with similar audio features are grouped.

## Key Findings

### Relationships Between Audio Features

- Energy and loudness have a strong positive relationship (0.76). Songs with higher energy tend to be louder.
- Energy and acousticness have a strong negative relationship (-0.73). More energetic songs tend to have lower acousticness.
- Danceability and energy have a very weak relationship (0.14).
- Danceability and valence have a moderate positive relationship (0.49). Songs that are more danceable tend to have a more positive musical mood.

### Music Genres

- Acousticness was more useful than danceability for identifying differences between genres.
- Many genres share similar audio features, meaning they cannot always be clearly separated.
- On average, around 53% of songs in a genre belonged to its largest cluster.
- Pop was one of the most varied genres, with songs spread across different clusters.

### Song Clusters

The seven clusters represent different groups of songs with similar audio characteristics.

| Cluster | Songs | Main Characteristics | Common Genres |
|---|---:|---|---|
| 0 | 10,088 | Energetic instrumental music | Minimal-techno, detroit-techno, techno |
| 1 | 20,183 | Loud, fast and less acoustic music | Metalcore, grunge, metal |
| 2 | 18,092 | Soft and acoustic music | Tango, jazz, romance |
| 3 | 6,207 | Music with live-sounding features | Pagode, sertanejo, samba |
| 4 | 27,504 | Upbeat and danceable music | Reggaeton, latino, reggae |
| 5 | 1,042 | Music with strong spoken-word features | Comedy (around 75%) |
| 6 | 6,462 | Very quiet and slow instrumental music | New-age, classical, ambient |

*Cluster numbers are simply labels and do not indicate ranking or importance.*

### Popularity

- Audio features had only weak relationships with song popularity.
- Instrumentalness had the strongest relationship, but it was still weak (-0.13).
- Median popularity across clusters ranged from around 23 to 39, excluding songs with popularity scores of 0.
- Popularity scores overlapped considerably between clusters, meaning similar-sounding songs could have different popularity levels.
- Around 10% of songs had a popularity score of 0. These scores were especially common in genres such as jazz (68%) and Iranian music (66%), compared with a median of around 7% across genres.
- These unusually high numbers may be related to how the dataset was collected rather than actual listening behaviour. Therefore, popularity scores of 0 were treated as unreliable.

## Limitations

- The silhouette score was relatively low (around 0.20 for seven clusters), meaning the groups overlap and are not clearly separated.
- The first two PCA components explained 48% of the total variation, so the 2D visualisation does not show all the information in the dataset.
- Songs were sampled fairly equally across genres, so the dataset does not represent the actual popularity or distribution of music on Spotify.
- Some audio features were highly skewed, causing a few small clusters to form around individual features.
- Popularity changes over time and depends on many factors beyond a song's audio features.

## Future Improvements

- Apply transformations to highly skewed features before scaling.
- Try other clustering methods, such as Gaussian Mixture Models and Hierarchical Clustering.
- Test different numbers of clusters and check whether the results remain consistent across different random seeds.
- Include additional information, such as release year and artist, to explore other patterns.

## Figures

### Exploratory data analysis
**Distributions of the nine audio features**
![Feature distributions](figures/figures/feature_distributions.png)

**Correlation between audio features**
![Correlation heatmap](figures/figures/correlation_heatmap.png)

**Danceability vs energy, and valence vs energy**
![Scatterplots](figures/figures/scatterplot.png)

**Top genres by average danceability and acousticness**
![Genre comparisons](figures/figures/genrecomparisons.png)

**Spread of danceability and acousticness within selected genres**
![Boxplots by genre](figures/figures/boxplots.png)

**Popularity distribution and its correlation with audio features**
![Popularity](figures/figures/popularity.png)

### Clustering and dimensionality reduction
**Choosing the number of clusters (elbow method and silhouette score)**
![Elbow and silhouette](figures/figures/clustering.png)

**Clusters shown on the first two principal components**
![PCA clusters](figures/figures/pca_clusters.png)

### Cluster interpretation
**Standardised feature profile of each cluster**
![Cluster profiles](figures/figures/clusterprofiles.png)

**Share of each genre's songs in each cluster**
![Genre by cluster](figures/figures/genrebycluster.png)

**Popularity by cluster, with and without zero-popularity songs**
![Popularity by cluster](figures/figures/popularitybycluster.png)

## Tools and Technologies

Python, Pandas, NumPy, Matplotlib, Seaborn and Scikit-learn.

The project was developed using Google Colab.

## How to Run

1. Install the required libraries using `pip install -r requirements.txt`.
2. Download the dataset from Kaggle and save it as `dataset.csv` in the project folder.
3. Open `spotify_music_patterns.ipynb` in Jupyter Notebook, VS Code or Google Colab.
4. Run the notebook cells to reproduce the analysis.

## Author

Aashka Tamrakar · [gmail](aashkatamrakar@gmail.com)

