# Netflix Viewing Data Analysis

An analysis of Netflix engagement data covering movies and shows from late 2023 to the first half of 2025. The project cleans and combines two raw datasets, explores viewing patterns, and builds two statistical models to investigate what drives a title's performance.

The data comes from the [TidyTuesday project (2025-07-29)](https://github.com/rfordatascience/tidytuesday/tree/main/data/2025/2025-07-29), based on Netflix's "What We Watched" engagement reports.

## What the project covers

The full report moves through four stages:

1. **Data Cleaning and Preparation** — load the movies and shows files, inspect structure and missing values, parse the messy runtime field, handle missing release dates, and combine everything into one clean dataset of 63,900 titles.
2. **Exploratory Data Analysis** — descriptive statistics and more than ten charts answering focused questions about what people watch on Netflix.
3. **Modelling** — a linear regression predicting log viewing hours, and a logistic regression classifying titles as popular or not, with a comparison of the two.
4. **Summary and Reflection** — the main findings, limitations, and what we learned from the process.

## Key findings

- **Shows outperform movies per title.** A typical show gets more views than a typical movie, and the linear model estimates shows earn around 276% more viewing hours once other factors are held equal.
- **Global availability matters.** Globally available titles get about 3.5 times the median views of regional titles.
- **Netflix is shifting towards series.** The share of shows rose from about 40% in late 2023 to nearly 50% by early 2025.
- **The platform is hit-driven.** Most titles get very few views, while a small number of breakout titles (most visibly Squid Game: Season 2) carry a large share of total viewing.
- **Newer and global content travels better.** Titles from 2020 onwards earn around 83% more viewing hours than older ones.

## Repository structure

```
.
├── project.Rproj                 # RStudio project file
├── netflix_data_project.Rmd      # MAIN report (full analysis, all sections)
├── README.md                   
│
├── data/
│   └── netflix_clean.csv         # Cleaned dataset (created by the cleaning step)
│
├── output/                       # Knitted files / figures
│
└── scripts/                      # Same work split into sections (working files) done by each team member
    ├── 01_data_cleaning.Rmd
    ├── 02_eda.Rmd
    ├── 03_kigustuc_regression.Rmd
    └── 03_linearreg_model.Rmd
```

The main deliverable is **`netflix_data_project.Rmd`**, which contains the complete report. The files in `scripts/` are the same analysis broken into separate sections.

## How to run it

1. Open `project.Rproj` in RStudio.
2. Make sure the required packages are installed:

   ```r
   install.packages(c("tidyverse", "janitor", "lubridate",
                      "broom", "car", "tidymodels", "knitr"))
   ```

3. Knit `netflix_data_project.Rmd` to produce the report.

The cleaning step downloads the raw data from GitHub and saves a cleaned copy to `data/netflix_clean.csv`, which the later sections read back in.

## Authors

Wint, Serrafina, Lyes, Aung