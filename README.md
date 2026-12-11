# IDX Residential MLS Project

Ariana Garcia Villabla

A weekly, step-by-step pipeline that takes raw monthly CRMLS (California Regional MLS) files for **Sold** and **Listing** records, cleans and enriches them, and ends in Tableau dashboards. Each week's script reads the previous week's output, so the scripts are meant to be run in order.

## Folder Layout

```
Week 1 Deliverables/        Combined, Residential-only monthly files
Week 2 Deliverables/        Validated datasets, reports/, figures/
sold_with_rates.csv         Week 3 output (sold + mortgage rates)
listings_with_rates.csv     Week 3 output (listings + mortgage rates)
Weeks 4-5 Deliverables/     Cleaned datasets
Week 6 Deliverables/        Feature datasets + segment summaries
Week 7 Deliverables/        Flagged and filtered datasets
IDX_Week1.py ... IDX_Week7.py
market_analysis.twbx        Weeks 8-10 workbook 1
competitive_analysis.twbx   Weeks 8-10 workbook 2
```

## Requirements

- Python 3 with `pandas`, `geopandas` and `matplotlib`
- Tableau Desktop (for the Weeks 8-10 workbooks)
- Raw monthly MLS CSVs, the California school district shapefile (Week 6), and internet access (Week 3 downloads the FRED mortgage series)

Several scripts contain hard-coded file paths (Week 1 and 2 for the raw monthly folders, Week 6 for the school district shapefile). Update these to match your machine before running.

## Weekly Deliverables

| Week | Script | What it does | Main output |
|---|---|---|---|
| 1 | `IDX_Week1.py` | Loads every monthly Sold and Listing file (January 2024 onward), checks for missing months, concatenates them, and filters to `PropertyType == 'Residential'`. Logs row counts at each step. | `Week 1 Deliverables/CRMLSSold_Residential_*.csv` and `CRMLSListing_Residential_*.csv` |
| 2 | `IDX_Week2.py` | Exploratory data analysis: dataset structure, property types, missing-value report (columns over 90% null are dropped unless they are core fields), numeric distributions with histograms and boxplots, and a set of sold-data questions. | `Week 2 Deliverables/*_Residential_Validated.csv`, plus `reports/` and `figures/` |
| 3 | `IDX_Week3.py` | Pulls the FRED `MORTGAGE30US` series, averages it to monthly, and merges it onto both datasets by year-month (close date for sold, listing contract date for listings). | `sold_with_rates.csv`, `listings_with_rates.csv` |
| 4-5 | `IDX_Week4-5.py` | Data cleaning for both datasets: date and numeric conversion, dropping redundant columns, missing and invalid value handling, date-consistency flags (sold only), and geographic coordinate flags. Prints before/after row counts. | `Weeks 4-5 Deliverables/CRMLSSold_Residential_Cleaned.csv` and `CRMLSListing_Residential_Cleaned.csv` |
| 6 | `IDX_Week6.py` | Feature engineering: price ratio, close-to-original-list ratio, price per sq ft, Year / Month / YrMo, listing-to-contract days, contract-to-close days (sold only), and school district from coordinates. Also writes segment summaries by property type, county/area, and office. | `Week 6 Deliverables/CRMLS*_Residential_Features.csv` and `segment_*.csv` / `listings_segment_*.csv` |
| 7 | `IDX_Week7.py` | Outlier handling with the IQR method on price, living area and days on market. Outliers are flagged, not deleted, so there is a full flagged file and a separate filtered file. Includes a before/after comparison and a written comparison at the bottom of the script. | `Week 7 Deliverables/CRMLS*_Residential_Flagged.csv` and `*_Filtered.csv` |
| 8-10 | Tableau | Dashboards built from the Week 7 flagged files (see below). | `market_analysis.twbx`, `competitive_analysis.twbx` |

### Sold vs. Listings

From Week 4-5 onward the scripts process both datasets, sold first and then listings. Where a step depends on a sale having closed (close price, close date, price ratios, date-order flags), it applies to sold only. Listings use `ListPrice` and `ListingContractDate` instead.

### Flag columns

Cleaning and outlier steps add boolean flag columns instead of removing records where possible, for example `negative_timeline_flag`, `missing_coords_flag`, `out_of_state_flag`, `ClosePrice_outlier_flag` and `any_outlier_flag`. The Week 7 `_Flagged` files keep every record, and the `_Filtered` files exclude flagged rows.

## Tableau Workbooks (Weeks 8-10)

Both workbooks are built on the Week 7 **Flagged** files. They use a `P Exclude Outliers` parameter to include or exclude flagged outliers from price, days-on-market and ratio measures, while counts of sales and listings use every record.

### market_analysis.twbx

Built from the Sold and Listings files combined. Dashboards cover January 2024 through the latest month and can be filtered by city, county, zip code and property sub type:

- Monthly median close price
- Average days on market
- Average close-to-original-list price ratio
- New listings
- Closed sales
- One custom market analysis dashboard

### competitive_analysis.twbx

Built from the Sold file. Dashboards cover January 2024 through the latest month:

- Top 100 listing agents by sales volume and units
- Top 100 listing offices by sales volume and units (filterable by city, county, zip code and property sub type)
- Zip code heat map of median close price (filterable by month, city, county, zip code and property sub type)
- Zip code heat map of homes sold (same filters)
- One custom competitive analysis dashboard

Zip codes are trimmed to five digits (`Zip5`) so ZIP+4 values plot on the maps.

## Running the Pipeline

```
python IDX_Week1.py
python IDX_Week2.py
python IDX_Week3.py
python IDX_Week4-5.py
python IDX_Week6.py
python IDX_Week7.py
```

Run each script from the project folder so the relative input and output paths resolve. Then open the `.twbx` files in Tableau.
