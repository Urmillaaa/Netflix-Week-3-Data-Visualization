# Netflix Movies and TV Shows: Data Visualisation

This is Week 3 of my internship project on the Netflix titles dataset from Kaggle. In Week 1 I cleaned the data, and in Week 2 I answered five questions about it with formulas and pivot tables. This week I turned the cleaned data into five charts and a one-page dashboard in Excel.

**Dataset:** [Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) on Kaggle (CC0 public domain)
**Article I read:** [A friendly guide to choosing a chart type](https://www.datawrapper.de/blog/chart-types-guide) by Lisa Charlotte Muth, Datawrapper blog

## Choosing the right chart

Use a **bar chart** to compare amounts across categories, such as the number of titles from each country. All the bars start from the same baseline, so even a small difference is easy to spot, and horizontal bars leave room for long labels. Use a **line chart** to show how something changes over time, especially when there are many time points, such as titles added each year. Use a **pie chart** only to show how one whole is split into a few parts. It tells the reader at once that the numbers are shares of 100%, but slices are hard to compare, so small differences can disappear.

## Dashboard

![Dashboard](images/dashboard.png)

The Dashboard tab has the five charts and three key numbers, all live formulas:

| Key number | Value | Formula used |
|---|---|---|
| Total titles | 8,793 (6,128 movies and 2,665 TV shows) | COUNTA, COUNTIF |
| Countries and regions | 122 (includes a few that no longer exist, such as West Germany) | COUNTIF on the Country_List tab |
| Average movie length | 99.6 minutes | AVERAGEIF |

## The five charts

Each chart is a different type, chosen for the question it answers, with a title, axis labels and a one-line insight.

| 1. Line chart: titles added each year | 2. Bar chart: top 10 countries |
|---|---|
| ![Titles added each year](images/chart1_titles_by_year.png) | ![Top 10 countries](images/chart2_top_countries.png) |
| Additions peaked at 2,013 titles in 2019. After that, movie additions fell while TV shows held at about 590 a year (2021 only runs to 25 September). | The United States leads with 3,683 titles, about 3.5 times as many as India in second place (1,045). |

| 3. Pie chart: audience ratings | 4. Clustered bar chart: genres, movies vs TV shows |
|---|---|
| ![Audience ratings](images/chart3_audience_ratings.png) | ![Genres, movies vs TV shows](images/chart4_genres_movies_vs_tv.png) |
| Three in four titles (75.6%) are rated for teens or adults; only 6.4% are made for all ages. | Drama is in 40% of movies but only 29% of TV shows, while kids' titles are the other way round (10% vs 17%). |

**5. Histogram: movie length**

![Movie length](images/chart5_movie_length.png)

Half of all movies (50.4%) run between 90 and 119 minutes; 90 to 104 minutes is the most common length.

## How I built the charts

Each chart reads from a small formula table on the Chart_Data tab, so nothing is typed in by hand:

| Chart | How the table is calculated |
|---|---|
| Titles added each year | `COUNTIFS` on `type` and the helper column `year_added` (`=YEAR(G2)`) |
| Top 10 countries | Every country is counted on Country_List with four `COUNTIF`s (start, middle or end of a list like "United States, India"), then ranked with `LARGE` and `INDEX`/`MATCH` |
| Audience ratings | The 13 ratings grouped into five audiences, each a sum of `COUNTIF`s on `rating` |
| Genres | Netflix names movie and TV genres differently (Dramas vs TV Dramas), so each row pairs the two names; share = titles with the genre / all movies or all TV shows |
| Movie length | `COUNTIFS` on `type` = Movie and `duration_value` between the bin limits |

The colours stay the same across all charts: blue for movies and orange for TV shows.

## What I found

Netflix grew its catalogue quickly from 2016 to 2019 and then slowed down, with TV shows making up a bigger share of what it added (25% in 2018, 34% in 2021). The United States has far more titles than any other country, with India a distant second, and three in four titles are made for teens or adults. Movies and TV shows share the same top genres, but movies have more drama and action, and TV has more kids' content. A typical movie runs about one and a half to two hours.

## Files

| Path | What it is |
|---|---|
| `excel/Netflix Titles Visualisation - Week 3.xlsx` | Workbook with Dashboard, Charts, Chart_Data, Country_List and Cleaned_Data tabs |
| `report/Netflix Data Visualisation Report.pdf` | 3-page report (also as `.docx`) |
| `data/netflix_titles_cleaned.csv` | The cleaned data from Week 1 that this analysis uses |
| `images/` | The five charts and the dashboard screenshot |

## Tools

Excel charts and formulas (COUNTIFS, COUNTIF, LARGE, INDEX, MATCH, AVERAGEIF)

---
Urmila Sirokha
