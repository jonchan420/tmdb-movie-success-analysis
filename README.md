# What Drives Movie Success?

An exploratory and statistical analysis of **4,803 movies** from the TMDB 5000 dataset, asking what separates hits from flops: budget, ratings, genre, release timing, language, or director?

Success is measured three ways:

- **Revenue**: worldwide box office
- **ROI**: (revenue − budget) / budget, i.e. profit per dollar spent
- **Audience rating**: TMDB `vote_average`, only for movies with at least 50 votes

![Budget vs revenue](images/01_budget_vs_revenue.png)

## Key findings

1. **Budget predicts revenue, not return.** Budget and revenue are strongly linked (Spearman ρ = 0.65), but bigger budgets have slightly *lower* ROI (ρ = −0.20). Low-budget films (under ~$11M) have the best median ROI of any budget tier (2.57).
2. **Only about half of movies truly break even.** 75.8% earn more than their budget, but after theaters' share and marketing (rule of thumb: revenue ≥ 2.5× budget), only **47.1%** clear the bar.
3. **Good ratings pay off.** Movies rated 7+ have a median ROI of 3.04 vs 1.12 for the rest. Holding budget, genre and release month constant, each extra rating point goes with about **62% more revenue**.
4. **Expensive movies aren't rated better.** Budget is slightly negatively related to rating (ρ = −0.18), while longer movies are rated higher (ρ = 0.40).
5. **Release timing matters.** Summer (May–Jul) and holiday (Nov–Dec) releases have a median revenue of **$93.7M vs $41.2M** in other months (p < 0.001). June is the best month; September the worst.
6. **Genre trades money against ratings.** Animation, Adventure, Fantasy and Family earn the most. **Horror is the best value**: the cheapest major genre, 82% profitable, and about 2.5× a Drama's revenue at the same budget, despite the lowest ratings. Animation is the only genre strong on both revenue and ratings.
7. **Combined model:** budget, rating, genre, language, month and year together explain **48%** of the variation in (log) revenue. The rest comes from things the data doesn't capture, such as marketing, star power and franchises.

| Budget tier | Budget range | Median revenue | Median ROI | % profitable |
|---|---|---|---|---|
| Low | under $11M | $12.8M | 2.57 | 76.7% |
| Mid-low | $11.5–26M | $36.6M | 1.04 | 70.1% |
| Mid-high | $25.5–55M | $77.8M | 1.10 | 74.8% |
| High | $56–380M | $208.1M | 1.22 | 81.5% |

<p>
  <img src="images/02_budget_tier_roi.png" width="49%">
  <img src="images/04_release_month.png" width="49%">
  <img src="images/03_genre_comparison.png" width="49%">
  <img src="images/08_regression_genre.png" width="49%">
</p>

More charts (rating vs ROI, correlation heatmap, director rankings) are in [`images/`](images/) and in the notebook.

## Data

[TMDB 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata) on Kaggle: a movies table (budget, revenue, genres, release date, ratings, etc.) and a credits table (cast and crew), joined on movie ID. The raw CSVs are not committed; see [`data/README.md`](data/README.md).

## Methods

- **Cleaning:** checked duplicates and missing IDs, treated $0 budgets/revenues/runtimes as missing, parsed the JSON genre/cast/crew columns into readable lists, and converted release dates.
- **Samples:** money questions use the **3,205** movies with real budget and revenue (values under $10,000, e.g. a "$7" budget typo, set to missing). Rating questions use the **3,652** movies with at least 50 votes.
- **Skew-robust statistics:** budget and revenue are heavily right-skewed, so the analysis reports medians, uses log scales, and relies on rank-based tests (Spearman correlation, Mann-Whitney U, Kruskal-Wallis). Outliers are kept on purpose, since blockbusters and breakout low-budget hits are the point.
- **Group comparisons:** budget quartile tiers, genre (each movie counted in every genre it has), release month and season, language, rating 7+ vs below, and directors with 5+ films.
- **Regression:** OLS on log10 revenue with log budget, rating, runtime, language, release year, main genre (vs Drama) and release month, with robust (HC3) standard errors.
- **Visualization:** eight charts built with matplotlib/seaborn from the analysis outputs.

## Limitations

- About a third of movies lack budget or revenue data, mostly small, little-known films, so financial results lean toward bigger releases.
- Revenue is worldwide box office only (no streaming or home video) and is **not adjusted for inflation**.
- Everything here is **correlation, not causation**.
- TMDB ratings come from website users, not critics or a representative audience.

## How to run

```bash
git clone https://github.com/jonchan420/tmdb-movie-success-analysis.git
cd tmdb-movie-success-analysis
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
# download the two CSVs into data/ (see data/README.md)
jupyter notebook notebooks/what_drives_movie_success.ipynb
```

Skip the cells marked *OPTIONAL (Google Colab only)* when running locally. The notebook writes summary CSVs (genre, month, budget tier, correlation, director, regression) and the chart PNGs to the working folder. The saved outputs in the notebook are from the original run in Google Colab.

## Repo structure

```
├── notebooks/what_drives_movie_success.ipynb   # full pipeline with outputs
├── images/                                     # the 8 exported charts
├── data/README.md                              # where to get the raw data
├── requirements.txt
└── README.md
```

## Team and credits

Group project for **CIS 9650 (Programming for Analytics), Baruch College, Fall 2026**, Group 8:

- **Jonathan Chan**: statistical analysis (merging, success metrics, descriptive stats, outliers, correlation, genre/timing/budget/director comparisons, hypothesis tests, regression)
- **Kyal Sin Lin Lei**: data visualization
- **Jonathan Franco**: executive summary and documentation
- **Alexis Vasconcellos**: code cleanup
- **Lydia Mei**: presentation design
