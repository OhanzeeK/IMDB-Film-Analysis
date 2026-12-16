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



**Key Finding:** 

---

### Q2: How has the average length of movies in the top 250 changed over time?




**Key Finding:** .

---

### Q3: What are the most popular genres in the 90s, 2000s, 2010s, and 2020s, respectively?


**Key Finding:** 

---

### Q4: What topics were the 1940s audience interested in? Have interests changed in the modern age? 



**Key Finding:** 


---

## Ratings

### Q1: Do content ratings have any correlation with film earnings?



**Key Finding:** 

---

### Q2: Which genres are associated with the highest-rated films?


**Key Finding:** 
---

### Q3: Are critic tastes aligned with audience tastes?



**Key Finding:** 
---

### Q4: Do people prefer longer movies or short movies?



**Key Finding:** 

---

## Budget 

### Q1: Which movie had the highest budget relative to the time it was made?



**Key Finding:** 

---

### Q2: Do longer movies typically have higher budgets? 


**Key Finding:** 

---

### Q3: Do movies with a higher budget perform better than those with low budgets?



**Key Finding:** 

---

### Q4: Which genres are associated with high budgets?



**Key Finding:** 

---

## General Movie Stats

---

## Limitations

1. ** ** — 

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


