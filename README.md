# NYC Coffee Shop Location Shortlist

### Where to open a new coffee shop in New York

A location screen of New York City's ZIP codes for a new coffee shop, built on NYC health inspections and Google Places ratings: two public datasets with no shared key.

### Deliverables

- **[Interactive dashboard: Tableau Public](https://public.tableau.com/app/profile/michel.lipan/viz/NYCCoffeeShopLocationShortlist/CoffeeShopNYC)** · **[HTML version (faster to load): GitHub Pages](https://michel-lipan.github.io/nyc-coffee-shop-location-shortlist/)**
- **[Recommendations: Client Memo](reports/memo.md)**
- **[Analysis: Jupyter Notebook](notebooks/nyc_coffee_shop_analysis.ipynb)** (also [on nbviewer](https://nbviewer.org/github/michel-lipan/nyc-coffee-shop-location-shortlist/blob/main/notebooks/nyc_coffee_shop_analysis.ipynb), where its contents links work)

*The HTML version leaves out each shop’s Google rating and review count (Google Places data, not mine to redistribute); every ZIP, borough and city figure matches the dashboard.*

![The dashboard's cover: the 13 shortlisted ZIP codes on a map of New York, the top five numbered](images/cover.png)

## The business question

Where should a client open a new coffee shop in New York City? Choosing a location runs in three stages: areas, then sites, then the lease. The deliverable is a data-informed **screening shortlist** of ZIP codes that pass the first step of the area stage, to be evaluated further on the remaining area-level conditions; the ZIPs that pass go to the site search, and the lease decision comes last. The first step weighs competition (coffee shops already open), demand (Google review volume), satisfaction (average rating) and health inspection results (scores and grades).

## The answer

**Thirteen** of NYC's 177 ZIP-code areas (NYC Health Department) offer attractive market conditions to open a new coffee shop: fewer coffee shops and more customer reviews than the typical ranked ZIP.

These **top five** balance the strongest demand with the fewest competitors:

| Rank | ZIP | Neighbourhood | Borough | Coffee shops | Median Google reviews per shop |
|---|---|---|---|---|---|
| 1 | 11218 | Kensington / Windsor Terrace | Brooklyn | 8 | 231 |
| 2 | 11221 | Bedford-Stuyvesant (East) / Bushwick | Brooklyn | 16 | 334 |
| 3 | 11375 | Forest Hills | Queens | 14 | 249 |
| 4 | 10029 | East Harlem | Manhattan | 14 | 242 |
| 5 | 10005 | Financial District | Manhattan | 9 | 197 |

Of the 64 ZIPs with enough data to rank, 13 combine above-median demand (191 reviews per shop) with below-median competition (23 shops). They are ordered by the average of the two ranks.

Google ratings and inspection scores for each ZIP are context, not used to rank: ratings are high everywhere (borough averages 4.38 to 4.63), and hygiene is in the operator's own hands.

## How it was done

- **API pulls, frozen as snapshots.** Both datasets were pulled once from their APIs: the restaurant health inspections (January 2024 to June 2026, 30 months) from the city's official NYC Open Data portal, and the Google Places ratings (snapshot of 20 February 2025) from the DeepLearning.AI (DL.AI) course's API endpoint. Each pull was saved to a dated CSV with a metadata file, and the analysis reads those snapshots, so the data is never re-pulled mid-analysis.
- **Validation before cleaning.** Duplicates, date range, cuisine, grade vs score, closed shops, name spellings, borough, ZIP, rating range and price level were checked first. Each check that changed a decision is kept in the notebook (Section 8).
- **Linking two datasets with no shared key.** A restaurant and a Google listing are paired when the address (building + street) matches and the names share a word. The course's name + ZIP key is measured against it on the same data (Section 10).
- **SQL analysis.** The pairs go into SQLite, and a three-table `LEFT JOIN` gives one row per restaurant with its Google fields where linked (Section 11).
- **Ranking on two inputs.** Demand and competition rank the ZIPs, and the shortlist keeps only ZIPs with above-median demand and below-median competition (Section 13).

## Project context

This portfolio project adapts and expands the capstone and lab projects of my [DeepLearning.AI Data Analytics Professional Certificate on Coursera](https://www.coursera.org/account/accomplishments/professional-cert/IR3E68XM6BFI). The course provided the business scenario, the ratings data, and a starter analysis. 

### Where this departs from the DL.AI course

This version adds the inspection pull from the official source, data validation, improved linking method, ZIP ranking, the Tableau dashboard, and the HTML version. 

The notebook's appendix lists every change that alters a result. The main ones:

| | Course | Here |
|---|---|---|
| **Inspection data** | HTML table scraped from the course's own site; 6 months (Jul–Dec 2024), ~37% of restaurants | Live NYC Open Data API, frozen to a dated CSV; 30 months (Jan 2024–Jun 2026), ~92% of restaurants |
| **Linking** | SQL join on name + ZIP, re-run in every query | Pairs found once on address plus a name check; the course key measured head to head |
| **Restaurant grain** | Last inspection per restaurant taken *after* the join | One row per restaurant *before* the link; shops closed at their latest inspection dropped from the competition count |
| **Health metric** | Pass/fail derived from the grade | Average score first, grade mix second; a score of 13 or less is the A-rate, **not** a pass rate |
| **Coverage** | Assumed complete | Disclosed per borough: share linked to Google, share unrated, shops newer than the ratings snapshot |

## Data

- **In this repo:** the inspection dataset's documentation and data dictionary, the two pull-metadata files (when each pull ran, rows, source), three processed outputs (`inspections.csv`, `zip_summary.csv`, `correlations.csv`) and the ZIP-area reference file. Details: [`data/README.md`](data/README.md).
- **Not in this repo:**
  - **the raw inspections pull**, which is about 121 MB and 218,000 rows, over GitHub's 100 MB file limit;
  - **the raw ratings file**, which is Google Places data from a members-only course endpoint;
  - **two processed files** (`restaurants.csv`, `coffee_shops.csv`), which carry each linked listing's Google fields.
- **So the notebook cannot be re-run end to end from this repo.** Its outputs are saved, so it reads as run. Section 5 keeps the code that pulled the data, as a record. A new pull would not return the same rows: the city updates the dataset daily and removes restaurants that go out of business.

Sources:
- [DOHMH New York City Restaurant Inspection Results (NYC Open Data)](https://data.cityofnewyork.us/Health/DOHMH-New-York-City-Restaurant-Inspection-Results/43nn-pn8j/about_data)
- [NYC restaurant letter grading](https://www.nyc.gov/site/doh/business/food-operators/letter-grading-for-restaurants.page)
- Ratings: the DeepLearning.AI course's Restaurant Ratings API, Google Maps data as of 20 February 2025

## Repo structure

```
├── README.md
├── requirements.txt
├── notebooks/
│   └── nyc_coffee_shop_analysis.ipynb
├── reports/
│   └── memo.md                the client memo
├── docs/
│   └── index.html             the HTML version (served by GitHub Pages)
├── data/
│   ├── README.md
│   ├── raw/                   documentation, data dictionary, pull metadata
│   ├── processed/             inspections.csv, zip_summary.csv, correlations.csv
│   └── reference/             nyc_zips.csv (MODZCTA areas and residents)
└── images/                    README image
```

## Tools

| Tool | Used for |
|---|---|
| Python, pandas | Loading, validation, cleaning, linking, aggregation |
| sodapy, Requests, python-dotenv | Pulling the two datasets (Section 5) |
| SQLite, SQL | The three-table join and the analysis queries |
| matplotlib, seaborn | The notebook's charts |
| SciPy | The significance test on review counts by price level |
| Jupyter | The notebook |
| Tableau Public | The interactive data story |
| HTML, JavaScript | The HTML version |
| Git, GitHub | Version control and hosting |
| Claude Code | AI assistant: research, writing, code, documentation, dashboard mock-ups and build guide, HTML version |

## Limitations

- **Coverage bias.** 48% of open coffee shops are linked to a Google listing, and fewest in the Bronx (25%) and Staten Island (23%). Demand and ratings describe the linked shops only, so they are biased wherever the unlinked shops (newer, and in the outer boroughs) differ from them.
- **Snapshot gap.** Ratings are as of 20 February 2025; inspections run to 30 June 2026. Shops can have opened, closed or been renamed in between.
- **Proxies.** Google reviews measure online engagement, not sales.

The full list is in the notebook's [Section 15](notebooks/nyc_coffee_shop_analysis.ipynb).

## AI assistance

I wrote the first version of the notebook before I used Claude Code: the business problem, the two API pulls, loading, inspection and the first validation checks, code and text. AI chat assistants (ChatGPT and Claude) drafted parts of that code, such as the data profiles.

I then used Claude Code (Anthropic's agentic coding assistant) for the rest of the validation, the linking problem and the final rebuild. The rebuild's aim was a cleaner, shorter notebook that a junior analyst can validate: Claude Code drafted its code from my earlier versions and to my plan, measured the alternatives I asked for (the link keys in Section 10, for example) and ran the checks against the data. I set the questions, the method, and every decision.

I did not take the output on trust. I set up guardrails first:

- **A written working agreement** for the assistant in CLAUDE.md: no invented facts or numbers, sources over memory, limits stated plainly, evidence-backed challenges to my own decisions, an approved list of authoritative data analytics sources to consult when in doubt, and clear division of labour.
- **Code that checks itself.** Assertions stop the notebook if a fixed reference count changes (26,764 restaurants, 2,182 coffee shops), if a join duplicates a restaurant, a place or a ZIP, or if the SQL counts disagree with pandas.
- **No number in the text without a cell output that produced it.**
- **Hard limits and security posture on the assistant:** it could not edit raw data; commit, push, or delete; read or write outside this project. Enforced in the VS Code extension and terminal via auto mode + deny rules + Sandboxed Bash + hooks.

I then reviewed every line of code and text myself, and my reviews still caught mistakes, flaws, hallucinations, and overconfident claims/lies the automated and LLM checks missed.

For the dashboard, I chose the colour scheme, the one-page scrolling format and the sections, and made the design decisions. Claude Code drafted HTML mock-ups for me to review and a step-by-step Tableau build guide, to save build time and keep colours, type and layout consistent across the views. I built the dashboard in Tableau, and Claude Code wrote the HTML version from it.

## Author

**Michél Lipan, Data Analyst**

Python | SQL | Tableau | Data Storytelling

[LinkedIn](https://www.linkedin.com/in/michel-lipan/) · [Tableau Public](https://public.tableau.com/app/profile/michel.lipan/)

---
