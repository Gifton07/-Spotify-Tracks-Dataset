## Data Visualization & Storytelling

**Chart types used:** Heatmap, Histogram, Bar Chart, Scatter Plot, Box Plot, Violin Plot 
**Total:** 6 visualizations across 5+ distinct chart types

|   | Visualization | Chart Type | Why This Chart Type |
|---|---|---|---|
| 1 | Correlation between audio features & popularity | Heatmap | Best for showing many pairwise relationships at once |
| 2 | Distribution of popularity | Histogram + KDE | Best for showing the shape/skew of a single numeric variable |
| 3 | Top 10 genres by average popularity | Bar Chart | Best for comparing a metric across categories |
| 4 | Danceability vs Energy (by explicit) | Scatter Plot | Best for showing relationship between two continuous variables |
| 5 | Loudness across top 5 genres | Box Plot | Shows spread, median, and outliers per category |
| 6 | Popularity: Explicit vs Non-Explicit | Violin Plot | Shows full distribution shape per group, not just the average |

---

### 1. Correlation Heatmap
![heatmap](images/Screenshot(209).png)

**Insight:** Energy and loudness are strongly positively correlated, while acousticness moves in the opposite direction of energy. No single audio feature strongly predicts popularity on its own.

---

### 2. Popularity Distribution
![popularity distribution](images/Screenshot(210).png)

**Insight:** Popularity is right-skewed — most tracks score low-to-mid, with only a small fraction achieving very high popularity (a "hit song" long-tail pattern).

---

### 3. Top 10 Genres by Average Popularity
![top genres](images/Screenshot(211).png)

**Insight:** Certain genres consistently outperform others in average popularity, suggesting genre is a stronger driver of popularity than individual audio characteristics.

---

### 4. Danceability vs Energy
![scatter](images/Screenshot(212).png)

**Insight:** There's a mild positive relationship between danceability and energy. No strong separation is visible between explicit and non-explicit tracks on these two features.

---

### 5. Loudness Across Top 5 Genres
![boxplot](images/Screenshot(213).png)

**Insight:** Loudness varies noticeably by genre — some genres show tight, consistent distributions while others show wide spread with several outliers.

---

### 6. Popularity: Explicit vs Non-Explicit
![violin](images/Screenshot(214).png)

**Insight:** Explicit tracks show a slightly higher median popularity, but both groups have wide, overlapping distributions — explicit content alone doesn't guarantee a hit.

---

## Key Findings

- **No single audio feature strongly predicts popularity** — correlations between popularity and features like danceability, energy, or acousticness are all weak.
- **Genre matters more than audio characteristics** — average popularity varies significantly across genres, making genre a stronger signal than raw audio features.
- **Energy and loudness are closely linked**, while acousticness moves in the opposite direction — tracks tend to be either "loud & energetic" or "calm & acoustic."
- **Popularity is long-tailed** — most tracks sit in the low-to-mid range, with only a small number of standout hits.
- **Explicit tracks trend slightly more popular on average**, but the effect is small — explicit content is not a strong popularity driver on its own.

## Conclusion

This EDA shows that a track's success on Spotify is driven more by external factors like genre and artist reach than by its raw audio characteristics (tempo, energy, danceability, etc.). Audio features are more useful for understanding a song's *style* than for predicting its *popularity*.
