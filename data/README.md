# Data

The data were pulled once from two APIs: raw NYC restaurant inspections from the city's official NYC Open Data portal, and Google Places ratings from the DeepLearning.AI course's API endpoint. Each pull was saved to a dated CSV, a **frozen snapshot**, with a metadata file recording the pull. The notebook then validates and cleans the snapshots for analysis, so the data is never re-pulled mid-analysis. This folder holds what can be published: documentation, pull metadata, three processed outputs and one reference file. The raw snapshots themselves are not here (see *Not in this repo*).

## `raw/`: documentation and pull metadata

| File | What it is |
|---|---|
| `About_NYC_Restaurant_Inspection_Data_on_NYC_OpenData_050222.pdf` | NYC Open Data's description of the inspection dataset. |
| `RestaurantInspectionDataDictionary_09242018.xlsx` | DOHMH's column definitions for the inspection dataset. |
| `nyc_inspections_metadata_2024_2026.json` | The record of the inspections pull: run on 3 July 2026, inspections from 1 January 2024 to 30 June 2026, **217,888 rows × 27 columns**, from `https://data.cityofnewyork.us/resource/43nn-pn8j.json` (*DOHMH New York City Restaurant Inspection Results*). |
| `nyc_ratings_metadata_2025.json` | The record of the ratings pull: run on 4 June 2026, Google Places data as of **20 February 2025**, **37,463 rows × 7 columns**, from the DeepLearning.AI course endpoint, collected in 38 paginated requests of 1,000 rows. |

The two snapshots have different grains:
- **Inspections:** one row per **violation** on one inspection. A restaurant (`camis`) has many rows, so restaurants are counted with `nunique()`, never by rows.
- **Ratings:** one row per **business location** (`place_id`).

## `processed/`: outputs of the notebook

The notebook's Section 14 (*Export for Tableau*) writes five files. Three are published here.

| File | Rows | What it is |
|---|---|---|
| `inspections.csv` | 59,356 | Every scored inspection, one row per inspection: `camis`, `inspection_date`, `inspection_type`, `score`. The table Section 12.2 reads (which inspection is the hard one). NYC data only. |
| `zip_summary.csv` | 99 | One row per ZIP code with five or more open coffee shops: borough, coffee shops, linked shops, average and median Google reviews, average rating, average inspection score, A-rate, residents and shops per 10,000 residents (from the MODZCTA area), the shortlist and top-five flags, and the composite rank and neighbourhood name (filled for the 13 shortlisted ZIPs only). The Google figures here are ZIP aggregates, not listings. |
| `correlations.csv` | 16 | The Section 12.4 correlation matrix of rating, inspection score, price level and review count across linked coffee shops, one row per pair: `a`, `b`, `r`, `a_order`, `b_order` (the positions let Tableau keep the lower triangle). |

## `reference/`

| File | What it is |
|---|---|
| `nyc_zips.csv` | NYC DOHMH Modified ZIP Code Tabulation Areas (MODZCTA), 178 rows: `MODZCTA`, `label` (the ZIPs in each area), `ZCTA`, `pop_est` (residents; DOHMH's estimate, and the source does not state its year) and `the_geom` (the area's shape). The areas are based on the 2010 Census ZIP Code Tabulation Areas. The notebook reads it in Section 11 for residents per ZIP. One MODZCTA can hold two ZIPs (`"11211, 11249"` is one Williamsburg area), so densities are computed per area. |

## Not in this repo

| File | Why |
|---|---|
| `raw/nyc_inspections_jan_2024_jun_2026.csv` | About 121 MB, over GitHub's 100 MB file limit. The dataset is public, but a new pull will not return these rows: the city updates it daily and removes restaurants that go out of business (the *About* PDF above). The notebook's Section 5 keeps the code that pulled it, as a record. |
| `raw/nyc_ratings_20_feb_2025.csv` | Google Places data, served to course members by the DeepLearning.AI endpoint. Not mine to redistribute. |
| `processed/restaurants.csv` (26,612 rows), `processed/coffee_shops.csv` (2,167 rows) | Written by Section 14 for the Tableau dashboard. They carry each linked listing's Google name, rating, review count and price level, which is the ratings data in another form. |
| `processed/nyc_coffee.db` | The SQLite database the notebook builds in Section 11. Generated, so not tracked. |

Without the two raw snapshots, the notebook cannot be re-run end to end from this repo. Its outputs are saved in the file, so it reads as run.

## Sources

- [DOHMH New York City Restaurant Inspection Results, NYC Open Data](https://data.cityofnewyork.us/Health/DOHMH-New-York-City-Restaurant-Inspection-Results/43nn-pn8j/about_data)
- [Modified Zip Code Tabulation Areas (MODZCTA), NYC Open Data](https://data.cityofnewyork.us/d/5fzm-kpwv): DOHMH's ZIP-area shapefile with population estimates, used for residents per ZIP and the maps.
- [NYC restaurant letter grading](https://www.nyc.gov/site/doh/business/food-operators/letter-grading-for-restaurants.page): a score of 13 or less earns an A, and lower scores are better.
- Ratings: the DeepLearning.AI course's Restaurant Ratings API, Google Maps data as of 20 February 2025.

---
