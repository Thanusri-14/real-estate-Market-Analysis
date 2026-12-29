# Real Estate Market Analysis Dashboard

An interactive real estate market analysis project built with **Microsoft Power BI** using a dataset of 287 property listings.

## Project overview

This repository contains a Power BI report and the data files used for the analysis. The dataset includes property listing information such as:

- City and neighborhood
- Property type
- Number of bedrooms and bathrooms
- Property size
- Listing price
- Listing date
- Source listing URL

The included Power BI file is `real estate.pbix`.

## Repository contents

| File | Description |
|---|---|
| `real estate.pbix` | Power BI report |
| `real_estate_dataset.csv` | Tabular dataset (287 records, 9 columns) |
| `real_estate_dataset.json` | JSON version of the listing data |
| `requirements.txt` | Notes on the project environment |

## Tools and technologies

- Microsoft Power BI Desktop
- Power Query (for data import and transformation, if used in the report)
- CSV and JSON

## Dataset

The CSV contains 287 rows and these columns:

`url`, `beds`, `city`, `date`, `size`, `type`, `baths`, `price`, `neighborhood`

The listing dates in the supplied data are recorded as `2025-02-19`. Prices are numeric values; confirm the currency and units before making business or investment comparisons.

## How to open the project

1. Download or clone this repository.
2. Install Microsoft Power BI Desktop.
3. Open `real estate.pbix`.
4. If Power BI prompts for a data source location, select `real_estate_dataset.csv` from this repository and refresh the report.

## Reproducing the data

The CSV and JSON files are provided as project data. No Python script or automated data-refresh pipeline is included in this repository.

## Notes and limitations

- This repository contains 287 listings, so findings describe this dataset and should not be treated as a complete representation of the real estate market.
- Property listing data can become outdated. Verify listing details with the original source before relying on them.
- The dataset includes listing URLs associated with 99acres. Ensure you have the right to redistribute the data before making the repository public. The MIT license below applies to original project code/documentation only; it does **not** grant rights to third-party listing content or data.

## License

The original project documentation and any original code in this repository are licensed under the MIT License. See [LICENSE](LICENSE). Third-party data and listing content are excluded.
