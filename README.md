# IMDB Top 250 Film and Audience Analysis

**Author:** Ohanzee Karneh
<br><br>
**Data Source:** https://www.kaggle.com/datasets/kushwahaaa27/imdb-top-250-movies-dataset/data
<br><br>
**Currency Conversions**: https://www.measuringworth.com/datasets/exchangeglobal/
<br><br>

---

## Project Overview and Context

IMDb, originally launched in 1990, is the world's most popular website for information on movies, TV shows, and celebrities. Verified users are able to rate films and the film's overall rating is a weighted average of their opinions.

IMDb's Top 250 list reflects the userbases' current top 250 films by rating and includes films from the 1920s all the way to the 2020s.
In this analysis, I aimed to determine what factors contributed to film popularity and what they say about their audiences.

---

## Data Pipeline (Pandas, Jupyter Notebook)

1. **Data Ingestion** — Loaded `imdb_top_250_movies.csv` into a Pandas DataFrame with `pd.read_csv(...)` with `header=0`

2. **Filtering** — Filtered dataframe into only the relevant columns with a python list and an inline loop using Pandas bracket syntax

3. **Null Detection and Correction** — Used `isnull().sum()` to find the number of the nulls in each column and created flag columns with `notna()` for filtering during analysis

4. **Duplicate Handling** — Dropped all identical rows with `drop_duplicates` based on film title

5. **New Tables** — Exploded the genres, interests, filmingLocations, spokenLanguages, and countriesOfOrigin columns into their own tables with `explode(...)` after converting them into lists using `ast.literal_eval`.

6. **Runtime Classification** — Creating a column called `filmLength` to categorize films as 'short', 'medium', and 'long' by their runtime with .apply on the `runtimeMinutes` column. 

7. **Data Exports** — Exported 6 csv files based on the original filtered data and the previously exploded columns using `.to_csv`

## Dashboarding and Analysis (Power BI Desktop)

1. **Header Promotion and Type Changes** - Promoted the first row of all imported tables to be column headers and changed column types to match the original data

2. **Budget/Gross Earning Corrections** - Converted the budgets and gross earnings of films with foreign currencies to their release year's USD

3. **CPI Dataset Ingestion** - Imported a dataset consisting of CPI for the US from 1913 to 2026 to adjust budgets and gross earnings for inflation

4. **CPI Dataset Modification** - Created the `year` column and grouped all months by it to get the average CPI in the US for any given film release year 

5. **Data Relationships** - Established 1-to-many relationships using primaryTitle as a foreign key to connect the languages, locations, interests, and genres tables to the main data. Established a many-to-one relationship using `startYear` from the main data and `year` from the CPI data to connect them.

6. **Calculated Columns:** 
    - *adjustedGross and adjustedBudget:* The gross earnings and budget of a film in 2026 USD. Calculated by multiplying the gross/budget by the ratio of 2026 CPI and the film year's CPI

    - *profitRatio:* The ratio between a film's gross earnings and its budget. profitRatio = adjustedGross/adjustedBudget

    - *consensusIndex:* Reflects the correlation of critic and general audience opinion ranging from -2 to 2. Negatives reflect films favored by critics while positives reflect films with general audience acclaim. 
    consensusIndex = (audience film rating - average audience rating) - (critic film rating - average critic rating)

    - *overallAudienceRating:* The averaged score of critic and general audience ratings. overallAudienceRating = (audience film rating + critic film rating)/2

---

## Questions & Findings

## Decades

### Q1: Has the quality of movies increased over time or is there an unmatched peak throughout the decades?

![A bar chart displaying the number of movies in the top 250 films from each decade](images/top_decades.png)


**Key Finding:** The 2000s have the largest number of top 250 films at 48, closely followed by the 2010s at 44. Overall, the data corroborates the claim that films only get better over time, as most of the top 250 came out within the last 30 years. Recency bias could be a notable factor, however, because older films are less accessible.

---

### Q2: How has the average length of movies in the top 250 changed over time?

![A line graph displaying points from each decade with their average runtimes](images/runtime_vs_decade.png)


**Key Finding:** Average top 250 film length has gradually increased from 92 minutes in the 1920s to 144 minutes in the 2020s. Their length peaked in the ‘60s at 145 minutes. One reason for this trend is the movie industry's growth, which allows directors to create lengthy, ambitious projects that would have been unviable a century ago.

---

### Q3: What are the most popular genres in the 90s, 2000s, 2010s, and 2020s, respectively?

90s:
<br>
![Drill down of 90s genres](images/90s.png)

2000s:
<br>
![Drill down of 2000s genres](images/2000s.png)

2010s:
<br>
![Drill down of 2010s genres](images/2010s.png)

2020s:
<br>
![Drill down of 2020s genres](images/2020s.png)

**Key Finding:** Genres like Drama, Adventure, Crime, and Animation were consistently within the top 5 most common. Others like sci-Fi, mystery, and biographies were on and off in popularity. This data suggests that filmgoers' preferences have not varied significantly in the past 30 years.

---

### Q4: What topics were the 1940s audience interested in? Have interests changed in the modern age? 


2020s:
<br>
![Drill down of 2020s interests](images/2020s_interests.png)

1940s:
<br>
![Drill down of 1940s interests](images/1940s_interests.png)

**Key Finding:** Drama was the most common theme for both decades, but the modern audience prefers action and adventure, while the 1940s audience leaned toward psychological and mystery. The war genre was also popular in the latter decade, likely due to both World Wars being in recent memory or ongoing.


