Netflix Content Analysis

Exploratory data analysis of the titles available on Netflix, using Python.

Dataset

Netflix Movies and TV Shows from Kaggle: 8,807 titles and 12 columns, with titles added up to September 2021.

Tools

Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook

Steps
Explored the size, data types, missing values and duplicates.
Cleaned the data: fixed 3 duration values stored in the rating column, filled missing text values with "Unknown" and converted date_added to a date.
Visualised content type, yearly additions, countries, genres, age ratings and duration.
Key findings
About 70% of titles are movies.
Additions grew sharply from 2016 and peaked in 2019.
The United States has the most titles, followed by India and the United Kingdom.
International Movies is the most common genre.
TV-MA is the most common age rating.
The median movie length is 98 minutes, and about 67% of TV shows have one season.
Limitation

The data shows what is available on Netflix, not what people watch.

How to run
Download netflix_titles.csv from the dataset link and place it next to the notebook.
Install the libraries: pip install pandas matplotlib seaborn notebook
Open netflix_analysis.ipynb and run all cells.