---

## Ratings

### Q1: Do content ratings have any correlation with film earnings?

![Bar graph displaying average gross earnings by content rating](images/gross_content_rating.png)

**Key Finding:** G-rated films had the highest average gross earnings at 1.2 billion followed by PG-13 films at 1 billion. Their notable lead could be due to outlier films like Toy Story 3 or Jurassic Park inflating the numbers.

---

### Q2: Which genres are associated with the highest-rated films?

![Bar graph displaying average rating by genre](images/genre_rating.png)

**Key Finding:** Fantasy had the highest-rated films on average with a score of 8.41. However, this score only differed from the lowest-rated genre (sports) by 0.29. Since these are the top 250 films, film scores are no less than 8/10. Consequently, genre may not be relevant to their rankings.

---

### Q3: Are critic tastes aligned with audience tastes?

![A table displaying consensus index and overall audience ratings](images/audience_consensus.png)

**Key Finding:** The varied results imply that taste correlation is film-dependent. Films like The Godfather, 12 Angry Men, and Schneider’s list had high audience scores and near-zero low consensus indexes (indicating agreement). Others like Tokyo Story or Life is Beautiful skew towards critics or general watchers, respectively.


---

### Q4: Do people prefer longer movies or short movies?

![Pie chart displaying movie runtime categories organized by average rating](images/runtime_rating.png)

**Key Finding:** Each length category had a roughly equal cut of ratings, suggesting that film runtime had little impact on average audience score. 

---

## Budget 

### Q1: Which movie had the highest budget relative to the time it was made?

![A card displaying the movie with the highest inflation-adjusted budget](images/top_budget.png)

**Key Finding:** Avengers: Infinity War had the highest budget at 463.82 million USD, followed by Avengers: Endgame at 463.38 million, and The Dark Knight Rises at 362.35 million. All three of these movies were superhero blockbusters which likely spent a lot of their budgets on effects work.

---

### Q2: Do longer movies typically have higher budgets? 

![A scatter plot displaying runtime length compared with average budget](images/runtime_vs_budget.png)

**Key Finding:** Runtime and budget are weakly correlated, implying other factors had a stronger influence on the latter.

---

### Q3: Do movies with a higher budget perform better than those with low budgets?

![A table displaying film titles, their budget, and their profit ratio](images/profit_ratios.png)

**Key Finding:** Budget did not strongly relate to profit ratio. Some films with high budgets had low profit ratios, while others had high profit ratios. The same applied to low-budget films, suggesting that a films' content mattered more than their production resources.

---

### Q4: Which genres are associated with high budgets?

![A bar chart displaying genres ranked by their average budget](images/budget_by_genre.png)

**Key Finding:** Sci-fi and Thriller films had the highest average budgets at 135 million and 80 million, respectively. Both genres require more complex set work, which could explain their higher overall budgets.

---

## General Movie Stats

### Q1: Which movie has the most spoken languages?

![A card displaying the film with the most spoken languages](images/top_languages.png)

**Key Finding:** The exorcist had the most spoken language options at 7. It is closely followed by The Wages of Fear, The Wild Robot, and The Incredibles at 6. These counts could include dubbings of the original films.

---

### Q2: Which country contributes the most to the top 250? 

![Bar chart displaying various countries and how many films they were involved in producing](images/top_countries.png)

**Key Finding:** The U.S. is the country that was involved with the most top 250 films. However, this graphic can be misleading because it only reflects countries that had notable influence in production. For example, a film created by foreign directors set in America would cite the U.S. as a primary party.

---

### Q3: What are the top genres among the top 250 films?

![Bar chart displaying genres and the number of films they comprise](images/top_genres.png)

**Key Finding:** Mystery was the most common genre, followed by Thriller and War. These genres tend to have relatively grounded plots, which can increase their relatability.

---

### Q4: How is film length distributed in the top 250 films?

![Pie chart displaying movie runtime categories ranked by percentage of films](images/runtime_ratios.png)

**Key Finding:** 24.8% were under 110 minutes of runtime, 42% of films ranged from 110 to 140 minutes, and 33.2% were over 140 minutes. This data places most films in the top 250 around 2 hours in runtime, with about a third noticeably longer.

---

## Limitations

1. **Data is not fully up to date** — The data used is only a snapshot of 2026's rankings, meaning the results presented in this study could become outdated.
2. **Small Sample Size** - The data only includes 250 films, so meaningful conclusions about all films cannot be extrapolated from this data.
3. **Missing Data** - Some films did not have information about their budget, gross earnings, content rating, or Metascore.
4. **Currency Conversion** - Some foreign films had budget and gross earnings in their native currency. While I accounted for this problem, currency conversions may not be full accurate to their release year.

---

## Tools & Technologies

| Tool | Purpose |
| --- | --- |
| **Pandas** | Data ingestion, cleaning, and transformation |
| **Jupyter Notebook** | Development environment for the Pandas pipeline |
| **Power BI Desktop** | Visualizations and additional data transformation |

---

## Repository Contents

| File | Description |
| --- | --- |
| `data` | Contains the original dataset and all cleaned csv tables created with it |
| `images` | Contains screenshots of the Power BI Dashboard used in this README |
| `IMDB_Cleaning.ipynb` | Jupyter notebook for cleaning |
| `IMDB Top 250 Analysis.pbix` | Power BI Dashboard | 
| `README.md` | Project overview and documentation |


